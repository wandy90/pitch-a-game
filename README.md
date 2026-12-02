# Pitch a Game in One Line

A one-line entry for make.fun's **Pitch a Game in One Line**.

The pitch:

> LAST SIGNAL: you're the night-shift radio operator for a town that vanished in 1962 — and tonight, something finally answers back.

## What this is

`main.ts` (Node 22, no dependencies) writes that single line to
`/output/entry.txt` and nothing else. The text is a constant, so every
run produces the same bytes.

Run it outside the grader with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## License

MIT
