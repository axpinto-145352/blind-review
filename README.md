# blind-review

A Claude Code skill that sends a fresh agent to review a web build by **running it**, not just reading it.

Code reviews by the same agent that wrote the code tend to approve the code. Reviews that only read the source miss what breaks at runtime: double submits, back-button state, races, layouts that fall apart on a phone. This skill fixes both problems:

- **Blind.** The reviewer gets the goal, the promised features and the code. It never sees the builder's conclusions or "known issues".
- **Run, don't read.** It starts the app on scratch data, drives it with a headless browser, and tries to break it.
- **Evidence-tagged.** Every defect is CONFIRMED (reproduced) or SUSPECTED (read only), with repro steps and file:line.
- **Coverage made visible.** The report lists what was checked and found working, and what could not be tested.
- **Verified before fixed.** The builder reproduces each critical or high finding before acting on it.

## Install

```bash
git clone <this repo>
cp -R <repo>/blind-review ~/.claude/skills/blind-review
```

Then ask Claude Code for a "blind review" of a build.

## Notes

- It costs a full agent run, so call it on purpose rather than after every change.
- Point it at a scratch database or test account. The brief tells the reviewer never to touch live data or deploy.

## License

MIT
