---
url: https://craft-ts.github.io/craft/learn/09-routing.md
---
# 9. Wire up routing

**Goal:** a second route with a parameter, and links that only accept routes that
exist.

## The parameter

`src/app/tasks/task-id.ts`:

```ts
import { pathParams } from '@craft-ts/core';

export const taskIdParam = pathParams('taskId');
```

The server gets a way to read one task:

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

export function* fetchTask(id: string) {
  yield* craftSleep(400);
  const found = rows.find((row) => String(row.id) === id);
  return found ?? craftException({ _tag: 'TASK_NOT_FOUND' }, { id });
}
```

## The page

`src/app/tasks/task-details.service.ts`:

```ts
import { craftComputed, craftService, query } from '@craft-ts/core';
import { fetchTask } from './task-api';
import { taskIdParam } from './task-id';

export const { TaskDetails, provideTaskDetails } = craftService(
  { name: 'TaskDetails', providedIn: 'toProvide' },
  function* () {
    const taskId = yield* taskIdParam();

    // oxlint-disable-next-line craft-ts/prefer-insert-entity-cache -- only this page reads one task
    yield* query(
      'task',
      {
        params: taskId,
        loader: function* ({ params }) {
          return yield* fetchTask(params);
        },
      },
      function* ({ settledState }) {
        yield* craftComputed('title', function* () {
          return (yield* settledState()).title;
        });
      },
    );
  },
);
```

The query's `params` is the URL parameter: a new `taskId` loads a new task.

`src/app/tasks/task-details.ts`:

```ts
import {
  a,
  asyncStateNode,
  craftComponent,
  div,
  heading,
  p,
  pendingNode,
} from '@craft-ts/component';
import { CraftRouterLink, withProviders } from '@craft-ts/core';
import { shell } from '../app.style';
import { surface } from '../ui/ui.style';
import { provideTaskDetails, TaskDetails } from './task-details.service';

export const TaskDetailsPage = craftComponent('TaskDetailsPage', () =>
  div({ class: surface.card }, [
    heading({ 'aria-label': 'Task' }, 'Task'),
    a('back', { href: '/tasks' }, 'Back to the list').pipe(
      CraftRouterLink({ to: 'tasks' }),
    ),
    div({ class: shell.status }, [
      asyncStateNode(TaskDetails.task, {
        busy: () => p({ class: surface.note }, 'Loading task…'),
        exception: {
          TASK_NOT_FOUND: () => p('This task does not exist.'),
        },
      }),
    ]),
    div([p(TaskDetails.task.title)]).pipe(pendingNode()),
  ]),
).pipe(withProviders(() => [provideTaskDetails()]));

export default TaskDetailsPage;
```

In the list, the title becomes a link:

`src/app/tasks/tasks.ts`:

```ts
import {
  a,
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
import {
  CraftFieldDirective,
  CraftRouterLink,
  withProviders,
} from '@craft-ts/core';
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
      p(function* () {
        return `${yield* TaskList.tasks.remaining()} left`;
      }),
      p(function* () {
        return `${yield* TaskStats.progress()}% done`;
      }),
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
                a('openTask', { href: '/tasks' }, function* () {
                  const { title } = yield* task();
                  return title;
                }).pipe(
                  CraftRouterLink(function* () {
                    const { id } = yield* task();
                    return { to: 'tasks/:taskId', params: { taskId: `${id}` } };
                  }),
                ),
              ],
            ),
        ),
      ),
    ]).pipe(pendingNode()),
  ]);
}).pipe(withProviders(() => [provideTaskList(), provideTaskStats()]));

export default TasksPage;
```

`CraftRouterLink` takes `{ to, params, queryParams }`. All of it is checked
against the declared paths: a mistyped path or a missing `taskId` does not
compile. To navigate from code, `yield* CraftRouter.navigate({ to: 'tasks' })`
takes the same input.

## The check that pays for all of this

`src/app/app.routes.ts`:

```ts
import { taskIdParam } from './tasks/task-id';
import { taskFilters } from './tasks/task-filters';
/* oxlint-disable require-yield -- Route exception outcomes are synchronous by design. */
import { loadCraftComponent } from '@craft-ts/component';
import {
  assertExhaustiveRouteExceptions,
  craftExceptionHandler,
  craftRoute,
  craftRoutes,
  type AssertCraftRouteRegistry,
  type CanRun,
  type ComponentDepsOf,
  type CraftRouteRegistry,
  type CraftRouteRegistryMismatch,
  type RouteCheckedDI,
  type RouteProvidedNamesOf,
} from '@craft-ts/core';

