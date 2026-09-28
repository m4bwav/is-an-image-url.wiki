is-an-image-url answers one question: does this URL point to an image? A file name, or a URL whose path ends in an image file extension, is answered from the extension without a request. Any other `http:` or `https:` URL is requested once, and the answer is `true` when the response has a 2xx status and a `Content-Type` that starts with `image/`. The body is not downloaded.

It has no dependencies, ships ES module and CommonJS builds with TypeScript types, needs Node 20 or later, runs in Bun and Deno, and comes with a command line tool.

```sh
npm install is-an-image-url
```

```js
import isAnImageUrl from 'is-an-image-url';

console.log(await isAnImageUrl('https://example.com/cat'));
console.log(await isAnImageUrl('https://example.com/about'));
console.log(await isAnImageUrl('photo.png'));
```

prints

```
true
false
true
```

`/cat` is served as `image/png` and `/about` as `text/html`; `photo.png` is answered from its extension. The examples on this wiki ran against 2.0.0 installed from npm, and every URL they request went to a local test server, shown as `https://example.com`.

From a terminal:

```console
$ is-an-image-url https://example.com/cat
true
```

## Pages

- [Getting started](Getting-Started): install with npm, pnpm, yarn or Bun, run under Deno, import or require it, TypeScript, and the first call.
- [API reference](API-Reference): the Promise form, the callback form, the options, the exports and every error.
- [How the answer is decided](How-The-Answer-Is-Decided): the rules in order, the extension list and its surprises, the request it sends.
- [Commands](Commands): the `is-an-image-url` command, its options, output and exit codes.
- [Edge cases and errors](Edge-Cases-and-Errors): timeouts, cancelling, network failures, odd URLs, and what throws.
- [Recipes](Recipes): checking a list, a few at a time, one deadline for a batch, shell loops, proxies, servers.
- [Versions and upgrading](Versions-and-Upgrading): every release, and moving from 1.x to 2.0.0, checked against a recording of 1.0.4.
- [FAQ](FAQ): why an answer is `false`, `.avif`, browsers, Deno permissions, `promisify`, untrusted URLs.
- [Development](Development): building, the test suites, continuous integration and releasing.

## Elsewhere

- The [README](https://github.com/m4bwav/is-an-image-url#readme), which npm shows too.
- The [CHANGELOG](https://github.com/m4bwav/is-an-image-url/blob/master/CHANGELOG.md), which lists every change from 1.0.4 to 2.0.0.
- The package page: https://www.npmjs.com/package/is-an-image-url
- Questions and bugs go to the [issues](https://github.com/m4bwav/is-an-image-url/issues).

The current version is 2.0.0 (2026-09-26). The package is MIT licensed.
