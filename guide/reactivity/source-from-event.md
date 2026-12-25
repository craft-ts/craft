---
url: https://craft-ts.github.io/craft/guide/reactivity/source-from-event.md
---
# sourceFromEvent

Turns a DOM event into a signal source: a value you can read, holding the latest
event, that can drive a query, a mutation or an asynchronous process.

**Use it when** the latest event is itself the value you need, or should run a
`method` — to react to each event with `on$`, see
[`fromEventToSource$`](/guide/reactivity/from-event-to-source).

## Import

```typescript
import { sourceFromEvent } from '@craft-ts/core';
```

## Basic usage

```typescript
import { sourceFromEvent } from '@craft-ts/core';

const lastClick = sourceFromEvent<MouseEvent>(window, 'click');

lastClick(); // MouseEvent | undefined
```

Read the source by calling it. The listener is removed when the context that
created the source is destroyed, so create it inside a craft component or
service.

## Signature

```typescript
function sourceFromEvent<T>(
  target: EventTarget,
  eventName: string,
): SourceFromEvent<T>;

function sourceFromEvent<T, ComputedValue>(
  target: EventTarget,
  eventName: string,
  options: {
    event?: boolean | AddEventListenerOptions;
    computedValue: (event: T) => ComputedValue;
    source?: { equal?: (a: T | undefined, b: T | undefined) => boolean };
  },
): SourceFromEvent<ComputedValue>;

type SourceFromEvent<T> = SignalSource<T> & { dispose: () => void };
```

- **`event`** — options given to `addEventListener` (`capture`, `passive`, …).
- **`computedValue`** — maps the event to the value the source holds. Pass it
  whenever you pass options.
- **`source.equal`** — equality function for the held value.

## Driving a method

Wrap the source with `computedSource` and give it as the `method` of a query, a
mutation or an asynchronous process. It runs each time the source emits.

```ts
import {
  asyncStateNode,
  craftComponent,
  div,
  noFeedback,
  p,
} from '@craft-ts/component';
import { asyncProcess, computedSource, sourceFromEvent } from '@craft-ts/core';

export const LastKey = craftComponent('LastKey', function* () {
  // Holds the latest value: `undefined` until the first key press.
  const key = sourceFromEvent(document, 'keydown', {
    computedValue: (event: KeyboardEvent) => event.key,
  });

  // Runs each time the source emits.
  const report = yield* asyncProcess('report', {
    method: computedSource(key, (pressed) => pressed.toUpperCase()),
    loader: function* ({ params }) {
      return { label: `Last key: ${params}` };
    },
  });

  return div([
    asyncStateNode(report, {
      idle: () => p('Press a key'), // nothing has been emitted yet
      busy: noFeedback('The loader answers at once.'),
    }),
    p(function* () {
      return (yield* report.settledValue())?.label ?? '';
    }),
  ]);
});
```

## Removing the listener early

```typescript
const scroll = sourceFromEvent(window, 'scroll', {
  event: { passive: true },
  computedValue: () => window.scrollY,
});

scroll.dispose();
```

## See Also

- [`fromEventToSource$`](/guide/reactivity/from-event-to-source) — a subscribable
  source for `on$`
- [`source$`](/guide/reactivity/source) — create your own events
