---
url: https://craft-ts.github.io/craft/learn/10-testing.md
---
# 10. Test what you wrote

**Goal:** test `TaskList` without guessing what to mock: the dependency graph
tells you.

## The register

You pass a **register** covering the service and everything it depends on. The
compiler refuses the test until every node is accounted for. `TaskList` depends
on no other service, so its register has one entry:

`src/app/tasks/task-list.service.spec.ts`:

```ts
import { craftUse } from '@craft-ts/core';
import { setupCraftServiceTestingByRegister } from '@craft-ts/core/testing';
import { describe, expect, it, vi } from 'vitest';
import { provideTaskList, TaskList } from './task-list.service';

// The register names every dependency of the service under test.
const setup = () =>
  setupCraftServiceTestingByRegister(TaskList, {
    TaskList: provideTaskList(),
  });

describe('TaskList', () => {
  it('adds a task and reloads the list', async () => {
    const { sut } = await setup();
    await vi.waitFor(() =>
      expect(craftUse(sut.tasks.status())).toBe('resolved'),
    );

    craftUse(sut.addTask.mutate({ title: 'Write a test' }));

    await vi.waitFor(() =>
      expect(craftUse(sut.tasks.value())?.map((task) => task.title)).toContain(
        'Write a test',
      ),
    );
  });

  it('refuses a title that already exists', async () => {
    const { sut } = await setup();

    craftUse(sut.addTask.mutate({ title: 'Add a task' }));

    await vi.waitFor(() =>
      expect(craftUse(sut.addTask.exceptions()).loader?._tag).toBe(
        'DUPLICATE_TITLE',
      ),
    );
  });
});
```

```shell
npm test
```

The tests use the pretend server, so they wait for its answers with
`vi.waitFor`. The generated `home-page.spec.ts` runs too.

A service that depends on others needs an entry for each. For `TaskStats`, an
empty register does not compile, and the error names `TaskStats`, `TaskList` and
`TaskFiltersQueryParams`. Entries can be the real provider or a mock; see the
[service testing guide](/guide/testing/services).

## Check the architecture

The generated app also tests rules over the whole graph, such as the route checks
from step 9:

```shell
npm run architecture
```

It passes. These rules are ordinary Vitest assertions that you can extend:
[Architecture rules](/guide/testing/architecture).

## Check it

```shell
npm run typecheck
npm run lint
```

Both pass. `lint` prints three warnings that come from the generated app
(`services-page.ts` and `app.routes.ts`), not from your code.

## What you gained

A list with server data, optimistic updates, a filter in the URL, a validated
form, a typed route and tests, each dependency visible to the compiler.


[← 9. Wire up routing](/learn/09-routing)

[Where to go next →](/learn/next)

