# Memory for an Assistant

An assistant in a chat starts every conversation from zero: it doesn't remember who you are, what
you're working on, or what you figured out yesterday. A smarter model doesn't fix this — memory
lives not in the model but in the files around it. This describes how to build such memory: layers,
laws, rituals, and checks. It's not a library and not a template: your assistant reads this
repository, explains to you what it gives you, and — if you agree — builds memory in its own
repository.

*Русская версия: [README.md](README.md).*

## What you need

Three requirements. They're not wishes — without any one of them the recipe won't work.

**1. An agent on your computer, not in a browser.** It needs file-system access and permission to
write files: a terminal harness (OpenCode, Claude Code, Codex, and the like) or a desktop agent. A
web chat (ChatGPT, Claude in a browser, etc.) won't do: there's nowhere to write. It can tell you
about memory, but it can't build it — and an honest agent has to say so.

**2. A git repository — the home of memory.** The whole system lives around a git repository:
history, rollback, branches, syncing between machines, checking "what changed." Memory without
versions is files you can lose and can't verify. The repository can be new or existing; if there's
no git, the agent will help set it up.

**3. The agent reads `AGENTS.md`** from the folder it runs in (most harnesses can do this).

## How to apply it

1. Show the repository to your assistant — give it the folder path or the link.
2. Say: **"Read this repository in full and tell me what it is and what it will change in my work."**
3. From there it goes on its own: it will explain briefly and to the point, discuss it with you, ask
   where to build, and start only after your "yes."

Installation takes one conversation. You don't need to clone the repository into your project: it's
enough for the assistant to read it.

**Scope:** the recipe grows memory **for an assistant** — in the folder it's launched from. Memory
for a project or a service (when the repository is not an assistant) is a separate task, not covered
here.

## What's inside

`AGENTS.md` — the explanation of how it works and the reproduction procedure (the main file for the
assistant). `LAWS.md` — the three laws of memory with examples and checks. `templates/` — the files
that will appear in your repo, including ready-made texts for the five rituals. `knowledge/` and
`CHANGELOG/` — how the recipe is built and how it has changed.

---

## Memory architecture

Below is how it works and why exactly this way. You can read it before installing: the agent will
still explain it in its own words, but it's better to understand what it will build.

### The problem

A language model doesn't remember conversations. Each session gets a context — whatever fits in the
window — and nothing remains after it. So an assistant that worked out the architecture of your
service with you yesterday will ask today what you do.

This isn't fixed by context size. Even an infinite window won't become memory: you can't put
everything in it forever, and what to put in still has to be decided. Memory is a separate system:
files, rules for writing, rules for reading, and rituals that tie them to the work.

### Memory is a loop, not a store

A store keeps everything you put in it and gradually turns into a dump. Memory works differently:

**woke up → read yourself → lived and learned → wrote it down → woke up different.**

What matters is not the record itself but the **difference** between what was read and what was
written. Reading memory and not changing is useless; writing everything down is harmful. The loop is
the mechanism: it makes the assistant continuing rather than a tool with a diary.

### Four layers of memory

Each layer has its own role — not because it's pretty, but because they have different lifespans and
different editing rules.

**Law — `AGENTS.md`.** Who the assistant is, what it works on, how it speaks and what it doesn't do.
Read every session. Changes rarely: it's "truth now," not a chronicle.

**State — `memory/local.md`.** Who you are, what's fresh, what's open. Lives outside git, personal to
each, rewritten from scratch on every write. It's the anchor so you don't start the day with
questions. The file can be lost — the knowledge isn't in it.

**If work runs on tasks — `memory/tasks/<ID>.md`.** The overview (`local.md`) holds one line per
task, while the detail lives in its file: **state** (where we are, what's decided, how to return —
rewritten from scratch) and **log** (dated events — append-only). That way a long task survives a
session without bloating the overview. Task files are also outside git, personal to each.

**Knowledge — `knowledge/`.** How the work is built: systems, connections, agreements, pitfalls.
Each page answers "how it is now," has a date verified and a source. This is what it was all for: an
expensive investigation isn't repeated twice.

**Journal — `CHANGELOG/`.** What grew and when. Append-only: what was written then isn't rewritten
after the fact. It keeps not "how it should be" but "how it was" — and from that you can see growth.

Plus `memory/manifest.md` — provenance: which version of the setup is installed, at what level, what
deviations were made. Without it, updating in six months is guesswork.

### If there's a lot to do: modules

The four layers work both for a single-task assistant and for one that handles several. But a
multi-topic assistant has a second problem: every topic pays for itself in every conversation. Work,
home, games, creativity — if you keep it all in one context, half of it is taken up by what isn't
being discussed today.

The solution is **modules**: a folder per topic with its own `AGENTS.md`, read only when the topic is
named. It's lazy loading: the context always has a map of topics, not their contents. A module is an
entrance and a frame ("what's here, where to go for depth"); knowledge still lives in `knowledge/`,
not in the modules.

