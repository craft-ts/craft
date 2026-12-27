---
url: https://craft-ts.github.io/craft/guide/components/generic-components.md
---
# Generic components

`craftGenericComponent` declares a component whose template has type parameters.
They are inferred again at each call.

**Use it for** components that work on rows they do not know: tables, lists,
pickers. For every other component, use
[`craftComponent`](/guide/components/), which refuses a generic template: its
type parameters would be fixed to their constraint.

## The shape

```typescript
craftGenericComponent(name, template, callProps, { providers });
```

| Argument    | What it is                                                  |
| ----------- | ----------------------------------------------------------- |
| `name`      | the component's name                                        |
| `template`  | a generic function: it takes the inputs and returns nodes   |
| `callProps` | always `callProps`; it keeps the exact props of each call   |
| `providers` | optional: the providers of each instance, built from inputs |

```ts
import {
  button,
  callProps,
  craftGenericComponent,
  forNode,
  table,
  tbody,
  td,
  tr,
  type Input,
  type Output,
} from '@craft-ts/component';

export const Table = craftGenericComponent(
  'Table',
  <Row extends { readonly id: string; readonly name: string }>(inputs: {
    readonly rows: Input<readonly Row[]>;
    readonly picked: Output<(row: Row) => void>;
  }) =>
    table(
      tbody(
        forNode(inputs.rows, { track: (row) => row.id }, (row) =>
          tr(
            td(
              button(
                'pick',
                {
                  type: 'button',
                  *click() {
                    yield* emitOutput(inputs.picked, yield* row());
                  },
                },
                function* () {
                  return (yield* row()).name;
                },
              ),
            ),
          ),
        ),
      ),
    ),
  callProps,
);
```

The template is checked as it is for any component, and so is each call.

## Providers

A generic component is a plain function: it has no `.pipe(...)`. Declare its
providers in the fourth argument. They receive the inputs, as with
[`withProviders`](/guide/components/directives), and the list must be written
in place.

```ts
import {
  callProps,
  caption,
  craftGenericComponent,
  forNode,
  table,
  tbody,
  td,
  tr,
  type Input,
} from '@craft-ts/component';
import {
  craftComputed,
  craftService,
  type CraftServiceInput,
} from '@craft-ts/core';

const { TableTitle, provideTableTitle } = craftService(
  { name: 'TableTitle', providedIn: 'toProvide' },
  function* (inputs: { $provided: { subject: CraftServiceInput<string> } }) {
    yield* craftComputed('title', function* () {
      return `All ${yield* inputs.$provided.subject()}`;
    });
  },
);

export const TitledTable = craftGenericComponent(
  'TitledTable',
  <Row extends { readonly id: string }>(inputs: {
    readonly rows: Input<readonly Row[]>;
    readonly subject: Input<string>;
  }) =>
    table([
      caption(TableTitle.title),
      tbody(
        forNode(inputs.rows, { track: (row) => row.id }, (row) =>
          tr(
            td(function* () {
              return (yield* row()).id;
            }),
          ),
        ),
      ),
    ]),
  callProps,
  { providers: ({ subject }) => [provideTableTitle({ subject })] },
);
```

Other `.pipe(...)` operators are not available. When you need one, apply it to
the component that calls the generic one.

## Passing a state directly

A `state` or a computed passed as is (`rows`) is checked against the constraint
of the type parameter, but it does not fix that parameter. A callback that reads
the row then needs an annotation, as `picked` has below.

Two inputs passed this way are **not compared with each other**: a `rows` of
users and a `selected` product are both accepted. Read them through a function to
have them compared:

```typescript
Picker({
  rows: function* () {
    return yield* rows();
  },
  selected: function* () {
    return yield* selected();
  },
});
```

## Testing through a host

The testing helpers take a component whose types are already fixed. Declare a
host that calls the generic component with real types, then render the host.

```ts
interface User {
  readonly id: string;
  readonly name: string;
  readonly email: string;
}

const users: readonly User[] = [
  { id: 'u1', name: 'Ada', email: 'ada@example.com' },
];

const UsersTable = craftComponent('UsersTable', function* () {
  const rows = yield* state('rows', users);
  const email = yield* state('email', '', function* ({ set }) {
    yield* craftMethod('pick', (user: User) => set(user.email));
  });
  return [
    Table({
      rows,
      // Passed as is, `rows` does not fix `Row`: annotate the callback.
      picked: function* (user: User) {
        yield* email.pick(user);
      },
    }),
    p({ 'data-testid': 'email' }, email),
  ];
});
```

```ts
  const rendered = await renderCraftComponent(UsersTable);
  const cell = rendered.element.querySelector('button')!;
  expect(cell.textContent).toBe('Ada');

  cell.click();
  await rendered.flush();
  expect(
    rendered.element.querySelector('[data-testid="email"]')?.textContent,
  ).toBe('ada@example.com');
```
