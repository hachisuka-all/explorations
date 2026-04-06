# Builder Report Card — Prompt

Copy everything below the line into a Claude Code session at the root of any active project.

---

```
Analyze my working style and produce a Builder Report Card. This is a data-driven
evaluation — not a compliment. Grade like a tough but fair engineering manager doing
a performance review. Follow the steps exactly.

## Step 0: Discover ALL Repos

IMPORTANT: Do NOT limit analysis to the current directory. The builder's work
may span multiple repositories. You MUST discover and analyze ALL of them.

### 0a. Find local repos

Scan common development directories for git repos the user has committed to.
Run ALL of these — they cover different conventions:

```bash
# Find git repos in common locations (adjust paths if user says they're elsewhere)
for dir in ~/Development ~/dev ~/projects ~/repos ~/code ~/src ~/workspace ~/github ~/work; do
  if [ -d "$dir" ]; then
    find "$dir" -maxdepth 3 -name ".git" -type d 2>/dev/null | sed 's/\/.git$//'
  fi
done

# Also check home directory for standalone repos
find ~ -maxdepth 2 -name ".git" -type d 2>/dev/null | sed 's/\/.git$//'
```

### 0b. Filter to repos with user's commits

For each repo found, check if the user has commits in the last 12 months:

```bash
# Get the user's git identity
git config user.email
git config user.name

# For each discovered repo, check for user's commits
# (run this for each repo path found above)
git -C <repo_path> log --oneline --author="<user_email_or_name>" --since="12 months ago" 2>/dev/null | head -1
```

Keep only repos where the user has at least 1 commit in the last 12 months.

### 0c. Check GitHub for additional repos

If `gh` CLI is available and authenticated:

```bash
# List user's repos with recent pushes
gh repo list --limit 50 --json name,pushedAt,isPrivate \
  --jq '.[] | select(.pushedAt > "2025-01-01") | "\(.name) (private=\(.isPrivate))"'

# Also check orgs the user belongs to
gh api user/orgs --jq '.[].login' 2>/dev/null
# For each org:
gh repo list <org> --limit 50 --json name,pushedAt \
  --jq '.[] | select(.pushedAt > "2025-01-01") | .name'
```

### 0d. Present the repo list for confirmation

Before proceeding, show the user the full list of discovered repos:
"I found [N] repos with your commits in the last 12 months: [list].
Should I analyze all of them, or focus on specific ones?"

If the user says "all" or doesn't respond, analyze all of them.
If the user specifies a subset, use that subset.

### 0e. Summary table

Create a table of repos to analyze:

| Repo | Path | Commits (12mo) | Primary language | Has CLAUDE.md |
|------|------|----------------|-----------------|---------------|

This table will be referenced throughout the analysis.

## Step 1: Gather Data (ACROSS ALL REPOS)

Run these commands for EACH repo discovered in Step 0. Aggregate the results
into combined totals AND per-repo breakdowns. The grade is based on the
COMBINED picture, but per-repo breakdowns reveal patterns (e.g., strong
testing in one repo, zero tests in another).

For each repo, run:

```bash
REPO_PATH="<path>"

# Total commits and active days
git -C "$REPO_PATH" log --oneline --no-merges --author="$(git config user.email)" --since="12 months ago" | wc -l
git -C "$REPO_PATH" log --oneline --no-merges --author="$(git config user.email)" --since="12 months ago" --format="%ad" --date=short | sort -u | wc -l

# Monthly velocity
git -C "$REPO_PATH" log --oneline --no-merges --author="$(git config user.email)" --since="12 months ago" --format="%ad" --date=format:"%Y-%m" | sort | uniq -c

# Commit type ratio (feat, fix, refactor, docs, chore, test)
git -C "$REPO_PATH" log --oneline --no-merges --author="$(git config user.email)" --since="12 months ago" --format="%s" | sed 's/(.*//' | sed 's/:.*//' | sort | uniq -c | sort -rn

# Commit hour distribution
git -C "$REPO_PATH" log --oneline --no-merges --author="$(git config user.email)" --since="12 months ago" --format="%aI" | awk -F'T' '{print $2}' | awk -F':' '{print $1}' | sort | uniq -c | sort -rn

# Day of week distribution (1=Mon, 7=Sun)
git -C "$REPO_PATH" log --oneline --no-merges --author="$(git config user.email)" --since="12 months ago" --format="%ad" --date=format:"%u" | sort | uniq -c | sort -k2n

