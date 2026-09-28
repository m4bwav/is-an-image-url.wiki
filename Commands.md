# Commands

The package installs one command, `is-an-image-url`. It takes one URL or file name, prints `true` or `false`, and exits 0 either way. It uses the same function as the library, so [How the answer is decided](How-The-Answer-Is-Decided) applies. The examples ran the published 2.0.0's `dist/cli.mjs` with Node 24.18.0; `https://example.com` stands for a local test server.

```console
$ is-an-image-url https://example.com/cat
true
$ is-an-image-url https://example.com/about
false
$ is-an-image-url cat.png
true
$ is-an-image-url notes.txt
false
```

`https://example.com/cat` is served as `image/png` and `/about` as `text/html`; the file names need no request.

In a project that depends on it, `npx is-an-image-url cat.png` printed `true`. The README also suggests `npx is-an-image-url <url>` without installing; that was not tested for this wiki.

## Options

```console
$ is-an-image-url --help

  Check whether a URL points to an image.

  Usage
    $ is-an-image-url <url> [--timeout <ms>]

  Prints true or false. A file name or a URL whose path ends in an image
  extension is answered without a request; any other URL is requested and
  answered from the Content-Type of the response.

  Options
    --timeout <ms>  Give up after this many milliseconds (default 20000)
    --help, -h      Show this help
    --version, -v   Show the version

  Exit codes
    0  true or false was printed
    2  bad usage

  Example
    $ is-an-image-url "https://avatars.githubusercontent.com/u/9919?v=4"
    true
```

`-h` prints the same text. Help goes to standard output and exits 0.

```console
$ is-an-image-url --version
2.0.0
```

`-v` is the same.

`--timeout` takes milliseconds, as `--timeout 300` or `--timeout=300`. Against a server that takes 1.5 seconds to answer, both printed `false`:

```console
$ is-an-image-url https://example.com/slow?ms=1500 --timeout 300
false
```

## Output and exit codes

The answer goes to standard output, one line, and the exit code is 0 whether the answer is `true` or `false`. A network failure is an answer too:

```console
$ is-an-image-url http://127.0.0.1:1/cat; echo $?
false
0
```

(Nothing listens on the port: the run used a port it had just closed.) So a script tests the printed word, not the exit code; [Recipes](Recipes#a-shell-loop-over-a-file-of-urls) has a loop.

Bad usage prints an error line and then the help to standard error, and exits 2:

```console
$ is-an-image-url
error: a URL is required
```

The first line of the error for each kind of bad usage:

```console
$ is-an-image-url cat.png notes.txt
error: give one URL at a time
$ is-an-image-url https://example.com/cat --timeout 0
error: --timeout takes a positive number of milliseconds, not "0"
$ is-an-image-url https://example.com/cat --timeout soon
error: --timeout takes a positive number of milliseconds, not "soon"
$ is-an-image-url --timeout
error: Option '--timeout <value>' argument missing
$ is-an-image-url --foo cat.png
error: Unknown option '--foo'. To specify a positional argument starting with a '-', place it at the end of the command after '--', as in '-- "--foo"
```

The last message comes from Node's `parseArgs`, and its quotes are unbalanced as printed. After `--`, an argument that starts with `-` is taken as the input: `is-an-image-url -- --foo` printed `false`.

## Before 2.0.0

The 1.0.4 command failed on every call, `--help` included, with `TypeError: (options.help || "").replace is not a function`, and exited 1. 1.0.3's worked. 2.0.0 brought it back with `--timeout`, `--help`, `--version` and exit code 2 for bad usage. [Versions and upgrading](Versions-and-Upgrading#the-command-line) has the details.
