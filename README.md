<p align="center"><img src=".github/header.svg" alt="blood-childproc: Child processes with pipes that never make you wait" width="100%"></p>

# blood-childproc

[![CI](https://github.com/msalexms/blood-childproc/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-childproc/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-childproc?color=d3202f)](https://github.com/msalexms/blood-childproc/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-childproc.svg)](https://bloodpkg.org/pkg/msalexms/blood-childproc/)

**Child processes with pipes that never make the caller wait.**

For programs with a single loop, such as a GUI: start a program, and in each turn of the loop take what it has written, give it what fits and ask whether it has ended. No call waits for the child, so no threads are needed, and ending it also ends everything it started.

## Features

- Reads and writes that return at once, with what there is or what fits.
- stderr in the same pipe as stdout, in order, or apart.
- `kill` ends the whole tree: a job object on Windows, a process group on Linux.
- The exit code without waiting, remembered once known.
- No shell and no search in `PATH`. Arguments arrive as they are, with spaces, quotes and any letters; `raw` is there for `cmd.exe`, which has its own rules.
- No console window on Windows.
- A child gets its own pipes and never those of another child, so each one sees the end of its input.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.1`](https://github.com/msalexms/blood-childproc/tree/v0.1.1); with Blood 0.0.19, [`v0.1.0`](https://github.com/msalexms/blood-childproc/tree/v0.1.0). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "childproc", source: .Git { url: "https://github.com/msalexms/blood-childproc", tag: "v0.1.2" }, allow_ffi: true }
]
```

Then run `blood pkg lock`. The dependency needs `allow_ffi: true` for the system functions listed in its `package.blood`.

## Quick start

```blood
namespace app

fn main() -> u8 needs { std.sys.Clock, std.sys.Stdio } fails { childproc.ChildError, std.sys.IoError } {
    provide { childproc.ChildSys } {
        let c = if std.os.target() == .Windows {
            childproc.Child.spawn("C:\\Windows\\System32\\cmd.exe", [], childproc.Options { raw: "/D /S /C \"ver & sort\"" })?
        } else {
            childproc.Child.spawn("/bin/sh", ["-c", "uname; sort"], childproc.Options {})?
        }
        let input = std.bytes.of_str("pear\napple\n")
        let sent: u64 = 0
        let output = std.bytes.Bytes.new()
        while true { // the loop of your program
            if sent < input.len() {
                sent += c.write(input[sent..input.len()])?
                if sent == input.len() { c.end_input() }
            }
            if c.read(mut output) is .End { break }
            std.sys.Clock.sleep(std.time.millis(5))
        }
        std.sys.Stdio.write_out(output.view_of())?
        c.close()
    }
    0
}
```

## Guide

### Writing

`write` takes the bytes that fit now and returns how many they were, 0 when the pipe is full. Keep the rest for the next turn, and read in between: a child whose output nobody reads stops reading its input. Call `end_input` after the last byte, as many programs wait for the end. `write` fails once the child has closed its input or ended.

### When a child has ended

`exit_code` is about the child alone. `read` says `End` when everyone who has the pipe is gone, and what the child started usually has it too. So there are two cases:

- `read` says `End` before there is an exit code. The child closed its output, or is about to end: ask for the code again in the next turns.
- There is an exit code, but `read` says `Nothing`. The child left something running, which may still write. All that the child itself wrote is already in the pipe: ask `exit_code` first, then read until something other than `Got`, and nothing of it is missing. After that go on reading, or call `kill` or `close` to end what was left.

### cmd.exe and batch files

On Windows a program gets its arguments as one text. `args` are quoted in the way nearly every program understands, but not `cmd.exe`: give it `raw`, which goes after its name exactly as it is. With `/S`, `cmd.exe` takes off the first and the last quote and runs what is between them:

```blood
childproc.Options { raw: "/D /S /C \"\"C:\\my tools\\build.bat\" fast\"" }
```

A `.bat` or `.cmd` as the program is refused, because Windows would run it with `cmd.exe`, and a quote in an argument could then start something else. Never put text you don't trust in `raw`.

### Ending

`kill` ends the child and all it started; its last output can still be read. `close` does the same with whatever still runs, waits a few milliseconds for the child to be gone, and frees everything. Call it once for each child, also when it ended by itself.

## API

| API | What it does |
| --- | --- |
| `Child.spawn(program, args, options)` | Starts a program, given by its full path |
| `Options { cwd, input, join, raw }` | Folder, whether it gets a pipe for its input, whether stderr goes with stdout, and the command line for Windows |
| `Child.read(mut into)`, `Child.read_errors(mut into)` | `Got(n)`, `Nothing` or `End`; at most 64 KB each time |
| `Child.write(bytes)` | How many bytes it took, 0 when the pipe is full |
| `Child.end_input()` | The child reads the end of its input |
| `Child.exit_code()` | `.None` while it runs |
| `Child.kill()` | Ends it and what it started; its exit code is then 137 |
| `Child.close()` | Ends what still runs and frees everything |
| `ChildError { message }` | What went wrong, in words |
| `ChildSys` | The system calls: `provide` it once, and name it in `needs` |

## Platforms

Windows 10 or later and Linux, with glibc 2.29 or later or musl 1.1.24 or later. CI runs the tests on Linux; on Windows they have been run on Windows 11.

## Limits

- On Linux a process that leaves the group of the child, as `setsid` does, isn't ended by `kill` or `close`. On Windows, neither is one that a service starts for the child.
- On Linux the group of the child is not that of the terminal, so it can't read from a terminal that your program was started in.
- On Linux a child that has ended stays in the list of processes, as a zombie, until `close`. This keeps its number from being given to another process, which `kill` could then hit.
- If your program ends without `close`, Windows ends its children and Linux doesn't.
- On Linux, a program that ignores `SIGCHLD` or waits for any child gets -1 as the exit code, and `kill` does nothing once the child itself has ended.
- On Windows, a write goes in halves when it doesn't fit whole, so a nearly full pipe costs some twenty short system calls.

## Development

```sh
blood test
```

## Related

- [blood-winshells](https://github.com/msalexms/blood-winshells): the installed shells, with the path and the arguments to start each one.
- [blood-tunnel](https://github.com/msalexms/blood-tunnel): rules to forward ports by SSH, and the arguments that open them.

## Licence

MIT, see [LICENSE](LICENSE).
