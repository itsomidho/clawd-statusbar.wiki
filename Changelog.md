Every release of clawd-statusbar, newest first, as published on [GitHub](https://github.com/itsomidho/clawd-statusbar/releases).

## v1.10.0 · 2026-10-29

- When nothing has come back from the API for 15 seconds, as while Claude Code retries an API error, Clawd stops cooking: he stands still with the pan off the heat and the word beside him says "no reply", in yellow, until the reply starts or the turn ends.
- Only the reply itself counts as a sign of life (text, thinking, tool calls, a tool starting or ending), not the engine's retry markers.

## v1.9.0 · 2026-10-28

- The folder shortens first (~/…/project, then project) and a long branch is cut with … instead of being dropped.
- The branch shows as a chip; the bar uses the clawd family colours and frame.
- A plugin icon, and a workflow that tags and releases each version bump on main.

## v1.2.0 · 2026-10-28

- **Clawd stays busy while background agents run**, and the egg is served once the turn and every agent are done.
- While busy he acts out what Claude is doing (thinking, reading, editing, running a command, browsing, delegating, asking), with a caption naming it.

## v1.1.1 · 2026-10-28

- A running pipeline shows as ◔, one cell wide, instead of the ⏳ emoji, which could push the last character off a nearly full line.

## v1.1.0 · 2026-10-28

- **Removed the local-site check**: the bar is about Claude, the project and git; the dev-server ping, its setting, warning and curl requirement are gone.

## v1.0.0 · 2026-10-28

- **First release**: a framed status bar under Claude Code's prompt with the model, context, usage limits and reset times, and the project's branch, changes, unpushed commits, stashes, worktree and MR/PR pipeline, each shown only when it applies. Clawd fries an egg through each turn.

## v1.8.3 · 2026-10-19

- **The bar comes back after /clear**: a /clear starts a new session with empty state, and the refresh skipped figures that hadn't changed, so the bar could stay empty until something did. It now redraws right after a /clear.

## v1.8.2 · 2026-10-18

- **Equal margins on both sides of the frame**: the row under the prompt already stops short of the right edge, so the extra right margin left the frame lopsided. Both sides now match.

## v1.8.1 · 2026-10-18

- **The frame spans the whole footer while a pane is docked**: with a side pane open, the frame was sized to the conversation's column and stopped short, leaving a blank space under the pane. It now stretches across the row; the text inside is still sized as before.

## v1.8.0 · 2026-10-12

- **Works without jq**: the model, CTX, 5h and 7d limits showed nothing on a machine without `jq`. The plugin now passes those fields to the status line itself.
- **Installs missing tools**: on a session's start, any of `jq`, `gh` and `glab` that are missing are downloaded from each project's latest release, checked against its SHA-256 sums, into `~/.local/share/clawd-statusbar/bin` (no sudo). A toast says what was installed. Run `gh auth login` / `glab auth login` once for the PR/MR and pipeline status.

## v1.7.2 · 2026-10-12

The README GIF now shows Clawd blinking while Claude works (added in 1.7.1). No code changes.

## v1.7.1 · 2026-10-12

Clawd now blinks while Claude works too, not only between turns: every few seconds, his fingers still taking turns and the steam still rising.

Update with `/plugin update`.

## v1.7.0 · 2026-10-12

![Clawd in the status bar through one turn](https://raw.githubusercontent.com/itsomidho/clawd-statusbar/v1.7.0/docs/clawd.gif)

## Fingers on both hands, steam and a hot pan

```
▗ █▜██▛█   ~°~      █▜██▛█ ▖ °~°
 ▀██████▀  \o/      ▀██████▀  \o/
```

- **Fingers:** Clawd has a finger above each hand. While Claude works they take turns popping up; his arms and eyes stay still.
- **Steam and heat:** while the egg cooks, the pan glows red-hot and steam rises off it (`~ ~`, `~°~`, ` ~ `, `°~°`). When the turn ends the pan comes off the heat and he shows the ✓, or an x if the turn was cut short.
- **What Claude is doing** now shows only in the word beside him, in its colour (`thinking`, `reading`, `editing`, `running`, `browsing`, `spawning`, `waiting`, `asking`), with the tool or the agent count under it. The symbols that used to sit over the pan made way for the steam.

## Update

```
/plugin update
```

## v1.6.0 · 2026-10-12

![Clawd in the status bar through one turn](https://raw.githubusercontent.com/itsomidho/clawd-statusbar/v1.6.0/docs/clawd.gif)

## Clawd without legs, raising a finger

```
 █▜██▛█ ▖ >_
▀██████▀  \o/
```

- **Two rows again:** Clawd is the welcome screen's figure without his legs (a flat body with two eyes and his arms out), so the bar is back to its normal height.
- **Simple:** while Claude works, all he does is raise a finger just above the tip of his right hand and put it down again. What Claude is doing still shows over the pan (`≡` reading, `>_` running, `◐` browsing, `◜×1` waiting on agents, `!` asking, `~·~` sizzling) and in the caption beside him.
- Between turns he blinks; when a turn ends he stands by the egg with a ✓, or an x if it was cut short.

## Update

```
/plugin update
```

## v1.5.0 · 2026-10-12

![Clawd in the status bar through one turn](https://raw.githubusercontent.com/itsomidho/clawd-statusbar/v1.5.0/docs/clawd.gif)

## Clawd, as on the welcome screen

Clawd is now the creature from Claude Code's welcome screen, pixel for pixel: a flat orange body with two eyes, arms out to the sides and four legs.

```
 █▜███▜▌
▀██████▛▘
 ▘▘   ▘▘  \_/
```

He takes **three rows**, so the bar under the prompt is one row taller. The pan sits at his feet.

| Moment | Clawd |
| --- | --- |
| idle | stands and blinks |
| a turn starts | goes wide-eyed and raises an arm as the egg drops from above into the pan |
| Claude works | swaps arms flipping the egg as it fries, and the yolk sets as the turn runs long |
| thinking | glances left and right as thought dots rise |
| reading, browsing | an arm up by the recipe `≡` or a globe `◐` |
| running a command | scuttles on the spot by `>_` |
| waiting on agents | glances about and taps his feet by a spinner and the count |
| asking you | both arms up, eyes wide |
| done | holds up the egg with ✓ |
| cut short | looks down at an x |

## Update

```
/plugin update
```

## v1.4.1 · 2026-10-12

## Lighter, and never holds Claude up

Measured in a real interactive session, before and after:

| | 1.4.0 | 1.4.1 |
| --- | --- | --- |
| Status script, per run (every 5 s) | 34 processes, ~250 ms, 265 ms CPU | **6 processes, ~65 ms, 73 ms CPU** |
| Drawing Clawd while Claude works | 6.9 redraws/s, ~9.5% of a core | **3.3 redraws/s, ~3.6% of a core** |
| Drawing while idle | ~0.7% of a core | ~0.4% of a core |
| Turn start held by the plugin | ~430 ms | **no longer held** |
| Turn end held by the plugin | ~170 ms | **no longer held** |
| Session start held by the status script | ~1 s | **no longer held** |

- **Status script:** reads every session field with one `jq` instead of eight, and gets git's branch, sync, changes and stash from one `git status --porcelain=v2` instead of six git calls. Memory, time and the cache key now use bash built-ins. Its output is the same as before, checked across repos, layouts and git states (detached HEAD, worktree, stash, rebase, empty repo).
- **Hooks:** session start, turn start and turn end set off the plugin's work in the background and let Claude go on.
- **Drawing:** Clawd's animations step together on a 300 ms beat, and a frame that would look the same isn't drawn. The bar also skips a refresh whose figures didn't change, and each redraw reads its state in one go.

One small change: a token count exactly halfway between tenths of a million now rounds up (1,250,000 shows as `1.3M`, was `1.2M`).

## Update

```
/plugin update
```

## v1.4.0 · 2026-10-12

![Clawd in the status bar through one turn](https://raw.githubusercontent.com/itsomidho/clawd-statusbar/v1.4.0/docs/clawd.gif)

## Clawd gets a cat face

His face is drawn on his orange body, with paws that rise beside it and two stubby legs:

```
  •ω•          \ >ω<          •ω• /
▀▜▀▀▀▛▀         ▀▜▀▛▀▀       ▀▜▀▀▀▛
idle         running        reading
```

| Moment | His face | His paws and legs |
| --- | --- | --- |
| idle | `•ω•`, blinks `-ω-` | paws down |
| egg drops in | `•o•` (surprised) | right paw up |
| thinking | `·ω·` | thought dots rise |
| reading, browsing | `•ω•` | right paw up, holding `≡` or `◐` |
| editing | `•ω•` | paws swap as he flips the egg |
| running a command | `>ω<` | left paw up, legs running |
| waiting on agents | glances left and right | foot tapping |
| asking you | `•o•` | both paws up |
| done | `^ω^` | holds up the egg with a ✓ |
| cut short | `;ω;` | shows an x |

He's 7 cells wide (11 with the pan, down from 13 in 1.2), so the caption beside him still shows from 84 columns.

## Update

```
/plugin update
```

## v1.3.0 · 2026-10-12

![Clawd in the status bar through one turn](https://raw.githubusercontent.com/itsomidho/clawd-statusbar/v1.3.0/docs/clawd.gif)

## A smaller Clawd, with arms and legs

```
 ▛█▜        ▗▛█▜▖
▀▛▀▜▀      ▝▛▀▜▘
```

He's 5 cells wide instead of 9 (the mascot and pan now take 9 columns, not 13), and still two rows tall:

- **Right arm up:** holding the recipe (reading), the globe (browsing), his chin (thinking), the cracked egg and the served one.
- **Left arm up, legs running:** running a command.
- **Both arms up:** asking you something.
- **Arms swapping:** flipping the egg (editing and other tools).
- **Foot tapping:** waiting on background agents.

## The caption shows on narrower terminals

The words beside him ("reading / Grep", "waiting / 1 agent") now show from **84 columns** (was 96) and take 8 cells (was 10). The Agent tool's word is now "spawning".

## Also

The README GIF is redrawn at 91 columns with the new Clawd.

## Update

```
/plugin update
```

## v1.2.1 · 2026-10-12

![Clawd in the status bar through one turn](https://raw.githubusercontent.com/itsomidho/clawd-statusbar/v1.2.1/docs/clawd.gif)

## Clawd keeps working while background agents run

Clawd used to follow only the prompt's "working" state, so when an agent was sent to the background he served the egg and went idle while the agent was still working. He now counts the session's running agents, keeps cooking while any of them runs, and serves the egg only once the main turn and every agent are done.

## Clawd acts out what Claude is doing

| Doing | Clawd |
| --- | --- |
| thinking | thought dots `·` `··` `···` rise from the pan |
| reading (Read, Grep, Glob, ...) | reads the recipe `≡` |
| editing (Edit, Write, ...) and any other tool | flips the egg as it sizzles |
| running (Bash) | a shell prompt `>_` with a blinking cursor |
| browsing (WebFetch, WebSearch, browser MCP tools) | a turning globe `◐` |
| delegating, or waiting on background agents | taps his feet by a spinner and the count, `◜×2` |
| asking you (AskUserQuestion, plan approval) | both arms up with a `!` |

On terminals 96 columns or wider, a caption on his left names the activity, with the tool or the number of running agents under it.

## Also

- A new README GIF showing a whole turn, including the wait on a background agent.
- Background Bash commands (`run_in_background`) don't keep him busy yet: the engine gives no signal for when they finish.

## Update

```
/plugin update
```

Or install it fresh: `/plugin install clawd-statusbar --marketplace itsomidho/clawd-statusbar`
