---
url: https://craft-ts.github.io/craft/guide/app/lazy-services.md
---
# Lazy services

`craftLazy(load)` code-splits a **service**, the way `loadComponent` code-splits a
component — and reuses the same retry and cache-busting engine.

**Use it when** an expensive dependency is only needed on some paths: a PDF
renderer, a chart library, an admin-only API client.
**Not for** a service every route needs — the extra round-trip buys nothing.

`craftLazy(load)` lazily imports a module **on demand** from inside an async craft driver — an
[`asyncProcess`](/guide/state/async-process) loader, or a route guard — reusing the
exact same retry + cache-busting engine as route lazy loading
([`loadComponent` / `loadChildren`](/guide/routing/route-load-errors)).

Use it when you want to code-split a **service function** (an exported `craftGen`, an API helper, a
heavy computation) and only fetch its chunk when it is actually needed, while keeping Craft's
`status` / `exception` / `reload` semantics.

## Why not a manual dynamic import?

The reflex is to reach for a manual `import()` and inject/call the result imperatively
(an `injectAsync`-style helper):

```ts
// ❌ manual: no status, no typed exceptions, no retry, not reactive
async function runSearch(q: string) {
  const { search } = await import('./search'); // may throw on a stale chunk
  return search(q); // exceptions are untyped, failures are unhandled
}
```

`craftLazy` replaces that with a first-class craft program:

| Concern                              | Manual `import()`      | `craftLazy`                                              |
| ------------------------------------ | ---------------------- | -------------------------------------------------------- |
| Loading / resolved / exception state | you wire it by hand    | inherited from the enclosing `asyncProcess` (`status()`) |
| Stale-chunk retry after a redeploy   | none                   | shared `withRetry` cache-busting engine                  |
| Import failure                       | an unhandled rejection | a typed `CRAFT_LAZY_LOAD_ERROR` exception                |
| The module's own business exceptions | erased to `any`        | preserved and propagated through the type system         |
| Recovery                             | manual `try/catch`     | `.pipe(catchTag(...))` or route `handleExceptions`       |

## Signature

```ts
craftLazy<T>(load: (helpers: CraftLazyLoadHelpers) => Promise<T>): CraftGenInvocation<never, T | CraftLazyLoadError>;

interface CraftLazyLoadHelpers {
  // Wrap the dynamic import so a chunk whose hashed URL went stale after a
  // redeploy is re-fetched with a cache-busting query param.
  withRetry<T>(moduleImport: Promise<T>): Promise<T>;
}
```

- `craftLazy(...)` is a [`craftGen`](/guide/concepts/generators) program: `yield*`-composable and
  [`.pipe(...)`](/guide/advanced/program-operators)-able.
- Its resolved value is the module `T`, **untouched** — the module's exported `craftGen`s keep their
  own exception unions.
- On a final import failure it returns a `CraftLazyLoadError` (`_tag: 'CRAFT_LAZY_LOAD_ERROR'`),
  which `craftGen` surfaces as a short-circuit → the enclosing resource's `status()` becomes
  `'exception'`.

::: warning It must run in an async driver
`craftLazy` awaits its import through the async program pump, so it can only be `yield*`-ed from an
**`asyncProcess` loader** or a **route guard**. It cannot be used inside a synchronous
[`craftMethod`](/guide/reactivity/craft-method) (that driver throws on an await request). A `craftMethod`
may only _trigger_ the enclosing `asyncProcess`.
:::

## With `asyncProcess`

The module to split — an exported `craftGen`:

```ts
// search.ts (its own chunk)
import { craftException, craftGen } from '@craft-ts/core';

export type Result = { readonly id: string; readonly label: string };

export const search = craftGen(function* (q: string) {
  if (q === '') return craftException({ _tag: 'E1' });
  if (q === '?') return craftException({ _tag: 'E2' });
  return [{ id: q, label: `Result for ${q}` }] as Result[];
});
```

One `asyncProcess` owns the module, a second one awaits it with
[`craftUntilSettled`](/guide/routing/guards) and calls the loaded function. Wrapping both in a
[`craftService`](/guide/app/craft-service) exposes a clean API:

