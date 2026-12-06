---
name: launchd-agenda
description: Schedule a Claude Code session to run on this Mac at a set time with launchd, locally, with the user's skills, hooks, MCP servers and files, through the `claude-agenda` command. Use when the user says "schedule this", "run /some-skill every Monday at 9", "every night at 23:00 do X", "tomorrow at 8 run Y", "agenda", "agendar", "list the scheduled Claude jobs", "remove that schedule", or asks for a local cron for Claude. Not for cloud routines, which run on a remote machine.
version: "0.4.0"
metadata:
  author: Lucas Saldanha Werneck <lucas@2olhares.com>
  tags: [macos, launchd, schedule, cron, tmux]
---

# launchd-agenda

Schedules a launchd job, through the `claude-agenda` command, that opens an interactive Claude Code session (detached tmux) at the given times with a prompt as the first message. macOS only. The command keeps its name; the skill is `launchd-agenda`.

## Steps

1. **Find the command:** `command -v claude-agenda`. Missing: tell the user to run `${CLAUDE_PLUGIN_ROOT}/install.sh`. Never write a plist that points into the plugin cache: that path changes on every plugin update and the job would break.
2. **Read** `~/.config/claude-agenda/config.json` if it exists (label prefix, default folder, `launch_command`, yearly-jobs file; the README lists every key) and `~/.config/claude-agenda/close-self-allow` (extra tmux session names `claude-close-self` may close). They live outside the plugin and survive updates. The label prefix there is the one `add` uses; with a `launch_command` the user's launcher opens the session, not tmux.
3. **Build and dry-run:**

   ```
   claude-agenda add NAME --prefix PREFIX --prompt "TEXT" --at HH:MM \
     [--weekday mon --weekday fri] [--day 15] [--date YYYY-MM-DD] \
     [--dir /path/to/project] [--remote-control] [--load] [--force] --dry-run
   ```

   - `NAME`: short job id (letters, digits, dashes); the launchd label is `<label-prefix><NAME>`.
   - `PREFIX`: short upper-case tag for the session title (`PREFIX DD-MM`). A previous session with the same prefix is closed if idle; the run is skipped if it is still working or waiting for a permission or an answer.
   - `--prompt`: the first message, often a slash command. End it with "When done, run `claude-close-self`." so the session closes itself.
   - `--dir`: folder the session opens in (default: current folder).
   - `--date`: one-time job, next such date within 12 months (launchd has no year; a later YYYY is refused); `launchd-overdue` turns it off after the date.
   - `--remote-control`: start with Remote Control.
   - `--force`: replace an existing job with the same NAME (without it `add` refuses); only when the user wants that job changed.
   - No `--weekday`/`--day`/`--date` = every day.
4. **Show** the schedule in one line. Add `--load` (drop `--dry-run`) when the user already asked for it, otherwise ask first.
5. **Confirm** with `claude-agenda list` and `launchctl print gui/$(id -u)/<label>` (look for `state`).

## Other commands

- `claude-agenda list` - jobs with this label prefix and their times.
- `claude-agenda remove NAME` - unloads and deletes the job.
- `claude-agenda run PREFIX "PROMPT" --dir DIR --dry-run` - shows what a run would do, opens nothing (`claude-agenda PREFIX "PROMPT"` without `run` is accepted for hand-written jobs).
- `launchd-overdue --dry-run` - one-time jobs whose date has passed.

## When a job did not run

Read `~/Library/Logs/claude-agenda.log` (each run, with the reason for a skip) and `~/Library/Logs/claude-agenda.out` (launchd output), and check the job is loaded (step 5). Folders protected by macOS (Desktop, Documents, cloud drives) may need Full Disk Access for the `claude` binary, because launchd runs outside the terminal app.
