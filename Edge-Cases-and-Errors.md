# Edge cases and errors

Most things that go wrong answer `false`. Only a wrong argument type and a cancelled check reach your code as an error.

## What answers false

- A network error or refused connection.
- A timeout (the `timeout` option, or the callback form's third argument, default 20 seconds). The timer covers the whole wait for the response headers, redirects included.
- A redirect loop: `fetch` stops after 20 redirects.
- A response that is not 2xx, even with an image type: a 404 page served as `image/png` is `false`.
- A response without a `Content-Type`, or with one that does not start with `image/`, even when the bytes are an image.
- A URL the URL parser refuses, a scheme other than `http:` and `https:`, and a URL with a user name or password, when the path has no image extension.

[How the answer is decided](How-The-Answer-Is-Decided) shows each of these against a test server.

## Timeouts

The `timeout` option resolves `false` when time runs out:

```js
await isAnImageUrl('https://example.com/slow?ms=1500', {timeout: 300});
//=> false
await isAnImageUrl('https://example.com/slow?ms=300', {timeout: 2000});
//=> true
```

The server behind `/slow` waits the given milliseconds before answering with an image. The run printed:

```
false (slow server, timeout 300); true (slow server, timeout 2000)
```

In the callback form, a timeout that is not a positive number means the default, as in 1.x. In the Promise form it is a `TypeError` ([API reference](API-Reference#errors)).

## Cancelling with a signal

An aborted `signal` is the one case where the Promise rejects for something other than a bad argument. It rejects with the signal's reason:

```js
const controller = new AbortController();
const check = isAnImageUrl('https://example.com/never', {signal: controller.signal});
controller.abort(new Error('user left the page'));
await check; // rejects with that Error
```

Against a server that never answers, with each kind of signal:

```
already aborted: rejects AbortError: This operation was aborted
already aborted, file name: rejects AbortError: This operation was aborted
aborted with a reason: rejects Error: user left the page
AbortSignal.timeout(200): rejects TimeoutError: The operation was aborted due to timeout
timeout: 200 instead: resolves false
```

Two things to notice:

- An already-aborted signal rejects even for a file name that needs no request.
- `AbortSignal.timeout()` makes the Promise reject with a `TimeoutError`, while the `timeout` option resolves `false`. Use the option when a slow server should count as "not an image", and a signal when you want to know it was cut off, or to share one deadline across many checks ([Recipes](Recipes#one-deadline-for-a-batch)).

The callback form has no signal.

## Errors you can get

Every error is a `TypeError` naming the argument and its type; the full list is under [Errors](API-Reference#errors) in the API reference. The two most likely:

- `isAnImageUrl(123)`, or anything else that is truthy and not a string: `` Expected `url` to be a string, got number ``.
- `urls.map(isAnImageUrl)`: the index arrives as the second argument, so it throws `` Expected `callback` to be a function (or an options object), got number ``.

In the callback form, an error your callback throws is not caught: it runs in its own microtask, so it surfaces as an uncaught exception, as in 1.0.4 (source comment in `src/is-an-image-url.ts`).

## Odd inputs

- A file name with a query string, `cat.png?size=large`, is `false`: it is not a URL, so the whole string is the file name and its extension is not `.png`. (From the golden recording of 1.0.4, which 2.0.0 matches.)
- An emoji file name with an image extension, `😀.png`, is `true` (same source).
- `example.com/cat.png`, with no `//`, is a file name to the URL pattern and answers from its extension.
- A `String` object such as `new String('cat.png')` is not a string: it gets the `url` `TypeError`. 1.0.4 threw a `TypeError` too, with Node's own message: `The "path" argument must be of type string. Received an instance of String` (golden recording).