export const { appRoutes } = craftRoutes('app', [
  craftRoute(
    '',
    {
      ...loadCraftComponent(({ withRetry }) =>
        withRetry(import('./home-page')).then(
          (module: typeof import('./home-page')) => module.default,
        ),
      ),
    },
    {},
  ),
  craftRoute(
    'about',
    {
      ...loadCraftComponent(({ withRetry }) =>
        withRetry(import('./about-page')).then(
          (module: typeof import('./about-page')) => module.default,
        ),
      ),
    },
    {
      HttpError: craftExceptionHandler(function* ({ globalError }) {
        return globalError();
      }),
    },
  ),
  craftRoute(
    'services',
    {
      ...loadCraftComponent(({ withRetry }) =>
        withRetry(import('./services-page')).then(
          (module: typeof import('./services-page')) => module.default,
        ),
      ),
    },
    {
      HttpError: craftExceptionHandler(function* ({ globalError }) {
        return globalError();
      }),
    },
  ),
  craftRoute(
    'tasks',
    {
      ...loadCraftComponent(({ withRetry }) =>
        withRetry(import('./tasks/tasks')).then(
          ({ default: component }) => component,
        ),
      ),
      queryParams: [taskFilters],
    },
    {},
  ),
  craftRoute(
    'tasks/:taskId',
    {
      ...loadCraftComponent(({ withRetry }) =>
        withRetry(import('./tasks/task-details')).then(
          ({ default: component }) => component,
        ),
      ),
      pathParams: { taskId: taskIdParam },
    },
    {
      // The page prints this one itself: let it mount.
      TASK_NOT_FOUND: craftExceptionHandler(function* ({ noop }) {
        return noop();
      }),
    },
  ),
]);

assertExhaustiveRouteExceptions(appRoutes);

type _CheckHomePageDI = RouteCheckedDI<
  ComponentDepsOf<(typeof import('./home-page'))['default']>,
  'CraftRouter',
  never,
  'component: home-page'
>;
type _CanRunHomePage = CanRun<_CheckHomePageDI>;

type _CheckAboutPageDI = RouteCheckedDI<
  ComponentDepsOf<(typeof import('./about-page'))['default']>,
  'CraftRouter',
  never,
  'component: about-page'
>;
type _CanRunAboutPage = CanRun<_CheckAboutPageDI>;

type _CheckServicesPageDI = RouteCheckedDI<
  ComponentDepsOf<(typeof import('./services-page'))['default']>,
  'CraftRouter',
  never,
  'component: services-page'
>;
type _CanRunServicesPage = CanRun<_CheckServicesPageDI>;

type TasksRoute = Extract<
  (typeof appRoutes)['_routes'][number],
  { path: 'tasks' }
>;
type _CheckTasksPageDI = RouteCheckedDI<
  ComponentDepsOf<(typeof import('./tasks/tasks'))['default']>,
  'CraftRouter' | RouteProvidedNamesOf<TasksRoute>,
  never,
  'component: tasks'
>;
type _CanRunTasksPage = CanRun<_CheckTasksPageDI>;

type TaskDetailsRoute = Extract<
  (typeof appRoutes)['_routes'][number],
  { path: 'tasks/:taskId' }
>;
type _CheckTaskDetailsPageDI = RouteCheckedDI<
  ComponentDepsOf<(typeof import('./tasks/task-details'))['default']>,
  'CraftRouter' | RouteProvidedNamesOf<TaskDetailsRoute>,
  never,
  'component: task-details'
>;
type _CanRunTaskDetailsPage = CanRun<_CheckTaskDetailsPageDI>;

// The path registry is written out: inferred from the routes, it would be
// circular as soon as a page uses `CraftRouterLink`.
type AppRoutePath = '' | 'about' | 'services' | 'tasks' | 'tasks/:taskId';

type AppRouteRegistry = CraftRouteRegistry<
  AppRoutePath,
  {
    tasks: { queryParams: { show: string } };
    'tasks/:taskId': { pathParams: { taskId: typeof taskIdParam } };
  }
>;

// Fails to compile when the list above and the routes disagree.
type _RouteRegistryMismatches = AssertCraftRouteRegistry<
  CraftRouteRegistryMismatch<AppRouteRegistry, typeof appRoutes.META_PATHS>
>;

declare module '@craft-ts/core' {
  interface CraftRouterRoutesRegistry {
    App: AppRouteRegistry;
  }
}
```

Three things changed:

1. The `tasks/:taskId` route, its `pathParams` and its check.
2. The loading query can fail with `TASK_NOT_FOUND`, so the route must say what to
   do with it. `noop()` mounts the page, which prints the message itself. Other
   choices, such as a redirect, are on
   [Route exception handling](/guide/routing/exception-handling).
3. The **path registry** at the end writes the paths out instead of using
   `typeof appRoutes.META_PATHS`: inferring the list from the routes becomes
   circular as soon as a page uses `CraftRouterLink` (`TS7022`). Add each new
   route to `AppRoutePath`, with its query or path parameters in the second
   argument of `CraftRouteRegistry`. `AssertCraftRouteRegistry` fails to compile,
   and names the path, when the list and the routes disagree.

Click a title, then **Back to the list**. Open `/tasks/99` to see the message for
an unknown task.

## Let the CLI write a route

The CLI can write the loader, the check and the registry entry for a component
that already exists:

```shell
npx craft route add reports --component src/app/reports/reports#ReportsPage
```

`--component` takes `file#Export`. Use `--dry-run` first to see the changes. You
do not need it for this tutorial.

## Later

- `assertExhaustiveRouteExceptions(appRoutes)`, already in the file, checks that
  every reachable exception code has a handler.
- The checks are unused type aliases: deleting one still compiles. The
  [architecture tests](/guide/testing/architecture#assertroutediproofs) fail
  instead.
- A slow route can show a pending screen:
  [Non-blocking navigation](/guide/routing/pending-ui).

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← 8. Build a form](/learn/08-forms)

[10. Test what you wrote →](/learn/10-testing)