```ts
import {
  asyncProcess,
  craftLazy,
  craftService,
  craftUntilSettled,
} from '@craft-ts/core';

export const { Search, provideSearch } = craftService(
  { name: 'Search', providedIn: 'toProvide' },
  function* () {
    // `searchModule.method(true)` loads the chunk; call it early to prefetch
    const searchModule = yield* asyncProcess('searchModule', {
      method: (prefetch: true) => prefetch,
      loader: function* () {
        return yield* craftLazy(({ withRetry }) =>
          withRetry(import('./search')),
        );
      },
    });

    // run a search on a user action: searchResult.method(q) sets the params
    yield* asyncProcess('searchResult', {
      method: (q: string) => q,
      loader: function* ({ params: q }) {
        const { search } = yield* craftUntilSettled(searchModule); // wait for the chunk
        return yield* search(q);
      },
    });
  },
);
```

Nothing is downloaded until `searchModule.method(true)` is called. `searchModule.status()` then walks
`idle → loading → resolved` (or `exception`), like any other `asyncProcess`.

To **prefetch** (the reactive equivalent of an eager `injectAsync`), call that method from an earlier
event, such as the focus of the control that starts the search:

```ts
import {
  asyncStateNode,
  button,
  craftComponent,
  div,
  forNode,
  span,
} from '@craft-ts/component';
import { withProviders } from '@craft-ts/core';
import { ui } from './lazy-services.style';

export const SearchBox = craftComponent('SearchBox', () =>
  div([
    button(
      'search',
      {
        type: 'button',
        focus: function* () {
          yield* Search.searchModule.method(true);
        },
        click: function* () {
          yield* Search.searchResult.method('craft');
        },
      },
      'Search',
    ),
    div({ class: ui.status }, [
      asyncStateNode(Search.searchResult, {
        idle: () => span('Type to search'),
        loading: () => span('Loading…'),
        exception: {
          CRAFT_LAZY_LOAD_ERROR: () => span('The search could not be loaded.'),
          E1: () => span('Enter a query.'),
          E2: () => span('Unsupported query.'),
        },
      }),
    ]),
    forNode(
      Search.searchResult.settledValue,
      { track: (result) => result.id, empty: () => span('No results') },
      (result) =>
        span(function* () {
          return (yield* result()).label;
        }),
    ),
  ]),
).pipe(withProviders(() => [provideSearch()]));
```

The `ui` sheet reserves the room the loading feedback takes:

```ts
import { asyncSlot, craftStyles, unit } from '@craft-ts/style';

export const ui = craftStyles('lazySearch', {
  status: [asyncSlot.reserved({ block: unit.rem(1.5) })],
});
```

Mount `provideSearch()` on the component or route that owns this loading and
search state. `toProvide` gives that owner one lazy instance. If its
configuration comes from component inputs, pass it once with
`withProviders(({ ... }) => [...])`; the service itself is then resolved with `Search()`.

Exception propagation is fully typed, with **no** manual plumbing:

- `craftLazy` may add `CRAFT_LAZY_LOAD_ERROR`;
- `craftUntilSettled(searchModule)` relays it to `searchResult`;
- `search(q)` relays its own `E1 | E2`.

So the codes of `searchResult` are exactly `'CRAFT_LAZY_LOAD_ERROR' | 'E1' | 'E2'`: the template
above does not compile with one of them left unhandled.

## In routes

Guards are async drivers too, so you can `yield* craftLazy(...)` directly inside them.
A failed import surfaces as `CRAFT_LAZY_LOAD_ERROR` and flows into the route's
[exception handlers](/guide/concepts/exceptions), exactly like any other guard exception:

