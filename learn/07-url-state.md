---
url: https://craft-ts.github.io/craft/learn/07-url-state.md
---
# 7. Put state in the URL

**Goal:** make the All / Open / Done filter survive a refresh and a copied link.

## `queryParams` is a state that lives in the URL

`src/app/tasks/task-filters.ts`:

```ts
import { craftMethod, queryParamCodec, queryParams } from '@craft-ts/core';

export const taskFilters = queryParams(
  'taskFilters',
  {
    state: {
      show: {
        fallbackValue: 'all',
        codec: queryParamCodec.literal(['all', 'open', 'done']),
      },
    },
  },
  function* ({ patch }) {
    yield* craftMethod('showAll', () => patch({ show: 'all' }));
    yield* craftMethod('showOpen', () => patch({ show: 'open' }));
    yield* craftMethod('showDone', () => patch({ show: 'done' }));
  },
);
```

Each parameter declares a `fallbackValue`, used when it is absent from the URL,
and a **codec**, which converts between the URL string and your type.
`queryParamCodec` ships the common ones: `integer()`, `boolean()`,
`literal([...])`, dates and more. A value the codec refuses, such as `?show=nope`,
falls back to `all`.

A write **replaces** the current history entry: changing the filter does not add
an entry, so the browser's back button leaves the page rather than undoing the
filter. See [URL state](/guide/state/url-state).

## The route owns the parameters

`src/app/app.routes.ts`:

```ts
import { taskFilters } from './tasks/task-filters';
/* oxlint-disable require-yield -- Route exception outcomes are synchronous by design. */
import { loadCraftComponent } from '@craft-ts/component';
import {
  assertExhaustiveRouteExceptions,
  craftExceptionHandler,
  craftRoute,
  craftRoutes,
  type CanRun,
  type ComponentDepsOf,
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
          (module: typeof import('./tasks/tasks')) => module.default,
        ),
      ),
      queryParams: [taskFilters],
    },
    {},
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

declare module '@craft-ts/core' {
  interface CraftRouterRoutesRegistry {
    App: typeof appRoutes.META_PATHS;
  }
}
```

Two changes: `queryParams: [taskFilters]` on the route, and the check for
`tasks`, which now says that this route provides them
(`RouteProvidedNamesOf<TasksRoute>`).

## Filter the list

The service exposes the filters and derives the visible tasks from both:

`src/app/tasks/task-stats.service.ts`:

```ts
import {
  craftComputed,
  craftExpose,
  craftService,
  settled,
} from '@craft-ts/core';
import { taskFilters } from './task-filters';
import { TaskList } from './task-list.service';

export const { TaskStats, provideTaskStats } = craftService(
  { name: 'TaskStats', providedIn: 'toProvide' },
  function* () {
    const { tasks } = yield* TaskList();
    const filters = yield* taskFilters();
    yield* craftExpose('filters', filters);

    yield* craftComputed('visible', function* () {
      const all = yield* settled(tasks);
      const { show } = yield* filters();
      return show === 'all'
        ? all
        : all.filter((task) => task.done === (show === 'done'));
    });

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

`src/app/tasks/tasks.ts`:

```ts
import {
  asyncStateNode,
  button,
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
  ]),
).pipe(withProviders(() => [provideTaskList(), provideTaskStats()]));

export default TasksPage;
```

Click **Done**: the address becomes `?show=done`. Reload, or open the address in
another tab, and the filter is still there.

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← 6. Write server data](/learn/06-mutate-data)

[8. Build a form →](/learn/08-forms)