# Biggest single days
git -C "$REPO_PATH" log --oneline --no-merges --author="$(git config user.email)" --since="12 months ago" --format="%ad" --date=short | sort | uniq -c | sort -rn | head -5

# Branch count
git -C "$REPO_PATH" branch -a | wc -l

# Feature branches
git -C "$REPO_PATH" branch -a | grep -i "feature\|fix\|feat" | wc -l

# Test commit ratio
git -C "$REPO_PATH" log --oneline --no-merges --author="$(git config user.email)" --since="12 months ago" --format="%s" | grep -i "^test" | wc -l

# Co-authored / AI-assisted commits
git -C "$REPO_PATH" log --no-merges --author="$(git config user.email)" --since="12 months ago" | grep -i "Co-Authored-By\|Generated with\|claude\|copilot\|cursor" | wc -l
```

After running on all repos, aggregate:
- **Combined totals** (total commits across all repos, combined feat:fix ratio, etc.)
- **Per-repo breakdown** (which repos have the most commits, which have tests, etc.)
- **Cross-repo patterns** (consistent commit style? Same hours? Same gaps?)

Also gather FROM EACH REPO:
- Read CLAUDE.md, AGENTS.md, CONTINUITY.md, .cursorrules if they exist
- Read any architecture docs, design docs, or ADRs
- Count major directories/modules/domains
- Check for hooks, CI/CD, health checks, guards, or automation scripts
- Search episodic memory / conversation history for working style patterns,
  corrections the user made, and praised approaches
- Check for test coverage, pre-commit hooks, and quality gates
- Look for known issues that have persisted unresolved (TS errors, TODO
  comments, skipped tests, disabled linters)
- Check file sizes for organizational debt (any file over 500 lines? 1000? 5000?)
- Count how many test files exist vs how many source files exist

If a repo is on GitHub but not cloned locally, use `gh api` to gather what
you can (commit counts, language breakdown, PR activity) without cloning.

### Token spending data (for Criterion 5)

Gather token efficiency data from available sources:

```bash
# Clauditor calibration data (if installed)
cat ~/.clauditor/calibration.json 2>/dev/null

# Clauditor activity log
wc -l ~/.clauditor/activity.log 2>/dev/null

# Session file counts and sizes
find ~/.claude/projects/ -name "*.jsonl" -type f 2>/dev/null | wc -l
find ~/.claude/projects/ -name "*.jsonl" -type f -mtime -30 2>/dev/null | wc -l
find ~/.claude/projects/ -name "*.jsonl" -type f -mtime -30 2>/dev/null -exec ls -la {} \; | \
  awk '{total += $5; count++} END {print count " files, avg " total/count/1024 " KB"}'

# Sessions per project (last 30 days)
find ~/.claude/projects/ -name "*.jsonl" -mtime -30 -type f 2>/dev/null | \
  awk -F'/' '{print $(NF-1)}' | sort | uniq -c | sort -rn | head -15

