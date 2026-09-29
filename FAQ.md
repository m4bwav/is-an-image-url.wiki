# FAQ

The repository has no issues yet, so these are the questions its behaviour raises. Each answer links to where it is shown.

## Why is my image URL `false`?

The usual reasons, each shown on [How the answer is decided](How-The-Answer-Is-Decided):

- The server sends a `Content-Type` that does not start with `image/`, such as `application/octet-stream`, or none at all. The package trusts the header, not the bytes.
- The status is not 2xx, even if the body is an image.
- The URL has a user name or password, or a scheme other than `http:` or `https:`.
- The request failed or timed out (default 20 seconds). There is no error; the answer is `false`.
- In Deno, the script has no `--allow-net` (below).
- In a browser, the server sends no CORS headers (below).

## Why is `photo.avif` false?

The extension list is is-image 3.1.0's, which has no `.avif` or `.jxl`. A file name ending in `.avif` is answered from that list, so it is `false`. A URL ending in `.avif` is requested instead, and it is `true` when the server says `image/avif`.

## Does it check that the file really is an image?

No. It reads the `Content-Type` header, or the file extension, and nothing else. The body is not downloaded: for an 8 MiB image the server's write never finished ([How the answer is decided](How-The-Answer-Is-Decided#the-body-is-not-read)).

## Does it use HEAD?

No, one `GET` (and one per redirect); the body is cancelled once the headers are in.

## Deno answers `false` for every URL

Run it with `--allow-net`. Deno 2.9.6, without the flag and with no terminal to ask for permission, refused the request, and the package turned the failure into `false`, with no error printed. `photo.png` was still `true`, since it needs no request ([Getting started](Getting-Started#deno)).

## Does it work in a browser?

The README says it does for servers that send CORS headers, and that for other sites the answer is `false`, because the browser hides the response's `Content-Type`. Not tested for this wiki.

## Can I use `util.promisify`?

No need, and it gives wrong answers: `promisify` treats the first callback argument as an error, so an image rejects with `true`. Call the function without a callback to get a Promise ([Recipes](Recipes#from-the-callback-to-a-promise)).

## Why does `urls.map(isAnImageUrl)` throw?

`map` passes the index as the second argument, and a number is neither a callback nor options. Write `urls.map(url => isAnImageUrl(url))`.

## `AbortSignal.timeout()` rejects, but `timeout` resolves `false`. Why?

A signal cancels the check, and a cancelled check rejects with the signal's reason, a `TimeoutError` here. The `timeout` option is part of the check: running out of time is an answer, `false`. [Edge cases and errors](Edge-Cases-and-Errors#cancelling-with-a-signal) shows both.

## Is it safe on a server with URLs from users?

Not on its own. It requests whatever it is given, internal addresses included, and follows redirects to any host. Put the requests behind an egress proxy or firewall that blocks internal addresses, as the README advises ([Recipes](Recipes#on-a-server-untrusted-urls)).

## How do I use a proxy?

Node's `fetch` ignores `HTTP_PROXY` and `HTTPS_PROXY` unless you start Node with `--use-env-proxy` or set `NODE_USE_ENV_PROXY=1` ([Recipes](Recipes#through-a-proxy)). Both worked on Node 24.18.0; Node 20.20.2 has neither.

## Can I set headers, such as a User-Agent?

No. The only options are `timeout` and `signal`. The request goes out with `fetch`'s own headers; in Node that is `user-agent: node`.

## Does 1.x still work?

1.0.4 still installs, and its library still answers as its golden recording of 2026-09-25 says: a replay on 2026-09-28 matched in all 82 calls. Its command line tool fails on every call. Every 1.x version is deprecated on npm, and it depends on `request`, which npm reports as deprecated when installing. [Versions and upgrading](Versions-and-Upgrading) lists what changes on the move to 2.0.0.
