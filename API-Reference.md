# API reference

The package exports one function, `isAnImageUrl`, in two forms: without a callback it returns a Promise, and with one it calls back, as 1.x did. The repository's golden tests check that both forms give the same answer for every recorded case. The rules behind the answer are on [How the answer is decided](How-The-Answer-Is-Decided).

## isAnImageUrl(url, options?)

```ts
function isAnImageUrl(url: string | null | undefined, options?: IsAnImageUrlOptions): Promise<boolean>;
```

Returns a Promise of `true` or `false` (since 2.0.0).

| Option | Type | Default | Meaning |
|---|---|---|---|
| `timeout` | number | `20000` | Milliseconds to wait for the response headers, redirects included. Must be a positive number. |
| `signal` | `AbortSignal` | none | Cancels the check. The Promise then rejects with the signal's reason. |

`options` may be left out, or be `null` or `undefined`.

The Promise resolves `false`, and never rejects, for a network error, a refused connection, a redirect loop or a timeout. It rejects only in two cases:

- an argument has the wrong type: a `TypeError` (the messages are under [Errors](#errors));
- the `signal` is aborted, before or during the check: the rejection is the signal's reason (`AbortError: This operation was aborted` for `controller.abort()` with no reason).

## isAnImageUrl(url, callback, timeout?)

```ts
function isAnImageUrl(url: string | null | undefined, callback: (isAnImage: boolean) => void, timeout?: number): void;
```

The 1.x form. It returns `undefined` and calls `callback` exactly once with `true` or `false`. The callback always runs after the call has returned, even when no request is needed:

```js
isAnImageUrl('photo.png', isImage => {
  console.log('callback:', isImage);
});
console.log('returned');
```

prints

```
returned
callback: true
```

(1.0.4 called back before returning when it needed no request; see [Versions and upgrading](Versions-and-Upgrading).)

`timeout` is in milliseconds. As in 1.x, anything but a positive number means the default of 20 seconds: `0`, `-1`, `Infinity` and the string `'300'` all waited past 1.5 seconds for a server that never answers, while `300` answered `false` within that time. Timeouts longer than 2,147,483,647 ms are cut to that value (the CHANGELOG says so; not run for this wiki).

The callback form never rejects or throws for a network problem. It throws synchronously for a `url` of the wrong type, and for a `callback` that is neither a function nor an options object.

## Types

```ts
type IsAnImageUrlCallback = (isAnImage: boolean) => void;

type IsAnImageUrlOptions = {
  timeout?: number;
  signal?: AbortSignal;
};
```

The ES module build exports both types. A third overload accepts either a callback or options, for wrappers that pass one through; it returns `void | Promise<boolean>`. [Getting started](Getting-Started#typescript) has a compiled example and the `AbortSignal` requirement.

## Exports

| Import | What you get |
|---|---|
| `import isAnImageUrl from 'is-an-image-url'` | the function |
| `import {isAnImageUrl} from 'is-an-image-url'` | the same function |
| `require('is-an-image-url')` | the function, with `.default` and `.isAnImageUrl` pointing to itself |

The ES module and CommonJS builds are two copies: the function you import is not the one you require. That only matters if you compare them.

## Falsy URLs

`''`, `null`, `undefined`, `0`, `NaN` and `false` all answer `false` without a request:

```
'': false
null: false
undefined: false
0: false
NaN: false
false: false
```

## Errors

Every error is a `TypeError` whose message names the argument and its type, never its value. In the Promise form, a bad `url` or option rejects; a bad second argument throws before any Promise exists. In the callback form everything throws synchronously. What each call gives:

```
isAnImageUrl(123): rejects TypeError: Expected `url` to be a string, got number
isAnImageUrl(123, callback): throws TypeError: Expected `url` to be a string, got number
isAnImageUrl(['cat.png']): rejects TypeError: Expected `url` to be a string, got array
isAnImageUrl('cat.png', 'yes'): throws TypeError: Expected `callback` to be a function (or an options object), got string
isAnImageUrl('cat.png', {timeout: 0}): rejects TypeError: Expected `options.timeout` to be a positive number of milliseconds, got number
isAnImageUrl('cat.png', {timeout: '5000'}): rejects TypeError: Expected `options.timeout` to be a positive number of milliseconds, got string
isAnImageUrl('cat.png', {signal: {}}): rejects TypeError: Expected `options.signal` to be an AbortSignal, got object
isAnImageUrl('cat.png', []): rejects TypeError: Expected `options` to be an object, got array
```

Note the difference from the callback form: the Promise form's `timeout` must be a positive number, while the callback form's `timeout` falls back to the default.

`urls.map(isAnImageUrl)` passes each index as the second argument, so it throws ``Expected `callback` to be a function (or an options object), got number``. Use `urls.map(url => isAnImageUrl(url))` ([Recipes](Recipes#check-a-list-of-urls)).
