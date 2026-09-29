# Versions and upgrading

## Releases

From the npm registry on 2026-09-28:

| Version | Published | Status |
|---|---|---|
| 2.0.0 | 2026-09-26 | `latest`. Node 20 or later, no dependencies, published from GitHub Actions with provenance. |
| 2.0.0-beta.3 | 2026-09-26 | Prerelease of 2.0.0. |
| 1.0.4 | 2019-11-28 | Deprecated. Its command line tool fails on every call. |
| 1.0.3 | 2017-08-18 | Deprecated. The last version whose command line tool worked. |
| 1.0.2 | 2017-07-20 | Deprecated. |
| 1.0.1 | 2017-06-25 | Deprecated. |
| 1.0.0 | 2017-06-21 | Deprecated. |

Every 1.x version carries the deprecation message "1.x depends on the deprecated request package and its CLI is broken; use 2.x". `latest` is the only dist-tag. In the week to 2026-09-27 the package was downloaded 583 times: 2.0.0 309, 2.0.0-beta.3 158, 1.0.4 80, and the older 1.0.x versions 36 between them.

The [CHANGELOG](https://github.com/m4bwav/is-an-image-url/blob/master/CHANGELOG.md) lists every change in 2.0.0. Before that it has one line for 1.0.4 and an empty heading for 1.0.3.

## Upgrading from 1.x

The callback form still works: `require('is-an-image-url')` returns the function, and `isAnImageUrl(url, callback)` calls back with the same answer 1.0.4 gave, in every case 1.0.4 got right. You can move to the Promise form when you like ([Recipes](Recipes#from-the-callback-to-a-promise)).

What to check when you upgrade:

- **Node 20 or later.** 2.0.0 uses the platform's `fetch`.
- **Import by the package name only.** Deep imports such as `is-an-image-url/index.js` no longer resolve.
- **The callback always runs after the call returns.** 1.0.4 called back before returning when no request was needed (a file name, an image extension, an empty url). Code that read a variable set by the callback right after the call must wait for the callback instead.
- **The answer is always `true` or `false`.** 1.0.4 could call back with `undefined` (no `Content-Type`) or `''` (an empty one).
- **Status codes count.** A 404 or 500 served with an image type was `true` in 1.0.4 and is `false` now.
- **`IMAGE/PNG` counts.** 1.0.4 compared the media type case-sensitively.
- **Wrong argument types throw a `TypeError` that names the argument**, before any request.
- **Without a callback you get a Promise.** 1.0.4 threw `Error: Callback must be set to receive the result of the image check.`
- **Proxies.** 1.0.4's `request` read `HTTP_PROXY` and `HTTPS_PROXY`; 2.0.0's `fetch` does not, unless Node is told to ([Recipes](Recipes#through-a-proxy)).
- **URLs with a user name or password answer `false` without a request.** 1.0.4 sent the credentials.

## Checked against a recording of 1.0.4

The repository keeps a golden recording, `test/golden/1.0.4.json`: 82 calls and 11 command line runs of the published 1.0.4 against a local test server. For each call it holds the answer, whether the callback ran before or after the call returned, and every request the server received. It was made on 2026-09-25 by `test/golden/capture-1.0.4.cjs`.

For this wiki the capture script ran again on 2026-09-28, against 1.0.4 installed from npm that day and against 2.0.0. For 2.0.0 two lines changed: the path of the command, now `dist/cli.mjs`, and the dependency list in its header, which 2.0.0 does not have. The results for 1.0.4:

```
82 calls: 82 with the same answer (return value, throw, callback arguments), 82 with the same timing (callback before or after the call returns), 82 with the same request lines, 82 identical in every recorded detail
11 CLI runs: 11 identical (exit code, stdout, the error line)
```

So 1.0.4 today still behaves exactly as recorded. The results for 2.0.0:

```
82 calls: 68 with the same answer (return value, throw, callback arguments), 45 with the same timing (callback before or after the call returns), 77 with the same request lines, 2 identical in every recorded detail
11 CLI runs: 0 identical (exit code, stdout, the error line)
```

Of the 37 calls with a different timing, 34 are those where 1.0.4 called back before returning; in the other 3, 1.0.4 threw where 2.0.0 calls back. The 14 different answers, each a line of the CHANGELOG:

| Recorded case | 1.0.4 | 2.0.0 |
|---|---|---|
| no callback | throws `Error` | returns a Promise |
| no callback, empty url | throws `Error` | returns a Promise |
| callback is `null` | throws `Error` | returns a Promise |
| callback is a string, URL to request | uncaught `TypeError` after the request | throws `TypeError` before any request |
| `IMAGE/PNG` | `false` | `true` |
| no `Content-Type` header | `undefined` | `false` |
| empty `Content-Type` header | `''` | `false` |
| 404 with `image/png` | `true` | `false` |
| 500 with `image/png` | `true` | `false` |
| 302 without a `Location` header, image type | `true` | `false` |
| `//example.com/cat` | throws `TypeError` | `false` |
| `//example.com/cat.png` | throws `TypeError` | `false` |
| port above 65535 | throws `TypeError` | `false` |
| image headers, then a body that stalls past a 300 ms timeout | `false` | `true` |

The last row is the body change: 2.0.0 answers from the headers and does not wait for the body. The 5 calls whose requests differ:

- no callback: 1.0.4 threw before any request; 2.0.0 returns a Promise and requests the URL.
- a string as the callback, with a URL to request: 1.0.4 requested it and then crashed; 2.0.0 throws first.
- a user name and password in the URL, and the same URL redirected to another host: 1.0.4 requested them; 2.0.0 makes no request.
- a redirect loop: 1.0.4 made 11 requests (`request` follows 10 redirects), 2.0.0 made 21 (`fetch` follows 20). The 11 command line runs all differ because 1.0.4's command failed every time.

These replays ran on Node 24.18.0. On Node 20.20.2 the results for 1.0.4 were the same. For 2.0.0, 13 calls never reached the server and answered `false` (3 fewer same answers, 13 fewer same request lines). The capture closes the server's connections after each call, and Node 20's `fetch` sent the next request on a closed connection and failed with `ECONNRESET`. 2.0.0 answers `false` for any request that fails.

The golden file was only read; the repository's own golden test (`test/golden/golden.test.js`) checks the same 82 calls against every build, with each of these differences named as an exception.

## The command line

| Version | `is-an-image-url cat.png` |
|---|---|
| 1.0.3 | prints `true`, exit 0 |
| 1.0.4 | `TypeError: (options.help || "").replace is not a function`, exit 1 |
| 2.0.0 | prints `true`, exit 0 |

1.0.4 failed the same way for `--help` and `--version`: meow 5 took the help text as a string, and 1.0.4 passed an array (from the repository's survey of 2026-09-25). 1.0.3's help text was a paragraph about why the package was written, a usage line and an example; it had no options. 2.0.0 added `--timeout`, `--help`, `--version` and exit code 2 for bad usage ([Commands](Commands)).

## What 1.0.4 did, run today

The 1.0.4 callback on a few of this wiki's test URLs, printing the answer and whether the callback ran before or after the call returned:

```
photo.png                          true       before return
https://example.com/cat            true       after return
https://example.com/gone           true       after return
https://example.com/untyped        undefined  after return
https://example.com/shouting       false      after return
```

2.0.0 answers `true`, `true`, `false`, `false` and `true` for the same five, all after returning.
