![Crew: the right model for every job](assets/crew-formation.png)

# Crew

**A Claude Code plugin that gives each kind of job the right Claude model, so your weekly usage lasts the week.**

| Job                                      | Model                                   |
| ---------------------------------------- | --------------------------------------- |
| Everyday work: building, planning, fixing | Opus 5.5 at **medium** effort           |
| Searching files, reading long logs       | Haiku 5.5 helpers                       |
| A second opinion when a job is stuck     | Fable 5.2 as the **advisor**, opt-in, only on named triggers |

The rules follow Anthropic's own advice: keep the main chat on one strong model, hand searching and log reading
to a small model, let simple code pick the model rather than another model, and switch only at a natural break.

> **Status: an experiment.** I'm running it on my own week now and will post the numbers. Feedback welcome.

## What it does

- **Off until you say so.** Installing changes nothing. `/crew takeoff` switches it on, `/crew land` puts back
  exactly what takeoff changed.
- **Touches two settings** in `~/.claude/settings.json`, `model` and Opus's effort level, plus `advisorModel` only
  if you ask for the advisor with `/crew takeoff advisor` (it costs more per call, so it is off by default).
  It writes a receipt *before* changing anything, so land can undo it precisely. If you change one of those
  settings by hand while crew is on, land leaves your change alone and tells you.
- **Adds a Haiku search helper** (`~/.claude/agents/Explore.md`, marked "made by crew"; land deletes it) and a
  read-only `log-reader` helper.
- **Rules for the advisor.** Claude calls it only when the same fix failed twice, you corrected it twice, or you type
  `/crew boost` (in a chat you're in, also once before a big multi-file job), and says in one line why. Never
  as a routine check, and never at the start of a helper or unattended ticket build.
- **Guards helpers in code, not just in words.** While crew is on, a hook adds "Do not call the advisor tool." to
  every helper's prompt, and turns away a search-only job sent to the general-purpose helper (which runs on your
  main model), pointing Claude to the Haiku helpers instead.
- **Notices loops.** When the same test or build command fails twice in a row with the same error (also when its output is filtered through `grep`, `head` or `tail`), a hook tells
  Claude once to stop, say what it tried, and change approach or ask the advisor, instead of a third blind try.
- **A receipt that survives a wrong-order uninstall.** Takeoff also saves a copy of its receipt, with plain undo
  steps, at `~/.claude/crew-receipt.json`. Land uses it if crew's own data folder is gone, then deletes it.
- **Never switches models by itself.** When a job stays stuck, `/crew boost` suggests a fresh chat on Fable; you
  decide.
- **Shows where your week goes.** `/crew pace` gives one line on how your week compares with a normal week by this
  day. `/crew log` opens a page with a bar per day, split by model, plus dots for advisor calls, boosts and handoffs.
  The landing report at `/crew land` also says who picked Fable: you in a main chat, a helper started on Fable,
  or the advisor.
  It reads your saved chats on your own machine and makes no AI calls.

## Install

In Claude Code:

```text
/plugin marketplace add petertrawka/claude-crew
/plugin install crew@crew
```

Start a new chat, then:

```text
/crew takeoff
```

…and start one more new chat (open chats keep their old model and effort).

**Your weekly reset.** `/crew pace` assumes the usage week resets on Thursday at 03:00 local time. If yours is
different, add this to the `env` block of `~/.claude/settings.json` (three-letter day + hour, 24-hour clock):

```json
"env": { "CREW_WEEK_START": "mon09" }
```

## Commands

```text
/crew takeoff    switch on (then start a new chat)
/crew takeoff advisor   same, plus Fable as the advisor (costs more per call)
/crew land       switch off and put everything back (then start a new chat)
/crew            is it on? what are my settings?
/crew boost      this job is stuck: ask the advisor
/crew pace       how is my week going?
/crew log        the flight log page
/crew keep DIR   also save landing reports and the flight log in DIR
```

## Remove it

Land first, then remove:

```text
/crew land
/plugin marketplace remove crew
```

## Undo by hand

If crew is ever uninstalled while still on, `/crew takeoff` printed the old values. Put them back in
`~/.claude/settings.json`: `model`, `advisorModel` and `modelSettings` → `claude-opus-5-5` → `effortLevel`.
Then delete `~/.claude/agents/Explore.md` if its second line says "made by crew".
The same steps are listed under `undo_by_hand` in `~/.claude/crew-receipt.json`; delete that file when done.

## Requirements

- Claude Code with access to Opus 5.5 and Haiku 5.5; Fable 5.2 only if you opt in to the advisor
- Python 3 (standard library only)
- macOS or Linux (`/crew log` opens the page with macOS `open`; Windows is untested)

## Tests

```text
python3 -m pytest -q tests
```

## Licence

MIT
