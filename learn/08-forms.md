---
url: https://craft-ts.github.io/craft/learn/08-forms.md
---
# 8. Build a form

**Goal:** a "new task" form with validation and submission, derived from state.

## A form is a state

There is no `FormBuilder`. `insertForm` derives a form from a state:

`src/app/tasks/task-list.service.ts`:

```ts
import {
  cMaxLength,
  cRequired,
  craftComputed,
  craftException,
  craftService,
  formAttributes,
  insertForm,
  insertFormSubmit,
  insertQueryPipe,
  insertReactOnMutation,
  mutation,
  query,
  selectFormTree,
  state,
} from '@craft-ts/core';
import type { Task } from './task';
import { createTask, fetchTasks, saveTask } from './task-api';

export const { TaskList, provideTaskList } = craftService(
  { name: 'TaskList', providedIn: 'toProvide' },
  function* () {
    const addTask = yield* mutation('addTask', {
      method: ({ title }: { title: string }) =>
        title.trim() === ''
          ? craftException({ _tag: 'TITLE_REQUIRED' }, { title })
          : title.trim(),
      loader: function* ({ params }) {
        return yield* createTask(params);
      },
    });

    yield* state(
      'newTask',
      { title: '' },
      insertForm(function* (form) {
        yield* selectFormTree(form, 'title', function* (title) {
          yield* formAttributes(title, {
            validators: [cRequired(), cMaxLength({ maxLength: 80 })],
          });
        });
      }, insertFormSubmit(addTask)),
    );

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

- `insertForm` takes a generator that receives the form. Each call in it is typed
  by the context it is given.
- `selectFormTree(form, 'title', …)` declares the field. It is lazy: the branch is
  created when you call `selectTitle()`.
- `formAttributes` adds the validators to that field.
- `cRequired` and `cMaxLength` are built-in validators. Others are on
  [Validation](/guide/forms/validation).
- `insertFormSubmit(addTask)` wires submission to the mutation, so the form knows
  when it is submitting. `addTask` now takes `{ title }`, the value of the form.

## The page

The component becomes a generator again, to read the field:

`src/app/tasks/tasks.ts`:

```ts
import {
  asyncStateNode,
  button,
  craftComponent,
  div,
  fieldErrorNode,
  form,
  forNode,
  heading,
  input,
  li,
  p,
  pendingNode,
  ul,
} from '@craft-ts/component';
import { CraftFieldDirective, withProviders } from '@craft-ts/core';
import { shell } from '../app.style';
import { surface } from '../ui/ui.style';
import { provideTaskList, TaskList } from './task-list.service';
import { provideTaskStats, TaskStats } from './task-stats.service';
import { taskList } from './tasks.style';

export const TasksPage = craftComponent('TasksPage', function* () {
  return div({ class: surface.card }, [
    heading({ 'aria-label': 'Tasks' }, 'Tasks'),
    div({ class: shell.status }, [
      asyncStateNode(TaskList.tasks, {
        busy: () => p({ class: surface.note }, 'Loading tasks…'),
      }),
    ]),
    form(
      'newTaskForm',
      {
        noValidate: true,
        *submit(event) {
          event.preventDefault();
          yield* TaskList.newTask.form.submit();
        },
      },
      [
        input('newTaskTitle', {
          type: 'text',
          placeholder: 'New task',
          'aria-label': 'New task',
        })
          .pipe(CraftFieldDirective(yield* TaskList.newTask.form.selectTitle()))
          .pipe(
            fieldErrorNode.exhaustive({
              required: () => p('A title is required.'),
              maxLength: () => p('A title has 80 characters at most.'),
            }),
          ),
        button(
          'addTask',
          { type: 'submit', disabled: TaskList.newTask.form.submitting },
          'Add',
        ),
      ],
    ),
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
      button(
        'showAll',
        {
          type: 'button',
          click: TaskStats.filters.showAll,
        },
        'All',
      ),
      button(
        'showOpen',
        {
          type: 'button',
          click: TaskStats.filters.showOpen,
        },
        'Open',
      ),
      button(
        'showDone',
        {
          type: 'button',
          click: TaskStats.filters.showDone,
        },
        'Done',
      ),
      p(TaskList.tasks.remainingLabel),
      p(TaskStats.progressLabel),
      ul(
        forNode(
          TaskStats.visible,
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
  ]);
}).pipe(withProviders(() => [provideTaskList(), provideTaskStats()]));

export default TasksPage;
```

- `CraftFieldDirective` binds the input to the field.
- `fieldErrorNode.exhaustive` requires a message for every validator.
- `noValidate` lets your messages replace the browser's own.

Submit an empty form to see the validation message, then a title that already
exists. The input keeps its text after a successful submit.

See [Forms](/guide/forms/) for nested forms and reshaping server errors.

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← 7. Put state in the URL](/learn/07-url-state)

[9. Wire up routing →](/learn/09-routing)

