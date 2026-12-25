---
url: https://craft-ts.github.io/craft/learn/02-derive.md
---
# 2. Derive instead of duplicate

**Goal:** give the list the operations that change it, next to the state rather
than scattered through the template.

## The insertion argument

The last argument of a primitive is an **insertion**: a generator that receives
the primitive's internals and **yields** what you want to expose on it.
`craftMethod` declares a named method; `update` computes the next value from the
current one.

`insertStatePipe` composes several insertions. Here it adds
`insertDeepYieldable()`, which makes each field of an item readable on its own
(`task.title`, `task.done`), followed by your methods.

## Style the finished tasks

Styles live in a sheet beside the component.

`src/app/tasks/tasks.style.ts`:

```ts
import {
  alignItems,
  craftStyles,
  defineStateAxis,
  display,
  gap,
  space,
  textDecorationLine,
  when,
} from '@craft-ts/style';

export const taskDone = defineStateAxis('done', ['true', 'false']);

export const taskList = craftStyles('taskList', {
  item: [
    display.flex,
    alignItems.center,
    gap(space(2)),
    when(taskDone.true, [textDecorationLine.lineThrough]),
  ],
});
```

A **state axis** (`done`) lists the values a piece of markup can be in. The
template keeps one constant class and says which state it is in with the
`data-done` attribute, so every visual state is listed in the sheet. See
[Styling a component](/guide/components/styles).

## The whole component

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
import {
  craftMethod,
  insertDeepYieldable,
  insertStatePipe,
  state,
} from '@craft-ts/core';
import { surface } from '../ui/ui.style';
import { initialTasks } from './task';
import { taskList } from './tasks.style';

export const TasksPage = craftComponent('TasksPage', function* () {
  const tasks = yield* state(
    'tasks',
    initialTasks,
    insertStatePipe(insertDeepYieldable(), function* ({ update }) {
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
      yield* craftMethod('toggle', (id: number) =>
        update((current) =>
          current.map((task) =>
            task.id === id ? { ...task, done: !task.done } : task,
          ),
        ),
      );
      yield* craftMethod('remove', (id: number) =>
        update((current) => current.filter((task) => task.id !== id)),
      );
    }),
  );

  return div({ class: surface.card }, [
    heading({ 'aria-label': 'Tasks' }, 'Tasks'),
    input('newTask', {
      type: 'text',
      placeholder: 'New task, then Enter',
      'aria-label': 'New task',
      *keydown(event) {
        if (event.key !== 'Enter') return;
        yield* tasks.add(event.currentTarget.value);
        event.currentTarget.value = '';
      },
    }),
    ul(
      forNode(
        tasks,
        { track: (task) => task.id, empty: () => li('Nothing to do') },
        (task) =>
          li(
            {
              class: taskList.item,
              'data-done': function* () {
                return `${yield* task.done()}`;
              },
            },
            [
              input('toggleTask', {
                type: 'checkbox',
                'aria-label': 'Done',
                checked: task.done,
                *change() {
                  yield* tasks.toggle(yield* task.id());
                },
              }),
              p(task.title),
              button(
                'removeTask',
                {
                  type: 'button',
                  *click() {
                    yield* tasks.remove(yield* task.id());
                  },
                },
                'Remove',
              ),
            ],
          ),
      ),
    ),
  ]);
});

export default TasksPage;
```

Type a title and press Enter, tick a box, remove a task.

Two things in the template:

- `forNode` takes an `empty` branch for the empty list.
- A field of an item, such as `task.title`, is passed as is to a binding. To read
  it in a generator, `yield* task.id()`.

## Control flow

Templates are TypeScript, so control flow is made of functions: `forNode`,
`ifNode`, `matchNode.exhaustive` and `deferNode`. A plain ternary also runs, but
the type of the component then no longer knows a branch existed; see
[Type-level tests](/guide/testing/type-level).

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← 1. Your first state](/learn/01-first-state)

[3. Move logic out of the component →](/learn/03-service)

