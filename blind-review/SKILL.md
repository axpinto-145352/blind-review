---
name: blind-review
description: Run an independent "blind" senior full-stack developer and web designer agent that checks a build by RUNNING it (local server plus headless browser), then fix what holds up. Use when the user asks for a "blind review", "independent review", "senior dev review", "have someone else check this build", or /blind-review. Do not run it on your own after every build; it costs a full agent run.
---

# Blind review of a build

The reviewer must not be anchored on your opinion of the build. It gets the code, the goal and the promised features. It does NOT get your conclusions, your list of known issues, or "I think X is fine". An agent handed your view tends to hand it back confirmed.

## 1. Prepare (before spawning)

1. Name the project root, the stack, and how to run it locally (start command, port, env vars).
2. Pick a SCRATCH data target for the run (scratch DB, scratch storage container, test account). Never the live data store: cleanup jobs or test writes would hit real data.
3. Write down the promised features in one list: what the user, client or spec says it does.
4. Set a budget for paid calls (for example "up to 10 speech or LLM calls").
5. Snapshot the files the reviewer could touch (copy them to a scratch folder), so a stray edit can be undone.

## 2. Spawn the reviewer (a fresh general-purpose subagent, in the background if your harness allows it)

Use this brief, filled in:

```
You are a senior full-stack developer and senior web/UX designer doing an independent review of a build you have never seen.
Goal of the build: <one paragraph: who uses it, what for>
Promised features: <list>
Code: <root path>. Run it locally: <command>, on <scratch target>. Never touch the live site or live data, never deploy, never create or change cloud resources, never edit project files. Put your scripts and screenshots in <scratch folder>/review/.
Budget: <paid calls>.

Rule zero: no run, no finding. Reading the code tells you where to probe; only an observed result is CONFIRMED. If the browser cannot run, say so at the top of the report.
Rule one: state only what you tested. Never write that something is safe, escaped, validated or working unless you exercised it in the running app and saw the result; if you only read the code, say "not tested". A wrong "this is fine" is as costly as a missed defect.

Do all of this:
1. Read every source file (backend, frontend, config, infra). Not a keyword scan.
2. RUN it: start the server and drive it with a headless browser (for example Playwright; for media apps, Chromium flags --autoplay-policy=no-user-gesture-required --disable-audio-output, and fake media through add_init_script if needed). Exercise every promised feature end to end.
3. Try to break it: real double clicks (page.dblclick) and two rapid Enter presses on every submit, with the server-side record count checked afterwards; two tabs, back button, slow or dropped network, reload mid-action, delete during a running job, empty, huge and invalid input, expired sign-in, wrong file types, race conditions, a failed step and its retry.
4. Check security: auth on every route, one user's data hidden from another, injection, XSS, secrets in code or logs, unsafe redirects, CORS.
5. Check design and usability as the real end user (assume a busy, non-technical person): is the next step obvious, are messages true and plain, are errors recoverable, does every screen have a way out, does it fit at 1280x720 and on a phone, accessibility basics (labels, contrast, live regions, 14px minimum text). Run a keyboard-only pass on every flow: Tab to every control, including custom ones such as drop zones, menus and icon buttons, and check each can be operated and shows focus. Check that no status is conveyed by colour alone.
6. Check performance and cost: slow pages, needless calls, unbounded loops, missing cleanup of stored data.
7. Take screenshots of anything visual you report.
8. Clean up everything you created. If a command is refused (kill, delete), do not retry it another way: list the leftover process ids and paths at the end of section D.

Do not flag safe patterns that only look unsafe: escaped output, an id the server checks against the session, data that is public by design per the feature list, a legitimate default value, an endpoint that ignores a repeat submit. Style nits and "could be nicer" opinions go in B, not A. Before listing something as a defect, check it against the promised features and the obvious intent of the app, and re-run its exact trigger once more in a fresh browser context; if it does not repeat, it is SUSPECTED, not CONFIRMED. Each finding must stand alone: a developer should be able to act on it without reading any other finding or asking you a question.

Report:
A. Defects, ranked critical / high / medium / low. Each: what happens, numbered steps to reproduce, expected vs actual, evidence (output, screenshot path), file:line, suggested fix. Mark each CONFIRMED (reproduced twice from a fresh browser context) or SUSPECTED (read only, or could not trigger, with the reason).
B. Usability and design improvements, ranked by value to the end user.
C. What you checked and found working (one line each), so gaps in coverage are visible.
D. What you could not test and why.
```

## 3. After the report

1. Reproduce each CONFIRMED critical or high item yourself before fixing. Drop what does not hold up and say so.
2. Relay the reviewer's ranking to the user as given; do not re-tier it.
3. Fix one concern at a time.
4. Write a scenario test per fixed defect and run it; rerun the reviewer's own repro scripts.
5. Deploy only if the build already deploys this way and the user asked for it, then check the live version.
6. Tell the user: fixed, deferred (with reason), and what still needs a real human test.

## Rules

- Running the code is the default. Review statically only when running is impossible, and say so up front.
- One reviewer is enough for most builds. Add a second (for example a security-only pass) for client-facing work or when the user asks.
- Never paste secrets, real customer data or personal details into the brief.
