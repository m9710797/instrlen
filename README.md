# instrlen

`instrlen` is an MSX-DOS `.COM` program for investigating undocumented Z80
and R800 instructions, specifically how many bytes an opcode sequence
consumes.

For each opcode byte, the program executes the given prefix and that byte,
then uses RST 8 sleds and landing pads to infer the sequence length and
identify some control-flow or stack effects. See the comments in
[instrlen.z80](./instrlen.z80) for the full method, output legend, and
limitations.

## Build

With Pasmo installed, run:

```sh
pasmo instrlen.z80 instrlen.com
```

## Run

Run `INSTRLEN.COM` from MSX-DOS on the target machine. With no arguments it
probes all opcode bytes without a prefix. You can supply up to three
two-digit hexadecimal prefix bytes (for example, `INSTRLEN DD`); `-xx`
skips a specific probe.

The program prints a 16-by-16 grid. Each cell reports the length, or `?`
when it cannot be measured, and may include a control-flow or stack-effect
marker. This excerpt is from an actual no-argument run:

```text
A>instrlen
INSTRLEN
    0   1   2   3   4   5   6   7   8   9   A   B   C   D   E   F
00: 1   3   1   1   1   1   2   1   1   1   1   1   1   1   2   1
10: ?Jr 3   1   1   1   1   2   1   ?Jr 1   1   1   1   1   2   1
...
C0: 1R  1+2 3Ja ?Ja 3C  1-2 2   E   1R  ?R  3Ja 2   3C  3C  2   E
...
n=length (?=unknown)  +k/-k=SP moved k bytes
Ja/Jr/Jh=jump abs/rel/via reg  C=call  R=ret
E=excluded  S=skipped  !!!=anomaly
```

`E` marks an excluded probe. Results depend on the target CPU.

**Caution:** probes run on the target CPU and there is no timeout. A probe
may hang or have other unexpected effects; review the source limitations
before using prefixes.

## License

GPL-3.0-or-later. See [LICENSE](./LICENSE).

Copyright (C) 2026 Wouter Vermaelen.
