# fazaw

fazaw exists because charset guess on media types kept going wrong in our scripts.

Charset guess checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about charset guess
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/fazaw/releases) and [wiki](https://github.com/tahuq/fazaw/wiki)

## The problem

Edge cases drive this project. Example one: browsers sniff content and may ignore a declared type unless nosniff is set. Example two: parameters like charset are part of the media type and change its meaning.

## Setup

```sh
npm install github:tahuq/fazaw
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx fazaw sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- File extensions map to types differently across operating systems.
- Application/octet-stream is the safe default for unknown binary data.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body.

## Example run

```
[WARN] fazaw type=1 browsers sniff content and may ignore a declared type unless
[WARN] fazaw type=2 parameters like charset are part of the media type and chang
[OK] fazaw type=3 type and subtype are case-insensitive, parameter values may 
[OK] fazaw type=4 file extensions map to types differently across operating sy
[FIXABLE] fazaw type=5 application/octet-stream is the safe default for unknown bin
[WARN] fazaw type=6 multipart boundaries must not appear inside any part body
[WARN] fazaw type=7 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
