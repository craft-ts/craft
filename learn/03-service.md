---
url: https://craft-ts.github.io/craft/learn/03-service.md
---
# 3. Move logic out of the component

**Goal:** move the task state into a named service that the page, and later
others, can use.

## From the component to `craftService`

The declaration moves out almost unchanged. It was already a generator.

`src/app/tasks/task-list.service.ts`:

```ts
import {
  craftComputed,
  craftMethod,
  craftService,
  insertDeepYieldable,
  insertStatePipe,
  state,
} from '@craft-ts/core';
import { initialTasks, type Task } from './task';

export const { TaskList, provideTaskList } = craftService(
  { name: 'TaskList', providedIn: 'toProvide' },
  function* () {
    yield* state(
      'tasks',
      initialTasks,
      insertStatePipe(insertDeepYieldable(), function* ({ state, update }) {
        yield* craftMethod('add', (title: string) =>
          update((current) => [
            ...current,
            {
              id: Math.max(0, ...current.map((task) => task.id)) + 1,
              title,
              done: false,
            },
          ]),
        );
        yield* craftMethod('toggle', ({ id }: Task) =>
          update((current) =>
            current.map((task) =>
              task.id === id ? { ...task, done: !task.done } : task,
            ),
          ),
        );
        yield* craftMethod('remove', ({ id }: Task) =>
          update((current) => current.filter((task) => task.id !== id)),
        );
        const remaining = yield* craftComputed('remaining', function* () {
          return (yield* state()).filter((task) => !task.done).length;
        });
        yield* craftComputed('remainingLabel', function* () {
          return `${yield* remaining()} left`;
        });
      }),
    );
  },
);
```

A service is the same shape as a component without the nodes. It has a **name**,
a **scope** and no `return`: every named primitive it yields is exposed under its
name, so `TaskList` exposes `tasks`. `remaining` is a `craftComputed`: a value
derived from the state, which yields `state()` so the read is recorded on it.
`remainingLabel` is a second one. It reads `remaining` and builds the text to
show, so the page does not build it.

## Using it

`src/app/tasks/tasks.ts`:

```ts
import {
  button,
  craftComponent,
  div,
  forNode,
  heading,
  input,
  li,
  p,
  ul,
} from '@craft-ts/component';
import { withProviders } from '@craft-ts/core';
import { surface } from '../ui/ui.style';
import { provideTaskList, TaskList } from './task-list.service';
import { taskList } from './tasks.style';

export const TasksPage = craftComponent('TasksPage', () =>
  div({ class: surface.card }, [
    heading({ 'aria-label': 'Tasks' }, 'Tasks'),
    p(TaskList.tasks.remainingLabel),
    input('newTask', {
      type: 'text',
      placeholder: 'New task, then Enter',
      'aria-label': 'New task',
      *keydown(event) {
        if (event.key !== 'Enter') return;
        yield* TaskList.tasks.add(event.currentTarget.value);
        event.currentTarget.value = '';
      },
    }),
    ul(
      forNode(
        TaskList.tasks,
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
                  yield* TaskList.tasks.toggle(yield* task());
                },
              }),
              p(function* () {
                const { title } = yield* task();
                return title;
              }),
              button(
                'removeTask',
                {
                  type: 'button',
                  *click() {
                    yield* TaskList.tasks.remove(yield* task());
                  },
                },
                'Remove',
              ),
            ],
          ),
      ),
    ),
  ]),
).pipe(withProviders(() => [provideTaskList()]));

export default TasksPage;
```

`craftService` returns two helpers. `TaskList` reads the service, and
`provideTaskList()` mounts one instance of it, here for this page
(`.pipe(withProviders(...))`).

The component is now a plain function: it binds `TaskList.tasks` and its methods
directly. `p(TaskList.tasks.remainingLabel)` shows the text as it is. Items are
read with `yield* task()`, then destructured.

## Picking a scope

| Scope       | Instance                | Use it when                                           |
| ----------- | ----------------------- | ----------------------------------------------------- |
| `toProvide` | one per provider scope  | a component, feature or route owns state              |
| `function`  | fresh on every `X(...)` | reusable per-call logic is composed by other services |
| `global`    | one for the whole app   | genuinely app-wide state                              |
| `abstract`  | none, a contract        | the implementation is decided elsewhere               |

A `toProvide` service needs its provider: the route check you added in step 1
fails to compile when it is missing. The other scopes and service inputs are on
[Service scopes](/guide/app/service-scopes) and
[craftService](/guide/app/craft-service).

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← 2. Derive instead of duplicate](/learn/02-derive)

[4. Compose services →](/learn/04-compose)

