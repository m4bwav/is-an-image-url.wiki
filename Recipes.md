# Recipes

Working patterns, each run against 2.0.0 with a local test server shown as `https://example.com`. On that server `/cat` is an image, `/about` a page, `/gone` a 404 served as `image/png`, `/never` never answers and `/slow?ms=N` answers with an image after N milliseconds.

## Check a list of URLs

```js
const urls = ['https://example.com/cat', 'https://example.com/about', 'photo.png', 'https://example.com/gone'];
const answers = await Promise.all(urls.map(url => isAnImageUrl(url)));
console.log(answers);
```

prints

```
[ true, false, true, false ]
```

Keep the arrow function. `urls.map(isAnImageUrl)` passes each index as the second argument, and the function throws at once. The run gave:

```
throws TypeError: Expected `callback` to be a function (or an options object), got number
```

To keep only the images:

```js
const images = urls.filter((url, index) => answers[index]);
console.log(images.length, 'of', urls.length);
```

prints

```
2 of 4
```

## A few at a time

`Promise.all` starts every request at once. For a long list, check a few at a time:

```js
const urls = Array.from({length: 10}, (_, index) => `https://example.com/slow?ms=100&n=${index}`);
const limit = 3;
const answers = [];
for (let start = 0; start < urls.length; start += limit) {
  const batch = urls.slice(start, start + limit);
  answers.push(...await Promise.all(batch.map(url => isAnImageUrl(url, {timeout: 5000}))));
}

console.log(answers.filter(Boolean).length, 'images');
```

prints

```
10 images
```

## One deadline for a batch

One `AbortSignal` can cut off a whole batch. The checks still running when it fires reject with a `TimeoutError`, so use `Promise.allSettled`:

```js
const deadline = AbortSignal.timeout(500);
const urls = ['https://example.com/cat', 'https://example.com/never', 'https://example.com/slow?ms=2000'];
const results = await Promise.allSettled(urls.map(url => isAnImageUrl(url, {signal: deadline})));
console.log(results.map(result => result.status === 'fulfilled' ? result.value : result.reason.name));
```

prints

```
[ true, 'TimeoutError', 'TimeoutError' ]
```

With the `timeout` option instead, each slow check would resolve `false` on its own clock ([Edge cases and errors](Edge-Cases-and-Errors#cancelling-with-a-signal)).

## From the callback to a Promise

Leave the callback out and the same function returns a Promise; no wrapper is needed:

```js
// Before
isAnImageUrl(url, isImage => {
  console.log(isImage);
});

// After
console.log(await isAnImageUrl(url));
```

Both printed `true` for `https://example.com/cat`.

Do not wrap it in `util.promisify`. `promisify` expects a Node-style callback whose first argument is an error, and this callback's only argument is the answer, so an image rejects and a non-image resolves `undefined`. The run gave:

```
image: rejects boolean: true
page: resolves undefined
```

## A shell loop over a file of URLs

The command prints `true` or `false` and always exits 0, so test the printed word:

```sh
while read -r url; do
  printf '%s %s\n' "$(is-an-image-url "$url")" "$url"
done < urls.txt
```

With four lines in `urls.txt`, in Git Bash with the package installed in the project, it printed:

```
true https://example.com/cat
false https://example.com/about
true https://example.com/missing.png
false notes.txt
```

Each line starts a new Node process.

## Through a proxy

The package uses the runtime's `fetch`, which in Node does not read `HTTP_PROXY` or `HTTPS_PROXY` unless told to. On Node 24.18.0, turn it on with `NODE_USE_ENV_PROXY=1` or `node --use-env-proxy` (Node 20.20.2 has neither, see below):

```sh
NODE_USE_ENV_PROXY=1 HTTP_PROXY=http://proxy.internal:3128 node check.mjs
```

where `check.mjs` is:

```js
import isAnImageUrl from 'is-an-image-url';

console.log(await isAnImageUrl('http://images.invalid/cat'));
```

Against a local stand-in proxy, it printed `true` with either switch, and `false` with neither (the host name `images.invalid` cannot resolve, so the direct request fails). Node 24.18 tunnels even plain `http:` URLs through the proxy with `CONNECT`. The stand-in proxy received:

```
CONNECT images.invalid:80
```

So the proxy must allow `CONNECT` to port 80 as well as 443. The CHANGELOG says the switches exist only on the Node lines that have them. Node 20.20.2 has neither. With `NODE_USE_ENV_PROXY=1` the example printed `false` and the proxy received nothing, and `node --use-env-proxy` stopped with `bad option: --use-env-proxy` (exit code 9).

## On a server: untrusted URLs

Do not pass URLs from users to it on a server unless the network stops requests to internal addresses. It requests whatever URL it is given, `localhost` and private addresses included (the examples on this wiki all went to `127.0.0.1`), and it follows redirects to any host, so checking the URL you pass in is not enough. The README's "What it is not" section says the same; an egress proxy or firewall is the fix it names.
