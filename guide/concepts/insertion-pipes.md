---
url: https://craft-ts.github.io/craft/guide/concepts/insertion-pipes.md
---
# Composing insertions

Each primitive accepts one insertion. To compose several, write one insertion
that hands its context to [`craftPipe`](/guide/concepts/insertions):

```typescript
function* (context) {
  yield* craftPipe(context, first, second);
}
```

The primitive types `context` before `craftPipe` is resolved, so every member
gets the right contextual type, `identifier` included. Members run from left to
right, and each member can read what the members before it exposed through
`insertions`. Like any insertion, each member is a `function* (context) { … }`
that yields what it exposes (see [Insertions](/guide/concepts/insertions)).

`craftPipe` composes at least two insertions. A single one is passed to the
primitive directly:

```typescript
yield* state('counter', 0, function* ({ update }) {
  yield* craftMethod('increment', () => update((value) => value + 1));
});
```

## State

```ts
  const counter = yield* state('counter', 0, function* (context) {
    yield* craftPipe(
      context,
      function* ({ update }) {
        yield* craftMethod('increment', () => update((value) => value + 1));
      },
      function* ({ state, insertions }) {
        yield* craftComputed('isOdd', function* () {
          return (yield* state()) % 2 === 1;
        });
        yield* craftMethod('incrementAndReport', function* () {
          yield* insertions.increment();
          return yield* state();
        });
      },
    );
  });
```

## Query

```ts
  const users = yield* query(
    'users',
    {
      params: () => ({ page: 1 }),
      loader: ({ params }) => loadUsers(params.page),
    },
    function* (context) {
      yield* craftPipe(
        context,
        insertQueryCache({ staleTime: 30_000 }),
        function* ({ reload }) {
          yield* craftMethod('reloadUsers', () => reload());
        },
      );
    },
  );
```

## Query with an identifier

```ts
import {
  craftComputed,
  craftGen,
  craftPipe,
  insertPaginationPlaceholderData,
  insertQueryCache,
  insertReactOnMutation,
  mutation,
  query,
  removeOne,
} from '@craft-ts/core';

type User = { readonly id: string; readonly name: string };

export const loadedUser = craftGen(function* (
  loadUser: (id: string) => Promise<User>,
) {
  return yield* query(
    'user',
    {
      params: () => ({ id: 'a' }),
      identifier: ({ id }) => id,
      loader: ({ params }) => loadUser(params.id),
    },
    function* (context) {
      yield* craftPipe(
        context,
        function* ({ resourceById }) {
          yield* craftComputed('cachedIds', function* () {
            return Object.keys((yield* resourceById()) ?? {});
          });
        },
        // The second member reads what the first one exposed.
        function* ({ insertions }) {
          yield* craftComputed('cachedCount', function* () {
            return (yield* insertions.cachedIds()).length;
          });
        },
      );
    },
  );
});
```

With reactions to a mutation, a cache and a placeholder:

```ts
export const userList = craftGen(function* (
  loadUsers: (page: number) => Promise<User[]>,
) {
  const deleteUser = yield* mutation('deleteUser', {
    method: (id: string) => id,
    identifier: (id) => id,
    loader: async ({ params }) => params,
  });
  return yield* query(
    'users',
    {
      params: () => ({ page: 1 }),
      identifier: ({ page }) => `${page}`,
      loader: ({ params }) => loadUsers(params.page),
    },
    function* (context) {
      yield* craftPipe(
        context,
        insertQueryCache({ staleTime: 30_000 }),
        insertReactOnMutation(deleteUser, {
          filter: ({ mutationIdentifier, queryResource }) =>
            !!queryResource.value()?.some((u) => u.id === mutationIdentifier),
          optimisticUpdate: ({ queryResource, mutationIdentifier }) =>
            removeOne({
              entities: queryResource.value() ?? [],
              id: mutationIdentifier,
            }),
        }),
        function* ({ resourceById }) {
          yield* craftComputed('cachedPages', function* () {
            return Object.keys((yield* resourceById()) ?? {});
          });
        },
        // On a query with an `identifier`, keep the placeholder last.
        insertPaginationPlaceholderData({ initialValue: Array<User>() }),
      );
    },
  );
});
```

## Mutation

```ts
  const saveUser = yield* mutation(
    'saveUser',
    {
      method: (user: User) => user,
      loader: ({ params }) => save(params),
    },
    function* (context) {
      yield* craftPipe(
        context,
        function* ({ resource }) {
          yield* craftMethod('reload', () => resource.reload());
        },
        function* ({ insertions }) {
          yield* craftMethod('retry', () => insertions.reload());
        },
      );
    },
  );
```

## URL state

```ts
  const filters = yield* queryParams(
    'filters',
    {
      state: {
        page: { fallbackValue: 1, codec: queryParamCodec.integer() },
        search: { fallbackValue: '', codec: queryParamCodec.string() },
      },
    },
    function* (context) {
      yield* craftPipe(
        context,
        function* ({ state }) {
          yield* craftComputed('hasSearch', function* () {
            return (yield* state()).search.length > 0;
          });
        },
        function* ({ state, patch }) {
          yield* craftMethod('nextPage', function* () {
            const current = yield* state();
            return yield* patch({ page: current.page + 1 });
          });
        },
      );
    },
  );
```

## Async process

```ts
  const search = yield* asyncProcess(
    'search',
    {
      method: (term: string) => term,
      loader: ({ params }) => searchApi(params),
    },
    function* (context) {
      yield* craftPipe(
        context,
        function* () {
          yield* craftExpose('origin', 'search-box');
        },
        function* ({ insertions }) {
          yield* craftMethod(
            'prefixTerm',
            (term: string) => `${insertions.origin}:${term}`,
          );
        },
      );
    },
  );
```

## Nested insertions

The same form works inside a nested insertion such as `insertSelect`: each level
passes its own context.

```typescript
yield* state('board', initialBoard, function* (context) {
  yield* craftPipe(
    context,
    insertSelect('grid', function* (gridContext) {
      yield* craftPipe(
        gridContext,
        function* ({ update }) {
          yield* craftMethod('reset', () => update(() => []));
        },
        function* ({ state }) {
          yield* craftComputed('cellCount', function* () {
            return (yield* state()).length;
          });
        },
      );
    }),
    function* ({ state }) {
      yield* craftComputed('rowCount', function* () {
        return (yield* state()).grid.length;
      });
    },
  );
});
```

## Typed pipes

Each primitive also has a pipe named after it, which takes the members without
the context:

| Primitive           | Typed pipe               |
| ------------------- | ------------------------ |
| `state`             | `insertStatePipe`        |
| `query`             | `insertQueryPipe`        |
| `mutation`          | `insertMutationPipe`     |
| `queryParams`       | `insertQueryParamsPipe`  |
| `asyncProcess`      | `insertAsyncProcessPipe` |
| `craftStateMachine` | `insertStateMachinePipe` |

They delegate to `craftPipe`, so members run and merge the same way. Their types
are resolved before the primitive's, though: on a `query` with an `identifier`,
`insertQueryPipe` can reject code that is correct. Prefer `craftPipe`.

On a name conflict between members, the rightmost wins at runtime, and the type
is the union of the members' values.
