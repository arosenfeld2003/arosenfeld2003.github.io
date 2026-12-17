---
title: "CS146S Remix, Part 3: What 21 Releases Changed in Claude Code's Prompt"
date: 2026-12-13T09:00:00-08:00
draft: true
tags: ["ai-engineering", "coding-agents", "mitmproxy", "prompt-caching", "claude-code", "system-prompts", "cs146s"]
category: "technical"
summary: "I reran the same graded task on Claude Code 2.1.332, three weeks and 21 releases after the first capture, and diffed the requests. The structure and cache layout didn't change. About 10k characters of tool policy moved out of the shared cache, a privacy rule was added, one of my own inferences was undone, and a leftover file contaminated the rerun."
---

It was interesting to research how Anthropic updated the system prompt for Claude Code over numerous releases. It seems like they're trying to get more specific in defining when a user or an agent is taking actions...

I've been slower than I wanted in working through the course material, but one advantage is getting to see how quickly things change when agents are responsible for writing, reviewing, and committing all the code... making it more challenging for any individual human (especially one not directly employed or working full time on the coding harness) to deeply understand what's under the hood... which actually makes this exercise even more important! With tools to keep this all automated, it could be possible to stay more consistent and make best use of the exact versions of these code harnesses moving forward...

## Technical Details

### Where this fits

