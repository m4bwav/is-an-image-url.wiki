# How the answer is decided

`isAnImageUrl` goes through these steps in order and stops at the first that gives an answer. The callback form and the Promise form follow the same steps.

1. `''`, `null`, `undefined`, `0`, `NaN` and `false` are `false`.
2. A string that does not look like a URL is answered from its file extension.
3. A string that looks like a URL but that the URL parser refuses is `false`.
4. A URL whose path ends in an image extension is `true`, without a request, whatever its scheme.
5. Only `http:` and `https:` URLs without a user name or password are requested. Everything else is `false`.
6. The URL is requested with `GET`, following redirects. The answer is `true` when the final response has a 2xx status and a `Content-Type` that starts with `image/`, in any case. The body is not downloaded.
7. A network error, a refused connection, a redirect loop or a timeout is `false`.

## Every step, with the request it made

Each input below went through `await isAnImageUrl(input)` against 2.0.0, with a local test server standing in for `example.com`. The requests the test server saw, and the answers:

```
true  no request                  photo.png
false no request                  notes.txt
true  no request                  C:/pictures/cat.gif
true  no request                  example.com/cat.png
false no request                  photo.avif
true  no request                  program.fs
true  no request                  photo.heic
true  no request                  https://example.com/missing.png
true  no request                  https://example.com/missing.PNG?w=10
false GET /page?file=cat.png      https://example.com/page?file=cat.png
false GET /page                   https://example.com/page#cat.png
true  GET /cat                    https://example.com/cat
true  GET /logo.svg-as-page       https://example.com/logo.svg-as-page
true  GET /shouting               https://example.com/shouting
false GET /about                  https://example.com/about
false GET /octet                  https://example.com/octet
false GET /untyped                https://example.com/untyped
false GET /gone                   https://example.com/gone
true  GET /photo.avif             https://example.com/photo.avif
true  GET /moved, GET /cat        https://example.com/moved
true  GET /cat                    http://localhost/cat
true  GET /elsewhere, GET /cat    https://example.com/elsewhere
false 21 x GET /loop              https://example.com/loop
false no request                  http://user:secret@example.com/cat
false no request                  ftp://example.com/cat
false no request                  http://127.0.0.1:1/cat
false no request                  //example.com/cat
false no request                  http://127.0.0.1:99999/cat
```

What the server sent for each path:

| Path | Response |
|---|---|
| `/cat` | 200, `image/png` |
| `/logo.svg-as-page` | 200, `image/svg+xml; charset=utf-8` |
| `/shouting` | 200, `IMAGE/PNG` |
| `/about`, `/page` | 200, `text/html` |
| `/octet` | 200, PNG bytes as `application/octet-stream` |
| `/untyped` | 200, PNG bytes, no `Content-Type` |
| `/gone` | 404, `image/png` |
| `/photo.avif` | 200, `image/avif` |
| `/moved` | 302 to `/cat` |
| `/elsewhere` | 302 to `/cat` on the host name `localhost` |
| `/loop` | 302 to itself |

`http://127.0.0.1:1/cat` stands for a port where nothing listens (the run used a free port it had just closed). `missing.png` and `missing.PNG` do not exist on the server; they were never asked for.

## Is it a URL?

A string counts as a URL when it matches the pattern of is-url 1.2.4, which the package carries inline: an optional scheme, then `//`, then a host that is `localhost` or contains a dot. So `example.com/cat.png`, without `//`, is not a URL: its extension answers. `C:/pictures/cat.gif` and `photo.png` are file paths and answered the same way.

Two kinds of string pass the pattern but not the URL parser, and answer `false`: protocol-relative strings such as `//example.com/cat`, and ports above 65535. (1.0.4 threw `TypeError: Invalid URL` for them.)

The pattern refuses hosts without a dot other than `localhost`, which includes IPv6 literals such as `http://[::1]/cat`: those are answered from their extension. The golden recording of 1.0.4 has both cases, and 2.0.0 answers them as 1.0.4 did (`false` for `http://[::1]/cat`, `true` for `http://[::1]/cat.png`).

## The extension list

The list is is-image 3.1.0's, unchanged since 1.x, and the check ignores case (`missing.PNG` counts). It has surprises:

- `.fs`, `.int`, `.max` and `.raw` count as images (`program.fs` above).
- `.heic` counts; `.avif` and `.jxl` do not. A file name ending in `.avif` is therefore `false`, while a URL ending in `.avif` is requested and the server's `Content-Type` decides (`/photo.avif` above was `true` because the server said `image/avif`).
- Only the path counts. An extension in the query string (`?file=cat.png`) or the fragment (`#cat.png`) does not, so those URLs are requested. The fragment is never sent to the server: the request was `GET /page`.

## The request

One `GET` for the URL, then one per redirect. The redirect loop above made 21 requests before `fetch` gave up, which is Node's limit of 20 redirects. Redirects to another host are followed (`/elsewhere` went to `localhost`). A redirect to a URL with a user name or password is refused by `fetch`, so it answers `false`.

The headers are `fetch`'s own. What Node 24.18 sent, as the test server logged it:

```
GET /cat (answer true)
connection: keep-alive
accept: */*
accept-language: *
sec-fetch-mode: cors
user-agent: node
accept-encoding: gzip, deflate
```

There is no option to add or change headers, and no `HEAD` request.

## The body is not read

The answer comes from the status and headers. Then the body is cancelled, which closes the download. For an 8 MiB image, the answer was `true`, and the server's write of the body never finished. The server's log shows:

```
body finished: false, all bytes written: false
```

1.0.4 read every image to the end before answering.

## What is never requested

- A URL with a user name or password (`http://user:secret@example.com/cat`): `false`, and the credentials are never sent. 1.0.4 sent them, and on a redirect to another host passed them on in the `Referer` header (CHANGELOG, Security).
- Other schemes, such as `ftp:` and `file:`, are `false` unless the path ends in an image extension.
- Anything the URL parser refuses.
