# Voice note storage budget

Recording and playing audio is I/O that can't be stated as a contract, so this crate models only the storage side of a voice-note app. `pack` takes note durations and a time budget and returns how many notes fit, taking each note that still fits in order. The contract proves the result equals the spec `packed`, and the subtractions and counter can't overflow. I couldn't run the Rattle compiler here, so the loop invariant and the default tactic are untested and may leave open goals.

Proved: the Rattle compiler accepted every proof when it was built on Rattled.

## Build and check it

Rattle needs an x86-64 Linux machine with AVX2.

1. Clone Anthropic's Rattle next to this folder and build its compiler as its README says:

```
git clone https://github.com/anthropics/rattle ../rattle
```

2. Build this program. A clean build means every contract in `src/lib.rt` is proved:

```
bazel build //:program
```

Made on [Rattled](https://rattled.fun/p/984b4a55a7b8). Rattle is Anthropic's language: https://github.com/anthropics/rattle
