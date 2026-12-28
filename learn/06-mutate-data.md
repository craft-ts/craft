---
url: https://craft-ts.github.io/craft/learn/06-mutate-data.md
---
# 6. Write server data

**Goal:** add and toggle tasks on the server, and update the list before the
request comes back.

## Two writes on the pretend server

`createTask` refuses a title that already exists. It returns a
`craftException`, a failure you declared and expect to handle.

`src/app/tasks/task-api.ts`:

```ts
import { craftException, craftSleep } from '@craft-ts/core';
import { initialTasks, type Task } from './task';

// A pretend server: the data lives in memory and every call takes a moment.
let rows: Task[] = initialTasks;

export function* fetchTasks() {
  yield* craftSleep(400);
  return rows;
}

export function* createTask(title: string) {
  yield* craftSleep(400);
  if (rows.some((row) => row.title === title)) {
    return craftException({ _tag: 'DUPLICATE_TITLE' }, { title });
  }
  const created = { id: rows.length + 1, title, done: false };
  rows = [...rows, created];
  return created;
}

export function* saveTask(task: Task) {
  yield* craftSleep(400);
  rows = rows.map((row) => (row.id === task.id ? task : row));
  return task;
}
```

## Mutations

`mutation` is `query`'s counterpart for writes, triggered with `mutate(...)`.

`src/app/tasks/task-list.service.ts`:

```ts
import {
  craftComputed,
  craftException,
  craftService,
  insertQueryPipe,
  insertReactOnMutation,
  mutation,
  query,
} from '@craft-ts/core';
import type { Task } from './task';
import { createTask, fetchTasks, saveTask } from './task-api';

export const { TaskList, provideTaskList } = craftService(
  { name: 'TaskList', providedIn: 'toProvide' },
  function* () {
    const addTask = yield* mutation('addTask', {
      method: (title: string) =>
        title.trim() === ''
          ? craftException({ _tag: 'TITLE_REQUIRED' }, { title })
          : title.trim(),
      loader: function* ({ params }) {
        return yield* createTask(params);
      },
    });

    const toggleTask = yield* mutation('toggleTask', {
      method: (task: Task) => ({ ...task, done: !task.done }),
      loader: function* ({ params }) {
        return yield* saveTask(params);
      },
    });

    // oxlint-disable-next-line craft-ts/prefer-insert-entity-cache -- nothing else reads these tasks
    yield* query(
      'tasks',
      {
        params: () => true,
        loader: function* () {
          return yield* fetchTasks();
        },
      },
      insertQueryPipe(
        insertReactOnMutation(addTask, {
          reload: { onMutationResolved: true },
        }),
        insertReactOnMutation(toggleTask, {
          optimisticUpdate: ({ queryResource, mutationParams }) =>
            (queryResource.value() ?? []).map((task) =>
              task.id === mutationParams.id ? mutationParams : task,
            ),
          reload: { onMutationException: true },
        }),
        function* ({ settledState }) {
          const remaining = yield* craftComputed('remaining', function* () {
            return (yield* settledState()).filter((task) => !task.done).length;
          });
          yield* craftComputed('remainingLabel', function* () {
            return `${yield* remaining()} left`;
          });
        },
      ),
    );
  },
);
```

- **`method`** takes what the caller passes and returns what the loader receives.
  It can refuse input by returning a `craftException`: the loader then never runs.
- **`insertReactOnMutation`** wires the query to each mutation. Once `addTask`
  succeeds, the list reloads.
- **`optimisticUpdate`** applies `toggleTask` to the cached list at once. If the
  request fails, `reload.onMutationException` fetches the truth back.

## The page

`src/app/tasks/tasks.ts`:

