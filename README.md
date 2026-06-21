# profile-grill

A Claude Code skill that builds a structured, boundary-clear professional profile through relentless questioning.

## What it does

Most job seekers have vague, inflated, or incomplete profiles. "Familiar with C++" could mean anything. "Improved system performance" says nothing. This skill eliminates ambiguity at the source by grilling every claim until it has a clear boundary.

The output is a `profile.md` that downstream tools can consume with confidence — every claim verified, every boundary explicit, no room for hallucination.

## Positioning in the toolchain

```
profile-grill → job-scan → apply
     ↑              ↑          ↑
  Build your    Find matching  Generate
  profile       jobs           resume & cover letter
```

`profile-grill` is the **first step**. It produces the single source of truth (`~/.claude/career/profile.md`) that all downstream skills read from.

## How it works

### Four rounds of questioning

| Round | What happens | Output |
|-------|-------------|--------|
| **1. Macro Portrait** | Big-picture questions: status, experience, domain, geography, education | Skeleton `profile.md` |
| **2. Experience Deep-Dive** | Challenge each entry across 7 dimensions (see below), most recent first | Detailed experience entries with boundaries |
| **3. Cross-Validation** | Skill consistency audit, growth narrative check, gap identification, overclaim detection | Corrections applied |
| **4. Career Direction** | Analytical output: best-fit roles, stretch directions, key gaps | Career direction section appended |

### Seven grilling dimensions

1. **Skill Depth** — "What C++ standard? Templates? RAII? Smart pointers?"
2. **Outcome Quantification** — "Improved performance by how much? How did you measure it?"
3. **Role Boundaries** — "Did you design the architecture or implement someone else's design?"
4. **Time Decay** — "When did you last use this in production? Active / Recent / Rusty / Stale?"
5. **Expandability** — "Can you talk about this for 2 minutes in an interview?"
6. **Attribution Accuracy** — "Was this your work or your team's work?"
7. **Cross-Experience Consistency** — "Python appears in 3 jobs at different depths — which is accurate?"

### Three input modes

| Input | Behavior |
|-------|----------|
| **Existing `profile.md`** | Audit mode — verify and deepen existing claims |
| **CV/Resume file** (PDF, .tex, .md) | Extract, then grill to verify and enrich |
| **Nothing** | Build from scratch through structured questioning |

## Usage

```
/profile-grill                          # auto-detect input
/profile-grill ~/resume.pdf             # start from a CV
/profile-grill audit my profile         # audit existing profile
```

Or just say things like:
- "help me figure out my background"
- "what can I actually claim on my resume"
- "build my profile"

## Installation

### Claude Code

```bash
claude install-skill https://github.com/1carusalwayswa/profile-grill
```

## Benchmark Results

Tested against 3 scenarios (from CV, audit vague profile, from scratch), comparing with-skill vs without-skill behavior on Claude Sonnet.

| Metric | With Skill | Without Skill | Delta |
|--------|-----------|--------------|-------|
| **Assertion Pass Rate** | 100% (19/19) | 53% (10/19) | **+47%** |
| Avg Time | 184s | 105s | +79s |
| Avg Tokens | 26.4k | 18.5k | +7.9k |

### Key findings

- **Overclaim detection**: Without the skill, Claude accepts and even amplifies vague CV claims (e.g., writes "Built the DMS" when the user actually joined an existing project). With the skill, it catches and corrects these.
- **Structured flow**: Without the skill, Claude jumps straight into details. With the skill, it follows macro → micro → cross-validate, building understanding progressively.
- **Skill boundaries**: Without the skill, output lists skills positively without caveats. With the skill, every skill gets an Active/Recent/Rusty freshness tag and explicit scope boundaries.
- **Cost tradeoff**: The skill uses ~75% more tokens but produces significantly more accurate profiles.

## License

MIT
