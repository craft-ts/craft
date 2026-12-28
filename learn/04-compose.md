---
url: https://craft-ts.github.io/craft/learn/04-compose.md
---
# 4. Compose services

**Goal:** understand `yield*`, the one idea the whole library is built on.

## A service that uses a service

`src/app/tasks/task-stats.service.ts`:

```ts
import { craftComputed, craftService } from '@craft-ts/core';
import { TaskList } from './task-list.service';

export const { TaskStats, provideTaskStats } = craftService(
  { name: 'TaskStats', providedIn: 'toProvide' },
  function* () {
    const { tasks } = yield* TaskList();

    const progress = yield* craftComputed('progress', function* () {
      const all = yield* tasks();
      const done = all.filter((task) => task.done).length;
      return all.length === 0 ? 0 : Math.round((done / all.length) * 100);
    });
    yield* craftComputed('progressLabel', function* () {
      return `${yield* progress()}% done`;
    });
  },
);
```

`yield* TaskList()` asks for the service. The type of `TaskStats` now carries
`TaskList` as a dependency: the route check, the testing register and the
dependency graph all read that type.

## Why a generator?

A generator can hand control back to its caller at each `yield`. Craft uses that
as a collection channel: each `yield*` says "I need this" to the runtime, which
resolves it and records it. In practice the whole rule is:

> Every named entity yields what it does not own. A factory, a computed, a method:
> each one records **its** dependencies with `yield*`.

`progress` does not own `tasks`, so it yields it, inside the computed, so that the
read is recorded on `progress` and not on the factory. `progressLabel` yields
`progress` in the same way, and adds the text around the number.

::: warning A primitive is single-use
Each `state(...)` or `query(...)` call produces one generator, consumed exactly
once. Do not store one and `yield*` it twice.
:::

## Show it

Provide the new service on the page, next to the first one, and bind the label:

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
import { provideTaskStats, TaskStats } from './task-stats.service';
import { taskList } from './tasks.style';

export const TasksPage = craftComponent('TasksPage', () =>
  div({ class: surface.card }, [
    heading({ 'aria-label': 'Tasks' }, 'Tasks'),
    p(TaskList.tasks.remainingLabel),
    p(TaskStats.progressLabel),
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
).pipe(withProviders(() => [provideTaskList(), provideTaskStats()]));

export default TasksPage;
```

The page shows `50% done`. Tick the other box and it becomes `100% done`.

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← 3. Move logic out of the component](/learn/03-service)

[5. Load server data →](/learn/05-load-data)

