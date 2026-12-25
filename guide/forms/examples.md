---
url: https://craft-ts.github.io/craft/guide/forms/examples.md
---
# Complete form examples

Two forms end to end, assembling the pieces from the other pages: a flat creation
form with validation and submission, then a nested one.

**Read this after** [the overview](/guide/forms/) — these examples don't
introduce anything new, they show the parts fitting together.

## Creation form with validation

```ts
import {
  cEmail,
  cMin,
  cPattern,
  CraftHttpClient,
  craftGen,
  craftUse,
  cRequired,
  formAttributes,
  insertForm,
  insertFormSubmit,
  mutation,
  selectFormTree,
  state,
  type ValidatedFormValue,
} from '@craft-ts/core';

type User = {
  name: string;
  email: string;
  age: number;
};

const createUserForm = craftGen(function* () {
  const createUser = yield* mutation('createUser', {
    method: (data: NonNullable<ValidatedFormValue<User>>) => data,
    loader: function* ({ params: user }) {
      return yield* CraftHttpClient.post(({ response }) => ({
        url: '/api/users',
        payload: user,
        success: response<User>(),
        exceptions: [],
      }));
    },
  });

  return yield* state(
    'userForm',
    { name: '', email: '', age: 0 } satisfies User,
    insertForm(function* (form) {
      yield* selectFormTree(form, 'name', function* (name) {
        yield* formAttributes(name, { validators: [cRequired()] });
      });
      yield* selectFormTree(form, 'email', function* (email) {
        yield* formAttributes(email, {
          validators: [cRequired(), cEmail()],
        });
      });
      yield* selectFormTree(form, 'age', function* (age) {
        yield* formAttributes(age, { validators: [cMin({ min: 18 })] });
      });
    }, insertFormSubmit(createUser)),
  );
});
```

## Complex Nested Form

`selectFormTree` calls nest as deep as the state does. For an array, give the
entries an `identifier`: each item is then typed, and its field stays attached
to the same entry when the array is reordered. See
[editable keyed rows](/guide/forms/nested#editable-keyed-rows).

```ts
type Address = {
  id: string;
  street: string;
  city: string;
  zipCode: string;
};

const addressBookForm = craftGen(function* () {
  return yield* state(
    'addressBook',
    {
      name: '',
      addresses: [
        { id: 'home', street: '', city: '', zipCode: '' },
      ] as Address[],
    },
    insertForm(function* (form) {
      yield* selectFormTree(form, 'name', function* (name) {
        yield* formAttributes(name, { validators: [cRequired()] });
      });
      yield* selectFormTree(form, 'addresses', function* (addresses) {
        // applied to each address, typed by its identifier
        yield* selectFormTree(
          addresses,
          'address',
          { identifier: ({ item }) => item.id },
          function* (address) {
            yield* selectFormTree(address, 'street', function* (street) {
              yield* formAttributes(street, { validators: [cRequired()] });
            });
            yield* selectFormTree(address, 'city', function* (city) {
              yield* formAttributes(city, { validators: [cRequired()] });
            });
            yield* selectFormTree(address, 'zipCode', function* (zipCode) {
              yield* formAttributes(zipCode, {
                validators: [cRequired(), cPattern({ pattern: /^\d{5}$/ })],
              });
            });
          },
        );
      });
    }),
  );
});
```

## See Also

- [Forms overview](/guide/forms/)
- [Validators](/guide/forms/validation)
- [Nested forms](/guide/forms/nested)
