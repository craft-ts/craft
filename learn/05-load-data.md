---
url: https://craft-ts.github.io/craft/learn/05-load-data.md
---
# 5. Load server data

**Goal:** load the tasks from a server, with a loading state, using `query`.

## A pretend server

There is no backend to install. This file keeps the data in memory and waits a
moment before answering, like a network call:

`src/app/tasks/task-api.ts`:

```ts
import { craftSleep } from '@craft-ts/core';
import { initialTasks, type Task } from './task';

// A pretend server: the data lives in memory and every call takes a moment.
const rows: Task[] = initialTasks;

export function* fetchTasks() {
  yield* craftSleep(400);
  return rows;
}
```

The function is a generator: `yield*` is how Craft follows asynchronous work, so
do not write it with `async`. In a real application its body would use
`CraftHttpClient`; as in these
[form examples](/guide/forms/examples). See also
[Server state](/guide/state/server-state).

## The query

`state` becomes `query`: the data now comes from a loader.

`src/app/tasks/task-list.service.ts`:

```ts
import { craftComputed, craftService, query } from '@craft-ts/core';
import { fetchTasks } from './task-api';

export const { TaskList, provideTaskList } = craftService(
  { name: 'TaskList', providedIn: 'toProvide' },
  function* () {
    // oxlint-disable-next-line craft-ts/prefer-insert-entity-cache -- nothing else reads these tasks
    yield* query(
      'tasks',
      {
        params: () => true,
        loader: function* () {
          return yield* fetchTasks();
        },
      },
      function* ({ settledState }) {
        const remaining = yield* craftComputed('remaining', function* () {
          return (yield* settledState()).filter((task) => !task.done).length;
        });
        yield* craftComputed('remainingLabel', function* () {
          return `${yield* remaining()} left`;
        });
      },
    );
  },
);
```

- **`params`** is reactive. When what it returns changes, the loader runs again.
  Here it never changes.
- **`loader`** is a generator that returns the value.
- The insertion reads the result with `settledState`, which is only available
  once there is a value.

The comment above `query` tells a lint rule why this list is not put in an entity
cache.

`TaskStats` follows: it reads the query with `settled(tasks)`, which waits for the
first value.

`src/app/tasks/task-stats.service.ts`:

```ts
import { craftComputed, craftService, settled } from '@craft-ts/core';
import { TaskList } from './task-list.service';

export const { TaskStats, provideTaskStats } = craftService(
  { name: 'TaskStats', providedIn: 'toProvide' },
  function* () {
    const { tasks } = yield* TaskList();

    const progress = yield* craftComputed('progress', function* () {
      const all = yield* settled(tasks);
      const done = all.filter((task) => task.done).length;
      return all.length === 0 ? 0 : Math.round((done / all.length) * 100);
    });
    yield* craftComputed('progressLabel', function* () {
      return `${yield* progress()}% done`;
    });
  },
);
```

## Say what happens while it loads

A query has no value at first, and Craft refuses to compile a page that ignores
that. Two pieces answer it:

`src/app/tasks/tasks.ts`:

```ts
import {
  asyncStateNode,
  craftComponent,
  div,
  forNode,
  heading,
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
              function* () {
                const { title } = yield* task();
                return title;
              },
            ),
        ),
      ),
    ]).pipe(pendingNode()),
  ]),
).pipe(withProviders(() => [provideTaskList(), provideTaskStats()]));

export default TasksPage;
```

- `asyncStateNode(TaskList.tasks, { busy })` displays the loading message.
- `.pipe(pendingNode())` hides the part of the page that needs the data until it
  is there.
- `forNode` reads `TaskList.tasks.settledValue`, the value once loaded.

Reload the page: **Loading tasks…** appears, then the list. Remove either piece
and `npm run typecheck` fails, naming the source that has no handler. See
[asyncStateNode](/guide/components/async-state-node).

The add, toggle and remove controls come back in the next step: the data now
lives on the server, so changing it means sending a request.

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← 4. Compose services](/learn/04-compose)

[6. Write server data →](/learn/06-mutate-data)

