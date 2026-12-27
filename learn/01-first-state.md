---
url: https://craft-ts.github.io/craft/learn/01-first-state.md
---
# 1. Your first state

**Goal:** get a reactive list on screen, and meet the two building blocks you
will use in every step: `craftComponent` and a primitive.

## Create the app

The whole tutorial edits the app that [`craft create`](/guide/create-project)
writes. You need Node.js 24.11+ and Git.

```shell
npx --yes --package @craft-ts/dev-tools craft create my-app --yes --i18n=none
cd my-app
npm install
npm run dev
```

`--yes` accepts the defaults without asking: a frontend app with the `basic`
design system. `--i18n=none` leaves out translation, so the text in your code is
the text on screen. `npm run dev` prints the address to open.

Keep these two commands at hand; every step ends with them:

```shell
npm run typecheck
npm run lint
```

## A first feature

Create the folder `src/app/tasks/`. A task is a plain type, with two tasks to
start with.

`src/app/tasks/task.ts`:

```ts
export type Task = {
  readonly id: number;
  readonly title: string;
  readonly done: boolean;
};

export const initialTasks: Task[] = [
  { id: 1, title: 'Read step 1', done: true },
  { id: 2, title: 'Add a task', done: false },
];
```

The page is a component:

`src/app/tasks/tasks.ts`:

```ts
import {
  craftComponent,
  div,
  forNode,
  heading,
  li,
  ul,
} from '@craft-ts/component';
import { state } from '@craft-ts/core';
import { surface } from '../ui/ui.style';
import { initialTasks } from './task';

export const TasksPage = craftComponent('TasksPage', function* () {
  const tasks = yield* state('tasks', initialTasks);

  return div({ class: surface.card }, [
    heading({ 'aria-label': 'Tasks' }, 'Tasks'),
    ul(
      forNode(tasks, { track: (task) => task.id }, (task) =>
        li(function* () {
          return (yield* task()).title;
        }),
      ),
    ),
  ]);
});

export default TasksPage;
```

A Craft component is a **function**, not a class. `craftComponent` takes two
arguments:

| Argument      | What it is                                                 |
| ------------- | ---------------------------------------------------------- |
| `'TasksPage'` | the component's name, used by the tooling and by host tags |
| `function*`   | the component itself: it declares, then returns nodes      |

There is no class, no decorator, no separate HTML file and no host element
wrapped around your markup. The nodes are built with helpers such as `div`, `ul`
and `li`.

## Inputs and outputs

The tutorial's page takes no input, but most components do. They are the
**members of its single parameter**, typed with `Input<T>` and
`Output<Handler>`. This example stands apart from the app you are building:

```ts
import {
  Input,
  Output,
  button,
  craftComponent,
  div,
  span,
} from '@craft-ts/component';
import { deepYieldable, emitOutput } from '@craft-ts/core';

type User = { name: string };

const UserCard = craftComponent(
  'UserCard',
  function* (inputs: {
    readonly user: Input<User>;
    readonly onRemove: Output<(user: User) => void>;
  }) {
    const user = deepYieldable(inputs.user);
    const { onRemove } = inputs;

    return div([
      span(user.name),
      button(
        'remove',
        {
          type: 'button',
          *click() {
            yield* emitOutput(onRemove, yield* user());
          },
        },
        'Remove',
      ),
    ]);
  },
);
```

An `Input<T>` is a yieldable reader: `yield* user()` reads the current value, and
`deepYieldable` keeps `user.name` a reader. An `Output<H>` is a callback: call it
with `yield* emitOutput(onRemove, value)`.
At the call site you pass the reader itself, as in
`UserCard({ user: task, onRemove })`.

## The primitive

`state('tasks', initialTasks)` declares a piece of reactive state.

- **A primitive is named.** The first argument is always the name. It identifies
  this state in logs, snapshots and the dependency graph.
- **`yield*` resolves it** to a reference, `tasks`. You read the value with
  `yield* tasks()` inside a generator, and pass `tasks` itself to a binding such
  as `forNode`.

Each item handed to `forNode` is a reader too: `yield* task()` reads it, which is
why the text of the `li` is a generator. `track` is the stable identity that lets
the renderer reuse and move nodes.

## Give the page a URL

A page is reachable once a route names it. Add the `tasks` route, at the end of
the list, and the matching check at the end of the file:

`src/app/app.routes.ts`:

```ts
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

type _CheckTasksPageDI = RouteCheckedDI<
  ComponentDepsOf<(typeof import('./tasks/tasks'))['default']>,
  'CraftRouter',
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

`loadCraftComponent` loads the page on demand. `_CheckTasksPageDI` makes the
compiler verify that everything the page needs is available on that route; step 9
comes back to it.

Then add the link in the navigation:

`src/app/app.ts`:

```ts
import {
  a,
  CraftRouterOutlet,
  craftComponent,
  div,
  main,
  nav,
  span,
} from '@craft-ts/component';
import { CraftRouterLink } from '@craft-ts/core';
import { appTheme } from './ui/ui.style';
import { shell } from './app.style';

export const App = craftComponent('App', () =>
  div({ class: [appTheme.root, shell.root] }, [
    nav({ class: shell.nav }, [
      a('home', { class: shell.link, 'aria-label': 'Home' }, 'Home').pipe(
        CraftRouterLink({ to: '' }),
      ),
      a(
        'services',
        { class: shell.link, 'aria-label': 'Services' },
        'Services',
      ).pipe(CraftRouterLink({ to: 'services' })),
      a('about', { class: shell.link, 'aria-label': 'About' }, 'About').pipe(
        CraftRouterLink({ to: 'about' }),
      ),
      a('tasks', { class: shell.link, 'aria-label': 'Tasks' }, 'Tasks').pipe(
        CraftRouterLink({ to: 'tasks' }),
      ),

      span({ class: shell.badge }, 'Experimental · feedback welcome'),
    ]),
    main({ class: shell.main }, CraftRouterOutlet()),
  ]),
);
```

Open **Tasks** in the header: the two tasks are listed.

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.


[← Overview](/learn/)

[2. Derive instead of duplicate →](/learn/02-derive)