```ts
import {
  catchTag,
  craftExceptionHandler,
  craftRoute,
  craftRoutes,
} from '@craft-ts/core';
import { loadCraftComponent } from '@craft-ts/component';

export const { searchRoutes } = craftRoutes('search', [
  craftRoute(
    'search',
    {
      ...loadCraftComponent(async () => SearchBox),
      canActivate: function* () {
        const { search } = yield* craftLazy(({ withRetry }) =>
          withRetry(import('./search')),
        );
        yield* search('craft'); // may raise E1 | E2
        return true;
      },
    },
    {
      // one handler per code the guard can produce
      CRAFT_LAZY_LOAD_ERROR: craftExceptionHandler(function* ({ redirectUrl }) {
        return redirectUrl('/offline');
      }),
      E1: craftExceptionHandler(function* ({ redirectUrl }) {
        return redirectUrl('/');
      }),
      E2: craftExceptionHandler(function* ({ globalError }) {
        return globalError();
      }),
    },
  ).withProviders(() => [provideSearch()]),
]);
```

This is the code-splitting counterpart of a lazy `loadComponent`: instead of splitting the
_component_, you split the _data-loading logic_ it depends on, with the same retry + error screen
guarantees as [Route Load Errors](/guide/routing/route-load-errors).

## Handling the load error

`CRAFT_LAZY_LOAD_ERROR` is an ordinary craft exception, so all the usual tools apply.

**Catch it at the source** (fall back to another module or a default), which removes it from the
exception union:

```ts
      loader: function* () {
        return yield* craftLazy(({ withRetry }) =>
          withRetry(import('./search')),
        ).pipe(
          catchTag('CRAFT_LAZY_LOAD_ERROR', function* () {
            return yield* craftLazy(({ withRetry }) =>
              withRetry(import('./search-fallback')),
            );
          }),
        );
      },
```

**Catch a business exception of the loaded function** — `search(q)` is itself a pipeable `craftGen`:

```ts
      loader: function* ({ params: q }) {
        const { search } = yield* craftUntilSettled(searchModule);
        return yield* search(q).pipe(
          catchTag('E1', function* () {
            const none: Result[] = [];
            return none;
          }),
          // E2 stays in searchResult.exception()
        );
      },
```

**Read it reactively** — anything left uncaught keeps `status()` at `'exception'`. Read it with
`yield* searchResult.exception()` or `yield* searchResult.hasException()`, or render one handler per
code with `asyncStateNode`, as above.

See [Program Operators](/guide/advanced/program-operators) for `catchTag` / `catchTag.exhaustive`.

## Retry & cache-busting

`withRetry(import(...))` is what makes a stale chunk recover after a redeploy: on failure the chunk
URL is re-fetched with a cache-busting query param. The attempt/back-off policy is injectable and
defaults to the shared craft loader retry (one retry, 250 ms):

```ts
import { craftAppConfig, provideCraftLazyLoadRetry } from '@craft-ts/core';

export const appConfig = craftAppConfig().pipe(
  withProviders(() => [
    provideCraftLazyLoadRetry({
      attempts: 2,
      delayMs: (_error, context) => 250 * context.attempt,
      shouldRetry: (error) => error instanceof TypeError,
    }),
  ]),
);
```

The cache-busting `import(url)` goes through the `CraftDynamicImport` service. This is the very same engine as [route load retry](/guide/routing/route-load-errors), so a
`craftLazy` import and a lazy route load behave identically under a bad deployment.

## API

| Export                                                     | Purpose                                                          |
| ---------------------------------------------------------- | ---------------------------------------------------------------- |
| `craftLazy(load)`                                          | Lazily import a module from an async craft driver.               |
| `CraftLazyLoadHelpers`                                     | The `{ withRetry }` helpers passed to `load`.                    |
| `CraftLazyLoadError` / `CRAFT_LAZY_LOAD_ERROR_CODE`        | The exception (and its code) returned on a final import failure. |
| `provideCraftLazyLoadRetry(config)` / `CraftLazyLoadRetry` | Configure the `craftLazy` retry policy.                          |
| `CraftDynamicImport`                                       | The dynamic `import(url)` used for cache-busting.                |

## See Also

- [craftService](/guide/app/craft-service)
- [asyncProcess](/guide/state/async-process) — the usual driver for `craftLazy`
- [Route load errors](/guide/routing/route-load-errors) — the same retry engine
