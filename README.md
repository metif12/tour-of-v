# A Tour of V

An interactive tour of the [V programming language](https://vlang.io), modelled on
[A Tour of Go](https://go.dev/tour/). Written in V, served with `veb`, and with
every example compiled and run for the reader.

```
docker compose up --build       # then open http://localhost:8080
```

## What this is

The Go Tour teaches a language by showing a program on every page and letting
the reader change it and run it. This is that idea, for V, with V's own
material rather than a transliteration of Go's.

Nine modules, in reading order:

| Module | Pages | State |
|---|---|---|
| `welcome` — how to use the tour | 5 | written |
| `basics` — modules, variables, functions | 13 | written |
| `controlflow` — for, if, match, defer | 10 | written |
| `moretypes` — structs, arrays, slices, maps, strings | 8 | written |
| `optionresult` — Option and Result in depth | 4 | written |
| `methods` — interfaces, embedding, `str` | 5 | written |
| `generics` — type parameters | 6 | written |
| `concurrency` — spawn, channels, lock | 10 | written |
| `tooling` — the command line, packages, agents | 4 | written |

65 pages of content across 70 example programs. All nine modules are written
and translated into 16 locales.

## How it is put together

```
main.v            routes, startup, the isolation self-test
view.v            the view models the templates render
api/              the JSON endpoints
runner/           compiling and running submitted code
tour/             navigation: the flat page sequence
content/          the lessons, and the example programs
tools/            the example checker, run against a live tour
templates/        veb templates
static/           CodeMirror 5 (vendored), the V mode, app.js, app.css
```

### Content is compiled in, not parsed

A lesson is typed V data, not a file read at startup:

```v ignore
Page{
	title: 'For is V\'s "while"'
	body:  cf_while
	code:  Example{ files: [while_and_forever_file] }
}
```

A malformed lesson is therefore a compile error rather than a runtime surprise,
and the compiler's own checks apply to lesson structure.

Code examples are the exception. Each lives in a real `.v` file under
`content/examples/` and is embedded with `$embed_file`:

```v ignore
const hello_file = CodeFile{
	name: 'hello.v'
	body: $embed_file('examples/hello.v').to_string()
}
```

They have to be. Every string form in V — `'...'`, `"..."`, `r'...'` — still
interpolates `${...}`, and V code examples are full of string interpolation, so
there is no way to write them as V string literals without an escaping layer
leaking into the editor. Embedding real files means the learner reads exactly
what the author wrote, and a renamed file becomes a compile error rather than
an empty editor.

`tour_test.v` checks both of these properties, including that embedded
examples still contain their `${` interpolations.

### Prose is trusted HTML

Page bodies are pre-authored HTML. That is safe by construction: lesson text is
compiled into the binary, so nothing a visitor submits can reach it. Visitor
input flows only through the editor and the API, which escape it.

Writing a page body means three things, all of them load-bearing and documented
on `content.Page` in `content/content.v`:

- HTML attributes use single quotes: `<a href='/list'>`. A double quote would
  end the V string.
- A literal `${` is written `&#36;{`. Every V string form interpolates.
- V backticks are single characters, not string delimiters, so multi line text
  uses ordinary double quoted strings.

### Navigation is one sequence, not a tree

Prev and next walk a flat list of pages spanning every module, so moving forward
never stops to ask what comes next. Page numbers restart at 1 for each lesson,
and an out-of-range number is a real 404 rather than a clamp, so stale links
behave predictably.

### Errors are marked in the editor

The Go Tour scrapes `file:line:` out of the compiler's output in the browser.
Here that parsing happens on the server, in `runner/diagnostics.v`, where it can
be tested, and the API returns a single `diagLine`. Program output is inserted
with `textContent`, never as markup, because a learner program can print
anything at all.

## Running submitted code

This is the part that matters. A tour that executes submitted code is a remote
code execution service; the difference between that and a language tutorial is
entirely whether the sandbox holds.

The design follows the official V playground at
[play.vlang.io](https://play.vlang.io), which uses
[ioi/isolate](https://github.com/ioi/isolate): Linux namespaces, cgroups, a
seccomp filter and a chroot. Each run gets a fresh box, and the compiler is
bind-mounted read-only into it.

| | compile | run |
|---|---|---|
| processes | 10 | 10 |
| memory (RLIMIT_AS) | 2 GB | 500 MB |
| CPU seconds | — | 2 |
| wall clock | 60 s | 3 s |
| network | none | none |

Three deliberate differences from upstream:

**No bypass switch.** The playground's isolate wrapper has a `-d local` build
flag that strips the `isolate` prefix and runs the command directly on the
host — an unsandboxed RCE service that looks identical in the source. There is
no such switch here; every command that touches visitor code goes through
`exec_boxed`.

**The sandbox is verified on every start.** `runner/isolation_check.v` runs
deliberately hostile programs through the real run path before the listener
opens, and the process exits if any of them survives: network access, reading
`/etc/passwd`, writing outside the box, an infinite loop, a memory bomb, a fork
bomb, and a 60 second sleep. This exists because of how the official playground
got it wrong: its `/cgen` endpoint was found running the compiler directly on
the host, and the most recent commit in that repository is titled "fix
vulnerability". A sandbox is a claim that is easy to make and easy to stop
making by accident.

**No arbitrary compiler flags.** The playground accepts user-supplied build and
run arguments, sanitised to `[\w\d\-=]`. That closes shell injection but still
permits flag injection. This tour accepts none.

## Status

Working and verified:

- All 65 pages of content compile. Every runnable example program compiles
  and runs with the expected output; the six unfinished exercise stubs are
  skipped by design, and the deliberately broken one still fails to compile.
- The server renders every lesson, the list, and real 404s for unknown lessons,
  out-of-range pages and wrong URL depth.
- The editor, keyboard shortcuts, persistence, TOC and themes work in a browser.
- `v test .` passes; `v fmt -w .` and `v check-md` are clean.

Every claim a lesson makes about output was checked against the program's
actual output rather than assumed. That caught several, including that
assignment and slicing share rather than copy in this compiler, so the lessons
teach `clone` as the explicit way to get an independent copy instead of
asserting a rule that is version dependent.

Output is stripped of ANSI escape sequences on the server before it is shown. A
compiler error carrying a highlighted source excerpt would otherwise reach the
browser as literal `ESC [ 3 1 m` bytes, and rendering colour from program
output would mean inserting markup built from it.

Verified end to end: a submitted program compiles and runs inside the sandbox,
and `--self-test-only` passes in the privileged container.

Getting there needed four separate fixes, and the reasons are worth keeping
because each one hid the next:

1. **`--processes=10` starved the compiler.** V builds a thread pool sized from
   the CPU count when the compiler starts. Under isolate's process cap the
   compiler died with `V panic: sync__pool__process_in_thread(): Resource
   temporarily unavailable` before printing anything, so every build arrived as
   an empty failure that read like the sandbox refusing to compile. The compile
   phase now gets its own, larger cap while a submitted program keeps the tight
   one. Measured on a 12-CPU host: 10 fails, 20 compiles.

2. **The run phase executed the source file.** It ran `./main.v` rather than the
   `main` that `v main.v` writes, so a successful build failed with `execve:
   Permission denied`. The name now comes from the compiler's own rule.

3. **`compile_flags` was dead.** It was declared and documented but never read,
   so no build received `-g`, `-no-retry-compilation`, `-no-parallel` or
   `-cflags -DGC_MARKERS=1`. Wiring it up also removed a `GC Warning: Marker
   thread N creation failed` line that had been appearing in program output.

4. **The compiler that runs a submission is now the official 0.5.2 release**, not
   the pinned source build. The pinned build cannot compile a hello world with
   the default C toolchain: its C generator passes an `int` where
   `backtrace_exec_capture` expects a `struct array`, so both tcc and gcc reject
   the output. Upstream tracks this as [vlang/v#29412]. An ordinary V install
   hides it by retrying with the 0.5.2 release, which would have cost three
   compiler invocations per Run and mixed a failed build's diagnostics into the
   output a learner reads. The release binary is checksum verified against the
   SHA256 upstream publishes. The pinned source build still compiles the tour
   itself, because `main.v` imports `json2`, which the release carries as
   `x.json2`.

Two upstream bugs were found along the way and are worth reporting rather than
working around. `cmd/tools/oldv.v` runs the command it is given through
`os.exec_or_exit`, which execs an argv array with no shell, so the `&&` in
`install_v1_fallback.sh` arrives as a literal filename and `make v1` cannot
install the fallback. It is not reached by this image any more, and it is left
alone rather than patched in the Dockerfile.

The self-test also had two probes that asserted the wrong thing. One checked
whether the program's own directory existed, which it always does inside a box,
so it reported an escape that was not happening. Both probes now test host-only
paths. The sandbox itself was never wrong; the test was.

`TOUR_SKIP_SELF_TEST=1` runs the server without a sandbox. That is for local
development on a machine where running code is already something you permit. Do
not expose it.

## Developing

Requires V and Docker.

```sh
v fmt -w .          # format, including the veb templates
v test .            # unit tests
v run .             # needs TOUR_SKIP_SELF_TEST=1 outside a container
docker compose up --build
```

Two traps worth knowing, both of which cost time here:

- V excludes any file ending `_test.v` from a normal build, so a module
  function in a file named `self_test.v` is invisible to importers. The
  isolation check is in `runner/isolation_check.v` for that reason.
- An `ARG` before the first `FROM` is global and only in scope for `FROM`
  lines; each stage that uses it must declare it again.

## Adding a page

1. Put the example in `content/examples/`, as a real `.v` file.
2. Add a `CodeFile` constant with `$embed_file`.
3. Add the prose as a `"..."` constant, following the three rules on
   `content.Page`.
4. Add the `Page` to the lesson in `content/<lesson>.v`.
5. `v fmt -w . && v test . && v run .`

`tour_test.v` will tell you if a lesson has no title, if an example embedded as
empty, or if the deliberately broken page stopped being broken.

## Licence

MIT, see [LICENSE](LICENSE). Third party code and assets keep their own
licences, listed in [THIRD_PARTY.md](THIRD_PARTY.md).

## Contributing

`main` is kept deployable, and work happens on a short lived branch. The
branching rules and the checks a change has to pass are in
[CONTRIBUTING.md](CONTRIBUTING.md).