The simplest way for a client to interact with hypertext is by following some sort of link. We can accomplish this with the [`follow`](https://siren-js.github.io/client/functions/follow.html) function, which is a thin wrapper around the standard [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/fetch) function. The first argument is our target and it can take several forms.

The target can be a URL string.

```ts
import { follow } from '@siren-js/client';

const entryPoint = 'http://api.example.io';
let response = await follow(entryPoint);
```

It can also be a `URL` object.

```ts
const url = new URL(entryPoint);
response = await follow(url);
```

And probably the most useful is when the target is a `Link` or `EmbeddedLink` object.

```ts
response = await follow(customerLink); // customerLink is from the Modeling page 👉
```

We can easily combine this with the [`parse`](https://siren-js.github.io/client/functions/parse.html) function (see [Parsing](https://github.com/siren-js/client/wiki/Parsing)).

```ts
const customerEntity = await follow(customerLink).then(parse);
```

## Options

The `follow` function also supports a couple options in the second argument.

We can provide a `baseUrl` in case the target URI is relative.

```ts
response = await follow('/orders', {
  baseUrl: 'http://api.example.io'
});
```

The `requestInit` option includes [options](https://developer.mozilla.org/en-US/docs/Web/API/fetch#options) for the call to `fetch`.

```ts
response = await follow('http://api.example.io', {
  requestInit: {
    headers: {
      'Api-Key': 'abcdefghijklmnopqrstuvwxyz'
    }
  }
});
```