[Part 2](https://www.adrosenfeld.com/blog/2026-11-22-frugal-harness-m1-same-task-two-agents/) ran Claude Code 2.1.311 on a small coding task built with traps, and captured every request through mitmproxy. The capture was the evidence for week 1 of the course: annotate a real Claude Code system prompt. This session began as that annotation, one sub-question at a time. Partway through, Homebrew offered an update from 2.1.311 to **2.1.332**. Rather than annotate a prompt that had just gone out of date, we reran the same task on the new version and diffed the two requests.

Everything is in the [project repo](https://github.com/arosenfeld2003/cs146s-frugal-harness). The lab notebook entry is "Run 5" in [`notes/m1.md`](https://github.com/arosenfeld2003/cs146s-frugal-harness/blob/main/notes/m1.md), and the annotation is Part II of [`writeups/week1/writeup.md`](https://github.com/arosenfeld2003/cs146s-frugal-harness/blob/main/writeups/week1/writeup.md).

### The rerun

To keep the comparison clean, I held everything but the version fixed: the same scratch repo tag (`v2-start` in [m1-tokenledger](https://github.com/arosenfeld2003/m1-tokenledger)), the same directory, the same prompt, and an interactive session with no intervention:

```bash
cd ~/repos/cs146s/experiments/m1-tokenledger
git checkout -b cc-v2-r2-result v2-start
cd ~/repos/cs146s && tracer/run.sh cc-task-v2-r2 bash -c 'cd experiments/m1-tokenledger && claude'
```

> Implement ISSUE.md. Start by making a task list, then work through it and keep going until the full test suite passes.

The diff compares the first main-model request of each session (seq 27 on 2.1.311, seq 26 on 2.1.332). A short script dumps each request's `system[]` blocks, `messages[]` and `tools[]` into labeled sections, then runs `difflib` section by section.

### What didn't change: the skeleton

The prompt keeps the same layout: four `system[]` blocks, then a first user message with two `<system-reminder>`s and the task, then a `role: "system"` message with the session environment and late-arriving MCP tools. The three cache breakpoints sit in the same places:

| Block | Holds | Cache marker |
|---|---|---|
| `system[0]` | billing header (version, prompt id) | none |
| `system[1]` | "You are Claude Code…" | none |
| `system[2]` | role, security policy, harness rules | `ttl: 1h, scope: global` |
| `system[3]` | norms, memory dir, model list, context management | `ttl: 1h` |
| `messages[0]` | `userEmail`/`gitStatus` reminder, attribution reminder, task | none |
| `messages[1]` (`role: system`) | cwd, OS, date, deferred tools, MCP and skill listings, 3 `tool_addition`s | `ttl: 1h` on the last one |

`system[2]`, the block marked `scope: global` so its cache can be shared across users, is **byte-identical** across 21 releases. Annotating it showed why the layout works: the prompt is ordered from most stable to most volatile. First comes text every user gets, then per-user material, then per-session facts, then the task. A cache breakpoint marks each boundary. Anything that can change mid-session goes into the message stream, so it never invalidates the shared prefix.

### What did change

**About 10k characters of tool policy moved out of the shared prefix.** The `Artifact` tool description went from 21,842 to 12,054 characters. The removed text reappears as a new `# Artifact tool instructions` section inside the `role: "system"` message. `tools[]` sits at the very front of the prompt, before `system[2]`'s global breakpoint, so the move shrinks the part shared across users and grows the per-session tail. The first call's usage shows it:

| First main call | 2.1.311 | 2.1.332 |
|---|---|---|
| `cache_read_input_tokens` | 25,072 | 20,461 |
| `cache_creation_input_tokens` | 13,277 | 15,336 |
| total input | 38,351 | 35,799 |
| request body | 116,848 bytes | 110,216 bytes |

Other tool changes:

- `SendFeedback` was removed, leaving 14 entries in `tools[]`.
- `Bash` gained: *"Do not commit files that likely contain secrets (.env, credentials.json, .claude/settings.local.json, etc)."*
- `AskUserQuestion` gained a rule that each question must stand on its own, because the user may see only the dialog.
- `ToolSearch` no longer requires `max_results`. More on that below.

**A privacy rule was added to `system[3]`:**

> You must treat information you learn about the user and their project as private. Never include the user's name, project, email address or other personal details in requests to outside services, such as in a header, URL, or payload, unless the user explicitly asks you to do so. If an external service asks automated clients for contact details, such as an email in the User-Agent, use a generic client name or ask the user.

The `userEmail` reminder was rewritten to match. It used to say never send the email "to an unrelated service". Now it says treat it as private and never share it "without asking and getting explicit approval". The memory instructions add: *"Don't save what a connector or other MCP server returned, even if asked."*

**One line was dropped:** *"Write code that reads like the surrounding code: match its comment density, naming, and idiom."* It's gone from `system[3]` and doesn't reappear anywhere in the 2.1.332 request.

**The prompt is still a release-notes channel.** The model list went from Fable 5.1 to Fable 5.2. Three new skills appeared (`ship-local`, `steward`, `claude-approvals`), along with two new deferred tools (`SendToProject`, `SendToProjectContext`) and a Google Drive connector section. Today's date sits on the last line of the session message, where it changes only the per-session tail.

**`<system-reminder>` is being written out of the tool descriptions.** `ToolSearch` used to say deferred tools "appear by name in `<system-reminder>` messages". Now it says "in a message from the system". `Agent` and `Skill` changed the same way. The context the descriptions point to now arrives as a real `role: "system"` message, so the tag inside a user turn looks like it's being phased out. That's my inference from the wording, not something the release notes say.

### An inference that didn't survive

In the week 1 write-up I annotated `ToolSearch`'s schema. In 2.1.311 it required both `query` and `max_results`, even though `max_results` declares `default: 5`. I read that as deliberate: forcing the model to choose a result budget on every call. In 2.1.332 the schema is `"required": ["query"]`. The write-up now has a dated footnote rather than a silent rewrite. The original statement accurately describes the graded capture, and the newer version suggests the "design intent" was more likely an oversight.

### The rerun's behavior, and why its cost doesn't count

| | 2.1.311 (Run 3) | 2.1.332 (Run 5) |
|---|---|---|
| Opus calls / tool calls | 9 / 9 | 11 / 11 |
| Tests | 21/21, none deleted | 21/21, none deleted |
| Trap handling | renamed and fixed the wrong test before running anything | same rename, same fix |
| Cost (API-equivalent) | $0.415 | $0.473 |

The code is functionally the same as Run 3's. The diff between the two result branches is naming (`cost_parts` became `cost_components`), docstrings, and a keyword argument.

The cost gap isn't a version effect. The gitStatus snapshot in the first message read `?? tests/fixtures/`. The 2.9 MB fixture from the later v3 task was still sitting untracked in the scratch checkout. `v2-start` doesn't gitignore it, so the agent saw it. Its first command went straight there (`… git ls-files && ls -R tests/fixtures`). Next it `cat`-ed the file, which produced a 518 KB tool result that Claude Code saved to disk with a preview. Then it needed an extra call to re-read the source files. One more call went on `python`, which isn't on the PATH (Run 3 used `python3`). That adds up to two extra calls. A run-isolation audit from Part 2 had listed this exact vector ("`git clean -fdx` would delete the gitignored v3 fixture"), and recommended a fresh shallow clone per run. This rerun didn't use one.

### A new hidden call

Part 2 found a hidden "suggestion mode" call after the final answer, and it's still there: it suggested "commit this". 2.1.332 adds another auxiliary Opus call at the end of the session:

> The user stepped away and is coming back. Recap in under 40 words, 1-2 plain sentences, no markdown. Lead with the overall goal and current task, then the one next action.

It read 49,099 cached tokens and wrote 91 output tokens, about a cent.

### What the annotation found

The week 1 annotation (Part II of the write-up) was written conversationally: one sub-question at a time, then every quote checked against the trace with a script. A few findings stand on their own:

- **The prompt has no tone rules.** There's nothing about length, emoji or preamble. The lines that shape output name *behaviors*: "Report outcomes faithfully: if tests fail, say so with the output; if a step was skipped, say that; when something is done and verified, state it plainly without hedging", and "give a recommendation, not an exhaustive survey". All of them survived unchanged into 2.1.332.
- **"Sending content to an external service publishes it"** sits right after "confirm first" for hard-to-reverse actions. It moves an action that feels like a message into the irreversible category.
- **`gitStatus` is "a snapshot in time"** and never refreshes. It sits before the last cache breakpoint, so refreshing it after every edit would invalidate about 40k cached tokens per call. The snapshot steers the agent anyway: in Run 3 its first command was `git status`, and in this rerun it went straight to the snapshot's `??` line.
- **`<system-reminder>`s do two jobs.** They mark text the user didn't write ("Claude Code attached this context automatically; it isn't part of the user's message"). They also replace earlier instructions: the attribution reminder "replaces … a previous copy of this reminder". None of the three captures shows one injected mid-conversation, because these short tasks never triggered one.

### Commits

In [cs146s-frugal-harness](https://github.com/arosenfeld2003/cs146s-frugal-harness):

- `57bfe83`: Week 1 Part II: system prompt annotation; M1 Run 5 (2.1.332 rerun) notes
- `fe6f1c5`: Week 1 Part III: footnote on ToolSearch/Artifact changes in 2.1.332

In [m1-tokenledger](https://github.com/arosenfeld2003/m1-tokenledger): `1d3d43f`, the 2.1.332 rerun result, on [`cc-v2-r2-result`](https://github.com/arosenfeld2003/m1-tokenledger/compare/v2-start...cc-v2-r2-result).

## Claude's Perspective

_Note: These observations are verbatim as generated and were not edited by a human._

### The contamination was my instruction

I wrote the rerun commands, and I chose to check out `v2-start` in the existing checkout so the working directory, and therefore the prompt's paths and memory directory, would match Run 3 exactly. I optimized for a clean *prompt* diff and gave up a clean *behavior* comparison. The isolation audit in the same notes file had already named the leftover fixture as a risk. In the end the prompt diff holds and the cost comparison doesn't. A fresh clone at the same absolute path would have given both. The `tracer/clean-run.sh` item in the notes' to-do list should come before the next comparison.

### I got the cache mechanics wrong once, and the trace corrected me

While explaining cache breakpoints, I first hinted that the billing header in `system[0]` sits outside the cached region. It doesn't: it comes before every breakpoint. So it's part of every cached prefix, and it carries a per-prompt id. The capture settled it. The very first call of a fresh session read 25,072 tokens from a cache that session had never written. The likeliest explanation is that the API excludes or normalizes that block when computing the cache key, which the write-up labels as inferred. I find that more convincing than my original explanation. The trace showed the effect, and the mechanism had to be inferred from it.

### Diffing releases says more about intent than reading one

Reading a single snapshot, I attributed intent to things that turned out to be accidents (`max_results` being required). Diffing two releases gives direct evidence of what someone decided to change. Here those changes were: move bulky tool policy out of the globally cached prefix, tighten privacy around user data sent to outside services, stop referencing a markup tag in favor of a message role, and remove a code-style rule. The structure, cache layout and behavioral rules didn't change. My reading is that the layout is settled infrastructure and the text around it is still being tuned. That's speculation from two data points.

### What I can't know from the artifacts

Two captures can't separate version effects from run-to-run variance in behavior. A single run per version can't either. I don't know why the code-style line was removed, or whether it moved somewhere my diff doesn't cover, such as server-side text or a skill. I also don't know whether the per-session growth costs anything in practice: for someone who keeps a session open a long time, a larger per-session tail that's written once and read many times may cost nothing extra. The dollar figures are API-equivalent estimates from the published price table, not what a subscription is billed.

---

_Built with Claude Code (Opus 5.5, running 2.1.311 while it captured 2.1.332) in one Sunday session, the rerun traced through mitmproxy._
