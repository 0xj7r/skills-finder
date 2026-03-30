# Skills Finder

A Claude Code skill that reads your own session history to surface workflows worth automating.

## What it does

Scans `~/.claude/history.jsonl` (Claude Code's log of your sessions), clusters repeated patterns from today's activity, and produces a ranked list of skill candidates: suggested name, trigger phrase, estimated complexity, and which sessions the pattern appeared in.

Run on demand with `/skills-finder`, or on a schedule via launchd (default: 9PM daily, Slack DM with the top 3 candidates when confidence is high).

## Why this exists

You build workflows in Claude every day. Some of them repeat. Most of them never get packaged as skills because you forget which ones repeat. This is the observability layer: Claude watches what Claude does, and tells you what to codify.

It is a meta-skill. The value is the automation loop: pattern detection today becomes skills tomorrow, which Claude then uses, which produces more patterns, and so on.

## What it detects

- **Repeated workflows**: the same sequence of steps performed 2+ times, possibly across different projects
- **Multi-step manual processes**: tasks that needed 3+ back-and-forth messages
- **Tool/format patterns**: generating the same kind of output repeatedly (reports, emails, PR descriptions)
- **Near-miss skills**: tasks adjacent to an existing skill that could extend it

It also checks against your installed skills (`~/.claude/skills/`) and the public registry (`npx skills find`) so it only surfaces genuinely new opportunities.

## Install

Copy the skill into your user skills directory:

```bash
mkdir -p ~/.claude/skills/skills-finder
cp SKILL.md ~/.claude/skills/skills-finder/SKILL.md
```

Or install via the open skills CLI:

```bash
npx skills add 0xj7r/skills-finder -g -y
```

## Run manually

```
/skills-finder
```

Claude reads the day's history, analyzes it, and prints a ranked report. See [examples/sample-output.md](examples/sample-output.md) for what that looks like.

## Run on a schedule (macOS launchd)

Save the following to `~/Library/LaunchAgents/com.skills-finder.daily.plist`, replacing the `ProgramArguments` path with your own Claude Code CLI invocation:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.skills-finder.daily</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/claude</string>
        <string>-p</string>
        <string>/skills-finder</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key><integer>21</integer>
        <key>Minute</key><integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/tmp/skills-finder.log</string>
</dict>
</plist>
```

Load it with `launchctl load ~/Library/LaunchAgents/com.skills-finder.daily.plist`.

When it runs in scheduled mode, it only posts to Slack if there are medium or high confidence candidates. No "nothing found" spam.

## How it works

1. Read `~/.claude/history.jsonl`, filter to today (midnight to now)
2. Group messages by `sessionId` and `project`
3. Cluster for: repeated sequences, multi-step manual processes, repeated output formats, near-miss skills
4. Cross-reference against installed skills and the public registry
5. Score each candidate (confidence, estimated value, complexity)
6. Emit a ranked report; if scheduled, DM the top 3 when any scored medium+

The full logic lives in [SKILL.md](SKILL.md).

## License

MIT. See [LICENSE](LICENSE).