```ts
import {
  asyncStateNode,
  craftComponent,
  div,
  forNode,
  heading,
  input,
  li,
  p,
  pendingNode,
  ul,
} from '@craft-ts/component';
import { withProviders } from '@craft-ts/core';
import { shell } from '../app.style';
import { surface } from '../ui/ui.style';
import { provideTaskList, TaskList } from './task-list.service';
import { provideTaskStats, TaskStats } from './task-stats.service';
import { taskList } from './tasks.style';

export const TasksPage = craftComponent('TasksPage', () =>
  div({ class: surface.card }, [
    heading({ 'aria-label': 'Tasks' }, 'Tasks'),
    div({ class: shell.status }, [
      asyncStateNode(TaskList.tasks, {
        busy: () => p({ class: surface.note }, 'Loading tasks…'),
      }),
    ]),
    input('newTask', {
      type: 'text',
      placeholder: 'New task, then Enter',
      'aria-label': 'New task',
      *keydown(event) {
        if (event.key !== 'Enter') return;
        yield* TaskList.addTask.mutate(event.currentTarget.value);
        event.currentTarget.value = '';
      },
    }),
    div({ class: shell.status }, [
      asyncStateNode(TaskList.addTask, {
        busy: () => p({ class: surface.note }, 'Saving…'),
        exception: {
          TITLE_REQUIRED: () => p('A title is required.'),
          DUPLICATE_TITLE: () => p('This task already exists.'),
        },
      }),
      asyncStateNode(TaskList.toggleTask, {
        busy: () => p({ class: surface.note }, 'Saving…'),
      }),
    ]),
    div([
      p(TaskList.tasks.remainingLabel),
      p(TaskStats.progressLabel),
      ul(
        forNode(
          TaskList.tasks.settledValue,
          { track: (task) => task.id, empty: () => li('Nothing to do') },
          (task) =>
            li(
              {
                class: taskList.item,
                'data-done': function* () {
                  const { done } = yield* task();
                  return `${done}`;
                },
              },
              [
                input('toggleTask', {
                  type: 'checkbox',
                  'aria-label': 'Done',
                  checked: function* () {
                    const { done } = yield* task();
                    return done;
                  },
                  *change() {
                    yield* TaskList.toggleTask.mutate(yield* task());
                  },
                }),
                p(function* () {
                  const { title } = yield* task();
                  return title;
                }),
              ],
            ),
        ),
      ),
    ]).pipe(pendingNode()),
  ]),
).pipe(withProviders(() => [provideTaskList(), provideTaskStats()]));

export default TasksPage;
```

The page answers each state a mutation can be in: `busy` while it runs, and one
message per declared exception code. Forget a code and it does not compile.

Add a task and watch **Saving…**. Submit an empty title, then `Add a task`, to see
both exceptions. Ticking a box updates immediately.

Exceptions are split by origin: `exceptions().params` for what `method` refused,
`exceptions().loader` for what the request returned. See
[Exceptions](/guide/concepts/exceptions).

## Optional: let a schema validate the input

A schema is an alternative to the hand-written guard. It is not used in the rest
of the tutorial; to try it, install Zod first (`npm i zod`). The difference is in
`addTask`:

`src/app/tasks/task-list.service.zod.ts`, an alternative version of `task-list.service.ts`:

```ts
import {
  craftComputed,
  craftService,
  insertQueryPipe,
  insertReactOnMutation,
  mutation,
  query,
} from '@craft-ts/core';
import { z } from 'zod';
import type { Task } from './task';
import { createTask, fetchTasks, saveTask } from './task-api';

export const { TaskList, provideTaskList } = craftService(
  { name: 'TaskList', providedIn: 'toProvide' },
  function* () {
    const addTask = yield* mutation('addTask', {
      methodSchema: z.string().trim().min(1).max(80),
      method: (title) => title,
      loader: function* ({ params }) {
        return yield* createTask(params);
      },
    });

    const toggleTask = yield* mutation('toggleTask', {
      method: (task: Task) => ({ ...task, done: !task.done }),
      loader: function* ({ params }) {
        return yield* saveTask(params);
      },
    });

    // oxlint-disable-next-line craft-ts/prefer-insert-entity-cache -- nothing else reads these tasks
    yield* query(
      'tasks',
      {
        params: () => true,
        loader: function* () {
          return yield* fetchTasks();
        },
      },
      insertQueryPipe(
        insertReactOnMutation(addTask, {
          reload: { onMutationResolved: true },
        }),
        insertReactOnMutation(toggleTask, {
          optimisticUpdate: ({ queryResource, mutationParams }) =>
            (queryResource.value() ?? []).map((task) =>
              task.id === mutationParams.id ? mutationParams : task,
            ),
          reload: { onMutationException: true },
        }),
        function* ({ settledState }) {
          const remaining = yield* craftComputed('remaining', function* () {
            return (yield* settledState()).filter((task) => !task.done).length;
          });
          yield* craftComputed('remainingLabel', function* () {
            return `${yield* remaining()} left`;
          });
        },
      ),
    );
  },
);
```

`methodSchema` validates what `mutate(...)` receives, and `method` receives the
schema's output, `.trim()` included. Any library implementing Standard Schema
works; see [Schema validation](/guide/state/schema-validation). Use a schema when
the shape is the rule, and a `craftException` when the rule is business logic,
such as "this title already exists".

The page's `asyncStateNode` has no handler for a schema failure in this version of
the library, so this variant is not plugged into the page.

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← 5. Load server data](/learn/05-load-data)

[7. Put state in the URL →](/learn/07-url-state)

