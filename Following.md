The simplest way for a client to interact with hypertext is by following some sort of link. We can accomplish this with the [`follow`](https://siren-js.github.io/client/functions/follow.html) function, which is a thin wrapper around the [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/fetch) function. It accepts a target and a set of options. Because the response to following the target may not contain Siren content, `follow` returns a [`Response`](https://developer.mozilla.org/en-US/docs/Web/API/Response) object.

The target is polymorphic. It can be a string representing a URL:

```ts
import { follow } from '@siren-js/client';

const entryPoint = 'http://api.example.io';
let response = await follow(entryPoint);
```

It can be a [`URL`](https://developer.mozilla.org/en-US/docs/Web/API/URL) object:

```ts
response = await follow(new URL(entryPoint));
```

And probably the most useful is when the target is a [`Link`](https://siren-js.github.io/client/classes/Link.html) or [`EmbeddedLink`](https://siren-js.github.io/client/classes/EmbeddedLink.html) object:

```ts
response = await follow(customerLink); // customerLink is from the Modeling page 👉
```

If you can safely assume the server only responds with Siren content, you can easily combine `follow` with  [`parse`](https://siren-js.github.io/client/functions/parse.html) (see [Parsing](https://github.com/siren-js/client/wiki/Parsing)).

```ts
const customerEntity = await follow(customerLink).then(parse);
```

## Providing a Base URL

You can provide a `baseUrl` in case the target URI is relative.

```ts
response = await follow('/orders', {
  baseUrl: 'http://api.example.io'
});
```

## HTTP Configuration

Use the `requestInit` option to specify the [options](https://developer.mozilla.org/en-US/docs/Web/API/fetch#options) for the call to `fetch`.

```ts
response = await follow('http://api.example.io', {
  requestInit: {
    headers: {
      'Api-Key': 'abcdefghijklmnopqrstuvwxyz'
    }
  }
});
```