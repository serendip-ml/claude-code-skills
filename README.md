# Claude Code Skills

[![License:
MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude
Code](https://img.shields.io/badge/Claude%20Code-Skills-blue)](https://claude.ai/claude-code)

A collection of evidence-based code analysis skills for [Claude
Code](https://claude.ai/claude-code).

## Skills

| Skill | Command | Purpose |
|-------|---------|---------|
| **Grade Python Project** | `/grade-python-project` | Comprehensive audit with 0-10 scores across 7 categories |
| **Review Code** | `/review-code` | Pre-PR review catching bugs, security issues, design problems |

### Grade Python Project

Rigorous, evidence-based grading of Python projects. Every deduction requires verification
(command + output).

**Categories (weighted):**
- Architecture & Design (15%)
- Code Quality (20%)
- Security (15%)
- Testing (15%)
- Documentation (10%)
- Production Readiness (15%)
- Dependencies & Compatibility (10%)

**Usage:**
```bash
/grade-python-project
```

**Output:** Scorecard + top issues, optionally saves full report to `.GRADING.md`

### Review Code

Critical code review for changes before creating a PR. Runs with fresh context to avoid
implementation bias.

**Severity tiers:**
- Critical: Bugs, security vulnerabilities, data loss
- Important: Breaking changes, resource leaks
- Minor: Code quality improvements
- Nitpick: Observations, style preferences

**Usage:**
```bash
/review-code                  # Review uncommitted changes
/review-code main             # Review changes vs main branch
/review-code abc123f          # Review changes vs specific commit
/review-code full             # Uncommitted changes, 2 agents
/review-code main paranoid    # Changes vs main, 3 agents
/review-code abc123f..HEAD    # Only the commits after abc123f
/review-code main --knowledge ~/notes/review    # Changes vs main, with project knowledge
/review-code abc123f..HEAD --fixes fixes.txt    # The range, and a check of each listed fix
/review-code main paranoid --model opus --effort medium  # 3 agents, each on that model at that effort
/review-code help             # Arguments, modes and options
```

**Modes:** `default` (1 agent), `full` (2 agents: adds git history and architecture context),
`paranoid` (3 agents: bugs, design, history).

**Output:** Findings grouped by severity + recommendation (Ready to PR / Fix issues first). With
`--fixes`, a Fix verification section; with `--model`/`--effort`, an `Agents:` line; every report
ends with a `Project knowledge:` line.

**Range reviews.** A ref of the form `from..to` reviews only the commits in that range, for
example what changed since an earlier review. The range's start must be an ancestor of its end;
after a rebase it is not, and the review stops rather than include the changes the new base
brought in. Files are read from the working tree, so the range's end must be the checked-out
commit (usually `HEAD`, or left empty: `abc..`); otherwise the review stops.

**Project knowledge.** The built-in checks are generic. What a review should also look for in one
particular codebase (its conventions, its known pitfalls, mistakes reviews of it keep missing) is
highly project-dependent and has no place in a generic skill: the skill ships none. That
knowledge goes in a folder of plain Markdown files:

- `general.md`: applies to every repository reviewed with that folder
- `<repo>.md`: applies to the repository of that name (the last component of its `origin` URL
  without `.git`, or the top directory's name when there is no `origin`)

`--knowledge <dir>` names the folder. Without the option, `.claude/review-knowledge/` at the top
of the repository under review is used as committed at the review's base (for uncommitted
changes, `HEAD`), so an edit applies only to reviews whose base already contains it. A folder
there is committed with the project, so it is as public as the repository. With no default
folder, the review runs on the
built-in checks alone; a folder named with `--knowledge` that does not exist stops the review. The
files add checks or raise severities, and never replace or switch off a built-in one. The last
line of the report says which files were read.

An example `general.md` for a made-up project:

```markdown
- Every database write goes through the repository layer (`store/`); a handler that opens its
  own session is a defect.
- Money is an integer number of cents. Flag any float arithmetic on an amount.
- A new background job needs an entry in `jobs/schedule.yaml`, or it never runs.
```

**Fix verification.** `--fixes <file>` takes a plain-text file saying what the change is meant to
fix. Each fix is checked
(every request done, the same defect at sibling sites, a regression test that would fail without
the fix, new code under an existing `try`/`except` catching more than it was written for, the
fix's own failure paths) and gets a verdict under "Fix verification": done, partly done or not
done. The regression test is judged by reading, not run. A fix that is not fully done is also
listed as a finding. After a line that says only `ALREADY JUDGED`, the file may list findings of
an earlier review that were decided against, each with the reason: the review checks the reason
in the code and reports such a finding again only with evidence the reason does not answer.

**Reviewer model.** `--model <name>` and `--effort <level>` set the model and the reasoning
effort of the review agents, so a review can run on another model than the session's. Collecting
the agents' findings into the report stays with the session. Default mode has no agent of its
own; with either option it runs in one. Each agent reports the exact model it ran on, and the
report's header states it next to the name that was asked for.

## Installation

Copy the entire repo to your Claude Code commands directory:

```bash
# Clone
git clone https://github.com/serendip-ml/claude-code-skills.git

# Copy to Claude Code
cp -r claude-code-skills ~/.claude/commands/
```

Or copy individual skills:

```bash
# Just grade-python
cp -r claude-code-skills/skills/grade-python-project ~/.claude/commands/

# Just review-code
cp -r claude-code-skills/skills/review-code ~/.claude/commands/
```

## Project Structure

```
claude-code-skills/
├── commands/                    # Slash command definitions
│   ├── grade-python-project    # /grade-python-project command
│   └── review-code             # /review-code command
├── skills/                      # Skill implementations
│   ├── grade-python-project/
│   │   └── SKILL.md            # Grade Python skill (894 lines)
│   └── review-code/
│       └── SKILL.md            # Review Code skill (368 lines)
├── rules/                       # Shared principles
│   └── evidence-based-review.md
├── examples/                    # Example outputs
│   └── grade-output-pydantic.md
├── LICENSE
└── README.md
```

## Philosophy

Both skills share core principles (see `rules/evidence-based-review.md`):

1. **Evidence-based only** - Every finding backed by command output
2. **Verification before judgment** - "Could be problematic" ≠ "is problematic"
3. **Severity calibration** - Match findings to actual impact
4. **Actionable output** - Every issue includes location and fix suggestion
5. **No "vibes-based" assessments** - If you can't prove it, don't claim it

## Requirements

- [Claude Code CLI](https://claude.ai/claude-code)
- Python project with standard structure (for `/grade-python`)
- Git repository (for `/review-code`)

## Examples

See `examples/` for real-world outputs:
- `grade-output-pydantic.md` - Grading the pydantic library (9.30/10)

## License

MIT License - see [LICENSE](LICENSE)
