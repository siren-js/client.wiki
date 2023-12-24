A requirement for any API client is parsing content from a server response. For a Siren client, we can use the [`parse`](https://siren-js.github.io/client/functions/parse.html) function to transform content to an instance of an `Entity`.

We can use it to parse JSON text:

```ts
import { Entity, parse } from '@siren-js/client';

const siren = JSON.stringify(orderEntity); // orderEntity is from the Modeling page 👉
const sameAsOrderEntity = await parse(siren);

// specify the type of entity's `properties` using `parse`'s type parameter
const orderWithTypedProperties = await parse<OrderProperties>(siren);
```

We can also parse a plain object:

```ts
const obj = JSON.parse(siren);
const theSameOrderEntity = await parse(obj);
```

We can even parse a [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response) object with Siren content:

```ts
const response = await fetch('http://api.x.io/orders/42');
const alsoTheOrderEntity = await parse(response);
```

As a Siren API client, you’ll primarily be using this approach to parsing after [following](https://github.com/siren-js/client/wiki/Following) a link or [submitting](https://github.com/siren-js/client/wiki/Submitting) an action.