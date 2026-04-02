# Sample Output

What `/skills-finder` produces after a day of Claude Code usage.

---

## Skill Candidates (2026-04-14)

### 1. deploy-hetzner (confidence: high)

**Pattern observed**: across 3 sessions, the same sequence was issued: `rsync` local code to Hetzner, `docker compose down && build && up -d`, then `docker compose logs --tail 15` to verify.

**Sessions**: `essays-podcast`, `booking-agent`, `urgent-notifier` (3 occurrences)

**What it would do**: wrap the deploy-verify cycle into `/deploy-hetzner [project]`, using project-to-server mappings from a config file.

**Trigger phrase**: "deploy", "push to hetzner", "restart the bot"

**Estimated complexity**: simple

---

### 2. pr-feedback-triage (confidence: medium)

**Pattern observed**: 2 sessions ended with copy-pasted PR review comments from GitHub, followed by a sequence of file edits addressing each comment, then a follow-up commit.

**Sessions**: `intelligent-memory`, `ap-signals` (2 occurrences)

**What it would do**: read PR review comments via `gh api`, map each to local files, propose fixes per comment, commit with a reference to the comment ID.

**Trigger phrase**: "address PR feedback", "respond to review"

**Estimated complexity**: moderate

---

### 3. fabricate-test-data (confidence: medium)

**Pattern observed**: in 2 sessions, user asked Claude to "make up 10 plausible examples of X" for seeding tests, with specific constraints (length, diversity, realistic distributions).

**Sessions**: `intelligent-memory`, `dbt-agent` (2 occurrences)

**What it would do**: generate synthetic test records given a schema and a count, with constraints for distribution realism and deterministic seeding.

**Trigger phrase**: "generate test data", "fabricate examples"

**Estimated complexity**: moderate

---

_3 candidates surfaced. 1 high-confidence candidate exceeds the auto-propose threshold. See `/skills-finder --build 1` to scaffold it immediately._