# Current billing window (if clauditor Rust version installed)
clauditor 2>/dev/null
```

From the calibration data, compute:
- Avg waste factor across all session profiles
- Session length distribution (short/medium/long/mega)
- % of total tokens consumed by mega sessions (>100 turns)
- Estimated cost per commit (total tokens / total commits * $5/Mtok blended)
- Whether the waste is concentrated (a few bad sessions) or spread (systemic)

If no token data is available, note it as "N/A — install clauditor for token
analysis" and skip Criterion 5 grading. The other 4 criteria still produce
a valid report card.

## Step 2: Grade on Five Criteria

Use these rubrics. Be strict. Straight A's should be extremely rare — almost
every builder has at least one B-range grade. If you're giving all A's, you're
not looking hard enough.

### Criterion 1: Leverage Engineering
Building infrastructure that multiplies output — hooks, guards, automation,
self-healing systems, and tooling that prevents classes of problems permanently.

CRITICAL DISTINCTION: Reactive leverage (building a guard AFTER something broke)
is good but not great. Proactive leverage (designing prevention before the first
failure) is what separates A from A+. Most leverage engineering is reactive.
Grade accordingly.

| Grade | Threshold |
|-------|-----------|
| A+    | 5+ PROACTIVE systemic solutions designed before failures occurred. Evidence of prevention-first thinking. Automation runs without human intervention and has been stable for months. Extremely rare. |
| A     | 5+ systemic solutions, but mostly reactive (built after something broke). Still impressive — the builder converts every failure into a permanent guard. |B
| A-    | 3-4 systemic solutions. Most recurring problems have infrastructure around them. Some manual processes remain that should be automated but aren't. |
| B+    | 2-3 systemic solutions. The builder recognizes the pattern but doesn't always follow through. Has CI/CD and some hooks but gaps remain. |
| B     | Has basic CI/CD and linting. 1-2 custom automations. Fixes most bugs individually. |
| B-    | Minimal automation. Manual processes dominate. Has seen the same bug twice. |
| C+    | Aware that automation exists but hasn't invested in it. |
| C     | No evidence of leverage thinking. Every problem is solved ad hoc. |

### Criterion 2: System Thinking
Designing connected architectures across the full stack — domain boundaries,
integration layers, data flow, and feedback loops. Not just "can write frontend
and backend" but "designs systems where the parts reinforce each other."

CRITICAL DISTINCTION: Designing many domains is not the same as designing them
WELL. If core files are oversized (500+ lines), if pre-existing errors persist
for months, if boundaries leak (one module reaching into another's internals),
the architecture is aspirational, not realized. Grade what's realized, not
what's planned. An experienced engineer at L6 would not ship 16 domains while
leaving a 300KB god-file untouched.

| Grade | Threshold |
|-------|-----------|
| A+    | 5+ interconnected domains with CLEAN boundaries (no god-files, no cross-domain imports that bypass interfaces). Feedback loops that measurably improve the system. Architecture docs that precede implementation AND are kept current. No persistent type errors or disabled linters. |
| A     | 5+ domains with mostly clean boundaries. Architecture is intentional. Minor organizational debt exists but is contained (not growing). Feedback loops exist. |
| A-    | 3-5 domains with clear intent but soft boundaries. Some organizational debt (oversized files, persistent errors). Architecture grew faster than cleanup could follow. The builder KNOWS where the debt is. |
| B+    | Has a frontend and backend with clear separation. Some domain modeling. Organizational debt is acknowledged but growing. Files over 1000 lines exist. |
| B     | Working full-stack code but architecture is incidental. Files organized by type not by domain. No explicit boundary enforcement. |
| B-    | Monolithic structure. Changes frequently break unrelated areas. |
| C+    | Can write code across the stack but doesn't think about connections. |
| C     | Single-layer thinking. No architectural consideration. |

### Criterion 3: Shipping Velocity
Sustained pace of delivering working software — not just commits, but
features, fixes, and iterations that reach users.

CRITICAL DISTINCTION: AI-assisted commits inflate raw numbers. A Claude Code
session can produce 30 commits that a senior engineer would make as 3 well-
scoped PRs. When evaluating velocity, apply these adjustments:
- If >50% of commits are AI-co-authored, divide raw commit count by 3 for
  a "normalized velocity" and grade on THAT number
- Feat:fix ratio below 1:1 means you're shipping bugs as fast as features —
  high velocity but low EFFECTIVE velocity
- 112 commits in a single day is not 112 units of work — it's likely 3-5
  work sessions with frequent AI-generated commits
- Declining velocity across months is weighted more than peak months

| Grade | Threshold |
|-------|-----------|
| A+    | Sustained high normalized velocity for 3+ months. Feat:fix ratio above 1.5:1. Test commits are >10% of total. Velocity is stable or increasing. Features are cohesive, not scattered. |
| A     | Sustained moderate-high normalized velocity. Feat:fix ratio between 1:1 and 1.5:1. Velocity is stable. Some test discipline. |
| A-    | High raw velocity but declining trend, OR feat:fix ratio below 1:1 (maintenance competing with building), OR low test commit ratio (<5%). |
| B+    | Moderate velocity with regular cadence. Some months stronger than others. Features ship but pace is inconsistent. |
| B     | Intermittent velocity. Gaps between active periods. Ships but with delays. |
| B-    | Low velocity. Long gaps. Commits are sparse. |
| C+    | Sporadic commits. No sustained cadence. |
| C     | Minimal commit history. |

### Criterion 4: AI-Assisted Engineering Maturity
How effectively the builder uses AI coding tools (Claude Code, Copilot, Cursor,
etc.) as a force multiplier — and critically, whether they maintain engineering
standards THROUGH the AI rather than despite it.

This is not about whether you use AI. It's about whether you use it well.
An experienced L6 engineer using Claude Code produces different output than a
junior engineer using Claude Code — the difference is in review discipline,
architectural direction, and knowing when to override the AI.

| Grade | Threshold |
|-------|-----------|
| A+    | AI output is consistently reviewed and refined. Architecture decisions are human-driven, implementation is AI-accelerated. Test coverage accompanies AI-generated code. Agentic workflows have clear scope boundaries. The builder corrects AI patterns that don't fit. No evidence of "accepted whatever Claude produced." |
| A     | Good direction-setting for AI tools. Most output is reviewed. Some areas where AI patterns were accepted uncritically (naming conventions, file organization, over-abstraction). Hooks and CLAUDE.md show investment in shaping AI behavior. |
| A-    | Uses AI tools effectively for acceleration but review discipline is inconsistent. Some files show AI-generated patterns that a human review would have caught (unnecessary abstractions, redundant error handling, inconsistent naming). Test coverage gaps suggest "ship first, test later" pattern. |
| B+    | Heavy AI usage with moderate review. Accepts AI suggestions for architecture too often. Some "AI smell" in the codebase (over-commented code, unnecessary type annotations on obvious types, defensive coding in internal functions). CLAUDE.md exists but is mostly boilerplate. |
| B     | Uses AI tools but doesn't shape their output. Codebase has visible AI patterns (verbose error handling everywhere, unnecessary helpers, scattered file organization). Limited investment in configuring AI behavior. |
| B-    | AI tools used primarily for code generation with minimal review. Codebase quality is inconsistent — some files excellent, some clearly unreviewed AI output. |
| C     | No evidence of AI tooling, or AI used without any engineering judgment applied. |

Signals to look for:
- Ratio of AI-co-authored commits to total commits
- Whether CLAUDE.md/AGENTS.md exist and are actively maintained
- Whether hooks shape AI behavior (pre-commit checks, workflow validation)
- Test-to-source file ratio
- Presence of "AI smell": over-documentation, unnecessary abstractions,
  defensive coding in internal paths, inconsistent patterns across files
- Whether architectural decisions are documented BEFORE implementation
  (human-driven) or emerge from implementation (AI-driven)
- File size distribution — AI tends to create many small files OR bloat
  existing ones; neither is ideal without human curation
- Persistent issues that AI keeps regenerating (known regression traps
  documented in CLAUDE.md suggest AI has caused regressions before)

### Criterion 5: Token Efficiency
How efficiently the builder uses AI tokens — session hygiene, waste factor,
cost per commit, and whether long-running sessions are consuming
disproportionate resources.

Data sources: clauditor calibration data (~/.clauditor/calibration.json),
Claude session JSONL files (~/.claude/projects/), current billing window.
If clauditor is not installed, estimate from session file sizes and counts.

Key metrics to compute:
- Avg waste factor (from calibration.json sessionProfiles)
- Cost per commit (total estimated tokens / total commits, at ~$5/Mtok blended)
- Token overhead % (total - efficient baseline) / total
- Session length distribution (short <=15, medium 16-30, long 31-100, mega >100)
- % of total tokens consumed by mega sessions (>100 turns)

| Grade | Threshold |
|-------|-----------|
| A+    | Avg waste factor <=1.1x. No sessions >30 turns. Cost/commit <$3. Aggressive /compact usage. |
| A     | Avg waste factor <=1.2x. Rare sessions >30 turns. Cost/commit <$5. Good session hygiene. |
| A-    | Avg waste factor <=1.3x. Occasional long sessions but no mega (>100). Cost/commit <$8. |
| B+    | Avg waste factor <=1.5x. A few mega sessions but they're <20% of total tokens. |
| B     | Avg waste factor <=1.5x but mega sessions consume >50% of tokens. Normal sessions are efficient but outliers destroy the average. |
| B-    | Avg waste factor >1.5x. Frequent long sessions. Cost/commit >$15. |
| C+    | Avg waste factor >2x. No evidence of session management (/compact, fresh starts). |
| C     | No token data available or extreme waste (>3x average). |

CRITICAL: The distribution matters more than the average. A builder with 80%
efficient sessions and 4 catastrophically bloated ones gets a B, not an A-,
because the mega sessions dominate total spend. Grade based on the % of tokens
consumed by the worst sessions, not just the average waste factor.

### Engineering Level Equivalent

After grading all five criteria, map the composite performance to a standard
engineering career ladder. Use the combined grade profile, not just one axis.
Be honest — most people overestimate their level by 1-2 rungs.

| Level | Title | What it looks like in the data |
|-------|-------|-------------------------------|
| L3    | Junior Engineer | Ships assigned work. Follows patterns. Minimal architectural awareness. Commits are small and guided. Rarely creates branches or automation. Typical grades: C to B across all five. |
| L4    | Mid-Level Engineer | Ships features independently. Uses established patterns correctly. Some automation (CI/CD, linting). Creates feature branches. Typical grades: B to B+ across all five. |
| L5    | Senior Engineer | Designs systems, not just features. Owns domains end-to-end. Builds tooling that helps the team. Sustained shipping cadence. Reviews AI output critically. Typical grades: B+ to A- across all five, with at least one A-. |
| L6    | Staff Engineer | Sets technical direction for a product area. Builds infrastructure that multiplies team output. Architecture decisions stick for years. Connects systems across boundaries. Shapes AI tools to enforce standards. Typical grades: A- to A across all five, with at least one A. No grade below B+. |
| L7    | Principal Engineer | Defines how engineering works at the org level. Builds frameworks, platforms, and leverage systems used by many teams. Thinks in feedback loops and compounding effects. Typical grades: A to A+ across all five. Rare — requires evidence beyond a single project. |
| L8+   | Distinguished / Fellow | Industry-level influence. Not assessed from a single repo. |

CRITICAL: The level describes the QUALITY of the work, not the QUANTITY.
A solo builder who ships 1,000 AI-assisted commits with persistent type errors
and no tests is not performing at L6 — they're performing at L4 velocity with
L5 ambition. Name the gap.

The level assessment must account for:
- **AI amplification factor.** AI tools let L4 engineers produce L5 volume.
  Volume is not level. An experienced L6 engineer using Claude Code would
  produce fewer, cleaner commits with better test coverage and no persistent
  errors. If the output looks like "high volume, rough edges," that's the
  AI amplifying velocity beyond the builder's review capacity.
- **Scope vs polish.** A broad system with rough edges (L6 scope, L4 polish)
  is a split. Name both levels explicitly. Don't average.
- **Sustainability.** If velocity is declining because maintenance is growing,
  that's an architectural maturity signal. An L6 engineer's system gets easier
  to maintain over time, not harder.

Report the level as: "Performing at [Level]: [Title]" with a 2-3 sentence
justification. Always include what the next level requires — make it actionable.

Include this in both the written analysis (after the five criterion sections,
before the Bottom Line) and in the visual report card (as a banner between
the stats bar and the detailed sections).

### Agentic Engineering Level (Bassim Eledath Framework)

After the engineering career level, assess the builder's agentic maturity
using the 8 Levels of Agentic Engineering framework
(https://www.bassimeledath.com/blog/levels-of-agentic-engineering).

| Level | Name | What to look for in the codebase |
|-------|------|----------------------------------|
| L1 | Tab Complete | Only uses autocomplete (Copilot suggestions). No agent integration. |
| L2 | Agent IDE | Uses Cursor/Copilot chat for multi-file edits. No persistent config. |
| L3 | Context Engineering | Has CLAUDE.md, .cursorrules, or AGENTS.md. Invests in system prompts, rules files, and managing context quality. |
| L4 | Compounding Engineering | Codifies lessons across sessions. Updates rules files from failures. Regression traps documented. Treats AI mistakes as missing context. |
| L5 | MCP & Skills | Uses MCP servers, custom skills, or conditional subagents. Has tool registries or shared skill configurations. |
| L6 | Harness Engineering | Full observability stack. Pre-commit hooks, linters, type checkers, and test suites constrain agent behavior. Agents can verify their own work. Clean AGENTS.md as table of contents. |
| L7 | Background Agents | Agents run asynchronously without human presence. Orchestrator coordinates workers. Separate implementer from reviewer. Agents explore and prototype autonomously. |
| L8 | Autonomous Agent Teams | Multi-agent coordination without centralized orchestration. Agents claim tasks, share findings, resolve conflicts independently. |

Assessment rules:
- A level is COMPLETE when ALL its characteristics are present and working.
- A level is PARTIAL when some characteristics exist but gaps remain.
- Grade the highest COMPLETE level, then note partial progress toward the next.
- Levels are cumulative — you can't be L7 without solid L3-L6.

For each level L3-L8, check for specific evidence:
- L3: Does CLAUDE.md/AGENTS.md exist? How many lines? Actively maintained?
- L4: Are there regression traps? Documented lessons? Updated rules files?
- L5: Any MCP servers configured? Custom skills? Capability marketplace?
- L6: Pre-commit hooks count? Automated test backpressure? Health checks?
  Can agents verify their own work without human review?
- L7: Do agents run in background (worktrees, scheduler)? Is there an
  orchestrator? Are implementer and reviewer separated (different models
  or different agent passes)?
- L8: Do agents coordinate directly? Task claiming protocol? Conflict
  resolution between agents?

Include in the visual report card:
- A progress bar showing L1-L8 with completed/current/future segments
- A grid showing L3-L8 with checkmark (complete), dot (partial), or
  empty (not started) for each
- A "Gap to [Next Level]" section with 2-3 specific missing pieces

Include in the written analysis: the level, evidence for each completed
level, and specific actionable gaps to the next level.

IMPORTANT grading rules:
- Do NOT inflate grades to be nice. B+ is a genuinely good grade for most
  builders. Getting all A's means you either have an extraordinary codebase
  or you're not looking hard enough. Look harder.
- AI-assisted velocity must be normalized. Raw commit counts from Claude Code
  sessions are misleading. Divide by 3 when >50% are AI-co-authored.
- The feat:fix ratio is the most honest number in the repo. Below 1:1 means
  maintenance is winning, period. That caps Shipping Velocity at A- regardless
  of raw volume.
- Persistent issues (unresolved TS errors, disabled linters, skipped tests)
  are automatic deductions. An L6 engineer does not leave type errors for months.
- Declining velocity is not a temporary dip — it's a leading indicator that
  complexity is winning. Weight recent months more than peak months.
- If a criterion has both strong evidence AND a real gap, give the lower grade.
  "A with caveats" is an A-. "B+ with caveats" is a B.
- The engineering level must be defensible from the GRADES, not from the
  ambition. If grades don't support L6, the level is L5 regardless of scope.

## Step 3: Write the Analysis

For each criterion, write:
1. The grade with a 1-sentence justification
2. 3-5 specific evidence items from the git data and codebase (with file paths
   or commit counts — not vague claims)
3. One honest gap or area for improvement, even for high grades
4. A callout box: "Why [grade] and not [grade+1]" explaining what would earn
   the next grade up
5. A "What an experienced L6 engineer would do differently" note that
   contrasts the current approach with what a seasoned staff engineer at a
   top company would do in the same situation — be specific and actionable

Also write:

### Agentic Workflow Assessment
A dedicated section evaluating how the builder uses AI coding tools, with
specific recommendations. Address:

1. **Review discipline**: Is AI output being reviewed before commit, or is
   the velocity-to-quality ratio suggesting rubber-stamped AI code?
2. **Scope control**: Are AI agents given clear, bounded tasks, or do they
   produce sprawling changes that are hard to review?
3. **Test gaps**: AI-generated code without tests is technical debt with a
   bow on it. What's the test-to-source ratio?
4. **Architectural drift**: Is the AI making architectural decisions by
   accumulation (many small files, each reasonable, that together create
   an incoherent structure)?
5. **Regression patterns**: Are there documented regression traps? How many?
   Each one suggests an AI-generated change that wasn't caught in review.
6. **Configuration investment**: How much has the builder invested in shaping
   AI behavior (CLAUDE.md, hooks, skills, pre-commit checks)?
7. **Parallelization maturity**: Running 5 agents simultaneously is impressive
   but only if the output is coherent. Are parallel workstreams creating
   merge conflicts or inconsistent patterns?

For each point, give a specific recommendation the builder can implement
in their next session.

### Bottom Line
- 3 paragraphs max: overall assessment, strongest signal, most important
  thing to work on next
- Do NOT end on a compliment. End on the most useful piece of advice.
- Include one sentence: "The gap between where you are and the next level
  is: [specific thing]."

## Step 4: Build the Visual Report Card

Create an HTML file at docs/builder-report-card.html with:
- Clean, modern design (use the project's brand colors if defined in a design
  system, otherwise use a neutral palette with navy, slate, and an accent)
- Header: "Full-Stack Builder Report Card" + name + project + date range
- A "Copy prompt to generate this for any project" clipboard button in the
  header area. This must embed the FULL prompt text as a JS template literal
  inside a `<script>` tag so it works offline, from file://, with no fetch
  calls or external file references. On click, copy the prompt to clipboard
  and show a "Copied! Paste into Claude Code." confirmation for 3 seconds.

Layout order (top to bottom):
1. FIVE grade cards in a single row (letter grade, criterion name, 1-line
   description): Leverage, Systems, Velocity, AI Engineering, Token Efficiency.
   Use smaller font sizes to fit 5 across (grade letter ~2.8rem, label ~0.78rem,
   desc ~0.68rem).
2. Stats bar (single row, 5 items): total commits, active days, feat:fix ratio,
   waste factor, cost/commit.
3. **Agentic Engineering Level section** (ABOVE the career level). Big headline:
   "Agentic Engineering Level [N]" in a large serif font. Subtitle with the
   level name (e.g., "Harness Engineering"). Link to the Bassim Eledath
   framework. Include:
   - 8-segment progress bar (L1-L8) with green for completed, orange for
     current, dark gray for future
   - L1-L8 labels below the bar
   - 2-column grid showing L3-L8 with checkmark (complete), filled dot
     (partial/current), hollow dot (partial/started), or empty (not started)
   - "Gap to Level [N+1]" subsection with 2-3 specific missing pieces
   Use a dark gradient background (the darkest section on the page).
4. **Engineering Career Level banner.** "Performing at L[N]: [Title]" with
   the L-number as a large accent-colored numeral on the left. Dark background.
   2-3 sentence justification. Include what the next level requires.
5. One detailed section per criterion with: evidence list, bar charts for
   velocity/type breakdown/day-of-week, reactive/proactive gauges where
   relevant, and the gap callout ("Why [grade] and not [grade+1]")
6. AI Engineering section with traffic-light scorecard (7 colored dots:
   green/amber/red for each agentic workflow dimension)
7. Agentic Workflow Assessment section with the 7 evaluation points and
   specific recommendations
8. "What Would Get You to the Next Level" section — progress bars showing
   current value vs target for each improvement item (e.g., "Test ratio:
   0.8% → target 10%", "server.ts: 300KB → target <500 lines")
9. **Per-Repo Breakdown** — bar chart of commits per repo + cross-repo
   pattern callout (concentration, worst feat:fix ratio, infrastructure gaps)
10. Bottom line section
11. **AGENTS.md paste section** with a dashed-border card containing the
    guardrails and workflow preferences in a dark `<pre>` block. Include a
    "Copy to clipboard" button (top-right of the card) that copies just the
    `<pre>` content. On click, show checkmark + "Copied!" for 2 seconds.
12. Footer with copyright and generation note

Clipboard button styling: border with muted color, accent on hover, green
checkmark on success. SVG clipboard icon inline. Hide on print.

The report card must be printable (use @media print CSS) and look good on
mobile (responsive grid). Use @import for Google Fonts (Inter for body,
Source Serif for headings, JetBrains Mono for stats).

Open the file in the browser when done.

## Step 5: Generate AGENTS.md Section

Based on the FULL analysis — grades, gaps, agentic workflow assessment, and
working style — write a section that can be pasted into any AGENTS.md or
CLAUDE.md file. This section should make AI agents work BETTER with this
specific builder by encoding what the analysis revealed.

The section must include ALL of the following subsections:

### Communication
- How the user communicates (terse vs verbose, directive vs collaborative)
- What kind of responses they expect
- What to skip (preamble, summaries, confirmation requests, etc.)

### How Work Gets Done
- Their approach to new features (architecture-first vs dive-in)
- Commit patterns and what they expect from AI agents
- How they handle complexity (infrastructure vs ad hoc)
- Parallelization preferences

### What NOT To Do
- Anti-patterns that will frustrate this user
- Over-engineering vs under-engineering tendencies to watch for
- Things the AI should push back on (based on identified gaps)

### Decision-Making Principles
- How they make technical decisions
- What they trust AI with vs what they verify manually
- Project-specific patterns that agents should follow

### Guardrails for This Builder (from the assessment)

CRITICAL RULES for writing guardrails:

1. **Use imperative verbs, not interrogative ones.** Write "Write the test
   file" not "Ask if they want a test file." A guardrail that asks permission
   is not a guardrail — it will be declined under velocity pressure 90% of
   the time. Permitted verbs: write, run, extract, stop, migrate, add.
   Forbidden verbs: ask, suggest, flag, consider, recommend.

2. **Every guardrail must be falsifiable.** For each guardrail, state:
   - The specific condition that causes it to TRIGGER (e.g., "any edit to
     server.ts that adds app.get/post/put/delete/patch")
   - The specific condition that would cause it to be REMOVED or REVISED
     (e.g., "Remove this guardrail when server.ts is under 1000 lines")
   If you cannot state both conditions, the guardrail is too generic. Rewrite
   it or drop it.

3. **Guardrails must reference project-specific artifacts.** Naming a
   specific file, function, ratio, or pattern from THIS codebase. A guardrail
   that could apply to any TypeScript project is generic advice, not a
   guardrail. Test: would this guardrail make sense if pasted into a random
   open-source repo? If yes, it's too generic.

4. **Include a "Last verified" date.** Guardrails reference conditions that
   change over time (file sizes, error counts, ratios). Include the date
   the condition was verified. Instruct agents: "If a guardrail references
   a condition that no longer exists, update or remove the guardrail."

5. **No guardrails that require agent-side state tracking.** If the guardrail
   requires the agent to count commits, track session duration, or remember
   across /compact boundaries, it is unenforceable. Use pre-commit hooks or
   other tooling for those checks instead.

6. **Limit to 5-7 guardrails max.** More than 7 and agents ignore them.
   Prioritize by impact: which gaps cause the most downstream damage?

BAD guardrail examples (do NOT produce these):
- "Before committing any new feature, ask: 'Should I write tests?'" → WEAK VERB
- "If any file exceeds 500 lines, flag it" → GENERIC, WEAK VERB
- "After every 3 feat commits, suggest running tests" → REQUIRES STATE TRACKING
- "Consider decomposing large files" → VAGUE, NO TRIGGER, NO EXIT CONDITION

GOOD guardrail examples:
- "When writing any feat change, create the test file in the same commit.
   One happy-path and one failure case minimum. (Trigger: any feat commit
   touching src/. Remove when: test:source file ratio exceeds 0.5.)"
- "src/dashboard/server.ts has 226 inline routes alongside 38 extracted files.
   If editing an inline route, migrate its entire group to
   src/dashboard/routes/[domain].routes.ts in the same commit. (Trigger:
   any modification to an inline route. Remove when: zero inline routes remain.)"
- "Any code sending email must call assertDraftApproved() from
   src/lead-gen/email-send-guard.ts. (Trigger: any new import of email-send
   or campaign functions. Remove when: send guard is enforced by a linter rule.)"

### Agentic Workflow Preferences
Based on the analysis, encode how the builder should be working with AI agents:

- Recommended session patterns (when to /compact, when to start fresh).
  If token data shows mega sessions (>100 turns) consuming >50% of tokens,
  include a hard turn cap as a guardrail (e.g., "start fresh at 30 turns")
- Ideal agent scope (bounded tasks vs open-ended)
- Review checkpoints the AI should enforce (limited to things that don't
  require agent-side state tracking — use pre-commit hooks for those)
- When to suggest worktree isolation vs inline changes
- How to handle parallel agent coordination (give the degradation signal
  to watch for, not a hard cap that contradicts documented preferences)
- When the AI should push back on scope creep — give the specific script

IMPORTANT: Do not include instructions that contradict the builder's
documented working style in CLAUDE.md or AGENTS.md. If the builder's docs
say "run 3-5 agents simultaneously," a guardrail saying "limit to 2" will
be ignored and erode trust in all other guardrails. Instead, describe the
signal that indicates too many agents are running (merge conflicts,
inconsistent patterns) and let the builder decide.

Output the complete section as a fenced markdown block so it can be copy-pasted.

## Final Notes

- Be honest. A B+ with actionable advice is more valuable than an inflated A.
  Getting five A's should be nearly impossible. If you're giving all A's, you
  have not looked at test coverage, file sizes, persistent errors, or the
  feat:fix ratio carefully enough.
- Use specific numbers from the git data, not vibes.
- The report card is for the builder, not for their boss. Talk to them directly.
- Areas for improvement should be specific and actionable, not generic ("write
  more tests" is useless; "the 47 docs commits are 4x the 9 test commits —
  invest that documentation energy into test coverage" is useful).
- If episodic memory is available, search it. Past conversations reveal
  working patterns that git logs can't.
- The "What an experienced L6 engineer would do differently" notes are the
  most valuable part of the analysis. Be blunt. An L6 at Stripe or Vercel
  would not ship a 300KB server file. Say so.
- The AGENTS.md guardrails section is the lasting output. The report card is
  read once; the guardrails run every session. Make them count.
```
