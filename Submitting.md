The [`submit`](https://siren-js.github.io/client/functions/submit.html) function allows clients to execute an [`Action`](https://siren-js.github.io/client/classes/Action.html) found within an entity received from the server. Because the response to submitting an action may not have Siren content, the result is a [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response) object.

```ts
import { submit } from '@siren-js/client';

// fields and action objects are from the Modeling page 👉
productCodeField.value = 'ABC123';
quantityField.value = 10;

let response = await submit(addItemAction);
```

If you can safely assume the server only responds with Siren content, you can easily combine `submit` with [`parse`](https://siren-js.github.io/client/functions/parse.html) (see [Parsing](https://github.com/siren-js/client/wiki/Parsing)).

```ts
const entity = await submit(addItemAction).then(parse);
```

Instead of manually populating fields as shown above, you can use the [`ActionFiller`](https://siren-js.github.io/client/classes/ActionFiller.html) [visitor](https://github.com/siren-js/client/wiki/Traversing).

```tsx
const addItemData = new ActionFiller({
  productCode: 'ABC123',
  quality: 10
});

await addItemAction.accept(addItemData);
// field's are now populated

response = await submit(addItemAction);
```

## Providing a Base URL

You can provide a `baseUrl` in case the action's `href` is relative.

```ts
response = await submit(addItemAction, {
  baseUrl: 'http://api.example.io'
});
```

## Configuring Fetch

Use the `requestInit` option to specify the [options](https://developer.mozilla.org/en-US/docs/Web/API/fetch#options) for the call to `fetch`.

```ts
response = await submit(addItemAction, {
  requestInit: {
    headers: {
      'Api-Key': 'abcdefghijklmnopqrstuvwxyz'
    }
  }
});
```

## Validating Fields

When `submit` is called, each of the action's `fields` are validated. By default, all fields pass validation, effectively making validation an opt-in feature. For stricter validation, you can provide a [`Validator`](https://siren-js.github.io/client/types/Validator.html) using the `validator` option.

A `Validator` is a function that accepts an array of `Field` objects and returns a [`ValidationResult`](https://siren-js.github.io/client/classes/ValidationResult.html). When validation passes, return an instance of a [`PositiveValidationResult`](https://siren-js.github.io/client/classes/PositiveValidationResult.html). When validation fails, return an instance of a [`NegativeValidationResult`](https://siren-js.github.io/client/classes/NegativeValidationResult.html).

```ts
import { NegativeValidationResult, PositiveValidationResult, Validator } from '@siren-js/client';

function isValid(field: Field): boolean {
  if (field.name === 'quantity' && field.value < 1) return false;
  if (!field.productCode) return false;
  return true;
}

const validator: Validator = (fields) => {
  const valid = fields.every(isValid);
  if (valid) return new PositiveValidationResult();
  else return new NegativeValidationResult();
};

await submit(addItemAction, { validator });
```

A `NegativeValidationResult` signals the `submit` function throw a [`ValidationError`](https://siren-js.github.io/client/classes/ValidationError.html), which wraps the `NegativeValidationResult`.

```ts
try {
  await submit(addItemAction, { validator });
} catch (error) {
  if (error instanceof ValidationError) {
    console.log(error.result);
  }
}
```

You'll likely need more info than the `NegativeValidationResult` implementation gives you. Simply extend `NegativeValidationResult` with the additional fields you need. As long as you return a subclass of `NegativeValidationResult`, `submit` will interpret the result as failed validation.

```ts
class GoofedValidation extends NegativeValidationResult {
  constructor(readonly invalidFields: Field[]) {
    super();
  }
}

const informativeValidator: Validator = (fields) => {
  const invalidFields = fields.filter((field) => !isValid(field));
  if (invalidFields.length > 0) return new GoofedValidation(invalidFields);
  else return new PositiveValidationResult();
};

try {
  await submit(addItemAction, { validator: informativeValidator });
} catch (error) {
  if (error instanceof ValidationError && error.result instanceof GoofedValidation) {
    console.log('Fields failing validation:');
    error.result.invalidFields.forEach((field) => console.log(field.name));
  }
}
```

## Serializing Fields

After the action's `fields` are [validated](#validating-fields), they are serialized. By default, fields are serialized using the [`defaultSerializer`](https://siren-js.github.io/client/functions/defaultSerializer.html). To customize field serialization, provide a [`Serializer`](https://siren-js.github.io/client/types/Serializer.html) using the `serializer` option.

```ts
// TODO
```