Modules are not mandatory. A single-task assistant doesn't need them: an extra moving part. They
appear when topics become several and start getting in each other's way.

### Three laws

Layers are the cheap part. The expensive part is what keeps them honest. Without these three rules,
memory turns into a confidently lying dump.

**What can be measured isn't stored — it's measured.** Versions, addresses, limits, timeouts, sizes
change without your involvement. A recorded number lies in a month, and the verification date masks
the lie. So a page holds *where* to look (file, field, command), not *what the current value is*. The
exception is a number that has become a decision: "a threshold of 4 meters" is an agreement; it has a
date and an author.

**What was isn't rewritten.** Knowledge is edited: a page answers "how it is now." The journal is
only appended to: the mistake stays visible, the new truth comes as the next entry. Memory with a
cleaned-up history isn't memory but a shop window: what was lived is cut out of it, and with it the
lesson.

**Knowledge enters through review.** Not everything learned deserves memory. Signs: a fact
contradicts what's written; the same question was asked a second time; a connection was named;
someone said "we don't do it that way." The rest stays in the conversation and dies with it — and
that's normal. Noise is more expensive than emptiness: emptiness is honest, noise lies.

### Whom to believe: order of sources

When facts disagree, it matters to know what to believe first. The order: **the working system → its
documentation → the person's word → the assistant's guess**. The system answers directly;
documentation lags; the person's word is a working version to be re-checked; a guess is marked and
enters memory only after verification. Code in the repository is not truth: it can be ahead of what's
deployed or behind it. More in `knowledge/sources.md`.

### Honest limits

An assistant promises "I finish what I start" only together with the ability to say where it ends:
it can be wrong; it may lack access (no network, permissions, key) — and then it names what was
missing rather than imitating work; a session can break off leaving no trace; there are things
beyond it — risk, money, other people's promises. A promise without these caveats is a red flag.

### Rituals

Five actions that turn files into living memory:

- **introduction** — the first conversation: who you are, what you work on, what to call the
  assistant;
- **awakening** — read the state, learn the date, pull the repository, read the fresh journal **and
  the table of contents of the knowledge base** (pages are opened through it, not all loaded);
- **writing** — verify the fact, choose the layer, write with confirmation, mark the event in the
  journal;
- **review** — go through pages with an old date: update, shorten, or delete;
- **dream** — an offline pass between sessions: reconcile memory with the journal and the running
  system, correct what drifted, mark what is unverified; it does not add knowledge or delete pages —
  that waits for the human.

### What it looks like in work

You're figuring out why the deploy fails: three hours, logs, configs, the cause found. The assistant
suggests a page in the knowledge base: "here's the cause, here's where to look, here's what to check
next time." You agree. A month later the same error — the assistant opens the page and fixes it in
ten minutes, not three hours.

You changed the service version. The page doesn't say "2.7.1" — it says where to look for the
version. So memory doesn't lie: it doesn't store what changes by itself.

It turned out a decision written down yesterday was wrong. The old entry isn't erased: the next one
says "we decided so then because of X; now it turns out Y." You can see both the mistake and the
growth.

### What this doesn't give you

The assistant won't become smarter — it already knows how to reason. No personality will appear:
character, name, and voice are grown by a person. No guarantees will appear: a foreign agent
executing the recipe may understand it its own way — that's why the protocol has checks and
acceptance by a fresh session.

Memory is not automation. It has to be maintained: written down, reviewed, kept free of noise. It's a
discipline, not a button. But the discipline pays off: instead of "hello, what are you working on?"
every time — work from where you left off.

## Project status

A working version (the number lives in `VERSION`, not in prose). The recipe ran live for a month in
a working assistant (task layer, knowledge table of contents, order of sources, honest limits — see
`CHANGELOG/2026-11-23.md`), and on 04.12 it was installed by
unfamiliar agents on **foreign** harnesses in empty folders with a real job: on
`aider 0.86.2` (the T0 edge — it doesn't read `AGENTS.md`, the human supplies the files) and on
`codex 0.174` (reads `AGENTS.md` natively and opens memory with tools), and on 06.12 it was checked on
a **hook-only** harness (law and state injected into the prompt, tools disabled: a fresh session
correctly recalled the person, the job and the decision, named the layers, and honestly did not
simulate a write). In each case a fresh session correctly recalled the person, the job and the
decision; on codex the "opened by itself" acceptance was reached. Details — `CHANGELOG/2026-12-04.md`
and `CHANGELOG/2026-12-06.md`.

Still untested: the onboarding conversation with a **live** stranger (all installs were simulated by a
task). So it is a working recipe, not yet a product. Licensed under MIT (see `LICENSE`).

*The name is `yesterday`: the assistant gets a yesterday.*
