# jc-blood: a jc alternative in Blood for converting command output to JSON

jc-blood is an independent partial port of [jc](https://github.com/kellyjonbrazil/jc) 1.27.0 written in [Blood](https://github.com/anomalyco/blood) that turns the output of common commands into JSON with the same keys and values. It is for shell users and scripts that want to parse output from 11 commands such as `df`, `ls`, `ps`, and `git log` into JSON without running Python. This first version is not a full copy of jc yet, and it is written in Blood 0.0.23, which is pre-alpha: expect breaking changes, and do not rely on this tool for anything critical yet.

```sh
$ jc-blood -p df -h /
[
  {
    "filesystem": "/dev/disk1s1",
    "size": 499963174912,
    ...
```

> **Not a full copy yet.** This first version does part of what jc does. The goal is an exact copy, and the missing parts
> are listed below.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

Install Blood 0.0.23, then in this folder:

```sh
blood build jc.main -o jc-blood
blood test
```

## Use

```sh
df -h | jc-blood --df           # read from a pipe
jc-blood df -h                  # run the command itself
jc-blood -p git log --stat      # indent the output
jc-blood -r ps aux              # keep every value as text
```

Parsers: `--df`, `--dig`, `--du`, `--env`, `--git-log`, `--ifconfig`, `--ls`, `--lsof`, `--mount`,
`--ping`, `--ps`. Options: `-p`/`--pretty`, `-r`/`--raw`, `-q`/`--quiet`, `-h`/`--help`,
`-v`/`--version`. `-m` and `-u` are accepted and do nothing. Options come before the command.

The exit status is 0, or 100 when the input cannot be parsed. When jc-blood runs the command itself,
the status of the command is added, up to 255.

## Missing and different

Missing:

- every other parser of jc, including `netstat`, and the parsers for file formats
- the streaming parsers, YAML output, colors, slices, `--slurp`, `--meta-out`, plugins, reading
  `/proc` files, and shell completions
- the AIX form of `mount`
- dates with month names in other languages, and `TZ` rules written out in full, such as
  `EST5EDT,M3.2.0,M11.1.0`. Zone names such as `America/Los_Angeles` work. An unknown zone is UTC.

Different:

- In the output of macOS `ping`, jc loses an error that is followed by a timeout before its packet
  header. jc-blood keeps it.
- Input is limited to 4 GB.
- Unknown short options are refused.
- On damaged input with stray non-ASCII characters, results can differ. In a test with randomly
  changed fixtures this happened about once in 3,000 inputs.

## Results

Compared with jc 1.27.0 on Python 3.15.2, Apple silicon, macOS. The machine was busy, so times are
approximate. The output was identical, byte for byte, for every input in this table.

| Input | jc | jc-blood | jc memory | jc-blood memory |
|---|---|---|---|---|
| `df`, 1.5 KB (start-up) | 52 ms | 3 ms | 29 MB | 2.6 MB |
| `ls -l`, 10 files | 0.04 s | under 0.01 s | 27 MB | 2.5 MB |
| `ls -l`, 12,000 files, 0.8 MB | 0.11 s | 0.01 s | 41 MB | 5.6 MB |
| `ls -l`, 280,000 files, 18 MB | 1.8 s | 0.21 s | 268-310 MB | 51 MB |
| `ps aux`, 9,000 rows, 1 MB | 0.13 s | 0.01 s | 44 MB | 3.8 MB |
| `ps aux`, 200,000 rows, 23 MB | 1.5 s | 0.21 s | 374-388 MB | 56 MB |
| `git log --stat`, 4,000 commits, 0.9 MB | 0.09 s | 0.02 s | 39 MB | 6.1 MB |
| `git log --stat`, 80,000 commits, 19 MB | 0.88 s | 0.44 s | 237 MB | 53 MB |

Memory is about two to three times the size of a large input. Output over 1 MB is written as it is
made. For `ls`, `mount`, `dig` and `git log` the input is then read through twice, so that bad input
prints an error and no partial JSON.

## Tests

`tests/fixtures` holds 155 pairs of command output and expected JSON from jc, and 3 of our own in `own`.
They are unchanged, except that names, e-mail addresses and private network addresses of people were replaced by examples of
the same length, the same way in output and JSON.

## Credit and license

MIT, see [LICENSE](LICENSE). This is a translation of parts of jc by Kelly Brazil and contributors,
and the fixtures are theirs. The `ifconfig` expressions come from ifconfig-parser and the size
conversion from humanfriendly. This project is not affiliated with jc.

## Questions

### Can jc-blood replace jc?

No, jc-blood is a partial first version written in pre-alpha Blood 0.0.23 and is not affiliated with jc. It supports 11 parsers (df, dig, du, env, git-log, ifconfig, ls, lsof, mount, ping, and ps) and is missing every other jc parser including netstat and file-format parsers, plus streaming parsers, YAML output, colors, slices, --slurp, --meta-out, plugins, reading /proc files, shell completions, AIX mount, non-English month names, and full TZ rules. Expect breaking changes and do not rely on it for critical work.

### How fast is jc-blood compared to jc?

In measurements by this project on Apple silicon macOS against jc 1.27.0 on Python 3.15.2 with byte-for-byte identical output, parsing a 1.5 KB df output took 3 ms and 2.6 MB versus 52 ms and 29 MB for jc. On larger inputs, ls -l with 280,000 files (18 MB) took 0.21 s and 51 MB versus 1.8 s and 268-310 MB, and ps aux with 200,000 rows (23 MB) took 0.21 s and 56 MB versus 1.5 s and 374-388 MB.

### Which jc parsers and options work in jc-blood?

It implements 11 command parsers (--df, --dig, --du, --env, --git-log, --ifconfig, --ls, --lsof, --mount, --ping, and --ps), either reading from a pipe or running the command directly. It supports -p/--pretty, -r/--raw, -q/--quiet, -h/--help, and -v/--version, accepts -m and -u as no-ops, and limits input to 4 GB.
