# Getting started

## Install

```sh
npm install is-an-image-url
```

The package needs Node 20 or later (its `engines` field says `>=20`), and its continuous integration tests Node 20, 22, 24 and 26. It has no dependencies. The examples on this wiki ran on Node 24.18.0. A second run on Node 20.20.2 printed the same, apart from the [proxy switches](Recipes#through-a-proxy) and the [replay of the 1.0.4 recording](Versions-and-Upgrading#checked-against-a-recording-of-104).

Every package manager below installed 2.0.0 into an empty project, and the [Home](Home) example then printed the same three lines (`true`, `false`, `true`):

| Package manager | Install | Run the example |
|---|---|---|
| npm 11.16 | `npm install is-an-image-url` | `node home.mjs` |
| pnpm 12.6.0 | `pnpm add is-an-image-url` | `node home.mjs` |
| Yarn 1.22.22 | `yarn add is-an-image-url` | `node home.mjs` |
| Yarn 4.18.1 | `yarn add is-an-image-url` | `yarn node home.mjs` |
| Bun 1.4.2 | `bun add is-an-image-url` | `bun home.mjs` |

Yarn 4 installs with Plug'n'Play, which has no `node_modules` folder, so the script runs through `yarn node`. pnpm and both Yarns ran through corepack.

## Import it

In an ES module, the function is the default export and also a named export:

```js
import isAnImageUrl from 'is-an-image-url';
// or
import {isAnImageUrl} from 'is-an-image-url';
```

In CommonJS, `require()` returns the function itself, as 1.x did. It also has `.default` and `.isAnImageUrl` properties that point back to it, for code that expects either shape.

```js
const isAnImageUrl = require('is-an-image-url');

isAnImageUrl('https://example.com/cat', isAnImageResult => {
  if (isAnImageResult) {
    console.log('yes, the url was an image');
  } else {
    console.log('no, the url was not an image');
  }
});
```

prints

```
yes, the url was an image
```

Both forms work from both module systems: without a callback the function returns a Promise, with one it calls back once. The [API reference](API-Reference) has both.

Only the package name can be imported. The `exports` map lists `.` and `./package.json`, so a deep import such as `is-an-image-url/index.js`, which reached 1.x's file, now fails with `ERR_PACKAGE_PATH_NOT_EXPORTED`.

## Deno

No install step: import it with the `npm:` prefix and allow network access.

```js
import isAnImageUrl from 'npm:is-an-image-url@2.0.0';
```

```sh
deno run --allow-net home.mjs
```

With Deno 2.9.6, the [Home](Home) example printed `true`, `false`, `true`. Without `--allow-net`, and with no terminal to ask for permission, it printed `false`, `false`, `true`, with no error: a URL that needs a request answers `false` because the request is refused, while `photo.png` needs no request. See the [FAQ](FAQ#deno-answers-false-for-every-url).

## Bun

```sh
bun add is-an-image-url
bun home.mjs
```

Bun 1.4.2 ran both the ES module example and the CommonJS callback example above, with the same output as Node.

## TypeScript

The types ship with the package, for both builds. The ES module build also exports the options and callback types:

```ts
import isAnImageUrl, {type IsAnImageUrlOptions} from 'is-an-image-url';

const options: IsAnImageUrlOptions = {timeout: 5000};
const answer: boolean = await isAnImageUrl('https://example.com/cat', options);

isAnImageUrl('https://example.com/cat', isImage => {
  const checked: boolean = isImage;
  console.log(checked, answer);
});
```

That compiles without errors under `tsc --strict --module nodenext` (TypeScript 6.0.3). A wrong option type is caught:

```ts
await isAnImageUrl('https://example.com/cat', {timeout: '5s'});
```

```
types/bad.mts(3,48): error TS2769: No overload matches this call.
```

(The full message goes on to list each of the three overloads; for the Promise form it says `Type 'string' is not assignable to type 'number'`.)

The declarations use the global `AbortSignal` type. A project with neither `@types/node` nor the `dom` library gets `error TS2304: Cannot find name 'AbortSignal'.` from the package's `index.d.mts`; adding either one fixes it.

From a CommonJS TypeScript file, `import isAnImageUrl = require('is-an-image-url')` compiles, and the types include the `.default` property.

## The command line

The package installs a command, `is-an-image-url`. In a project that depends on it:

```console
$ npx is-an-image-url cat.png
true
```

The README also suggests `npm install --global is-an-image-url`; a global install was not tested for this wiki. [Commands](Commands) has every option.

Next: [How the answer is decided](How-The-Answer-Is-Decided), or the [API reference](API-Reference).
