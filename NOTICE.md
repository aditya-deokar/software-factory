# Notice and attribution

`@software-factory/skills` contains original work and vendored work. Vendored
skills keep their upstream licenses, included in their own folders. The MIT
license at the repo root covers everything else.

Update this file whenever a skill is added or its provenance changes.

## Origin of every skill

| Skill | Origin | License | License file |
|---|---|---|---|
| `visual-diff` | [vercel-labs/before-and-after](https://github.com/vercel-labs/before-and-after) | PolyForm Shield 1.0.0 | `skills/visual-diff/LICENSE` |
| `service-layer` | written for this repository | MIT | root `LICENSE` |
| `test-evidence` | written for this repository | MIT | root `LICENSE` |
| `code-review-loop` | [greptileai/skills](https://github.com/greptileai/skills) | MIT | `skills/code-review-loop/LICENSE` |
| `code-review-loop-large` | derived from greptileai's code-review-loop | MIT | `skills/code-review-loop-large/LICENSE` |
| `worktree-isolation` | written for this repository | MIT | root `LICENSE` |
| `package-release` | written for this repository | MIT | root `LICENSE` |
| `skill-authoring` | written for this repository | MIT | root `LICENSE` |
| `prose-cleanup` | [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) | MIT | `skills/prose-cleanup/LICENSE` |
| `cross-platform-shell` | written for this repository | MIT | root `LICENSE` |
| `issue-triage` | written for this repository (v3) | MIT | root `LICENSE` |
| `spec-writing` | written for this repository (v3) | MIT | root `LICENSE` |
| `release-monitoring` | written for this repository (v3) | MIT | root `LICENSE` |
| `run-ledger` | written for this repository (v3) | MIT | root `LICENSE` |
| `agent-memory` | written for this repository (v3) | MIT | root `LICENSE` |
| `skill-feedback-loop` | written for this repository (v3) | MIT | root `LICENSE` |
| `model-routing` | written for this repository (v3) | MIT | root `LICENSE` |
| `factory-setup` | written for this repository (v3) | MIT | root `LICENSE` |
| `ambition-engine` | written for this repository (v3.1), from ideas in Felix Rieseberg's article | MIT | root `LICENSE` |
| `rabbitmq-engineering` | written for this repository (v3.1) | MIT | root `LICENSE` |
| `backend-architecture` | written for this repository (v3.1) | MIT | root `LICENSE` |

## On the three rewritten skills

`service-layer`, `test-evidence`, and `worktree-isolation` began as copies
from [michaelshimeles/skills](https://github.com/michaelshimeles/skills), a
repository that ships no license file. No license means all rights reserved, so
redistributing those copies was not something this package could do.

All three were rewritten from scratch before the first publish. The current
files share no text with the originals. What they share is subject matter, and
subject matter is not protected: separating orchestration from mechanism, giving
each task its own worktree, and capturing proof while testing are ideas in
common circulation, not expression owned by anyone.

The bundled recorder was replaced as part of this. The original
`scripts/evidence.py` was removed along with its test suite, and
`scripts/record.py` is an independent implementation with its own architecture,
its own session format, and its own tests in `tests/test_record.py`.

Nothing from that upstream repository remains in this package.

## Ideas borrowed for v3

v3 takes ideas, not text, from two sources. Nothing below was copied, and
none of it ships in the package.

- [BuilderIO/agent-native](https://github.com/BuilderIO/agent-native): friction
  patterns tied to the skill that owns them, the rule that a new instruction
  must name the measured pattern it should move, "done or blocked" turn
  endings, proof scaled to the size of a change, memory types and graduation
  into skills, tiered delegation to cheaper models, sweeping for sibling bugs,
  a read-only investigator contract, checks with a third "could not run"
  outcome, and plugin manifests with hooks. That repository has no license
  file at its root, so every v3 file here was written from scratch.
- Two conference talks from Warp on self-improving software factories: the
  lifecycle loop from intake to monitoring, human checkpoints, the outer-loop
  agent that rewrites skills through reviewed PRs, persistent memory with
  provenance, and eval-driven model routing.

## On `ambition-engine`

The method is Felix Rieseberg's, from [How to be more ambitious: a tutorial
for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
(13 Oct 2026): the four types of ambition, the rung ladder, the "deeper, not
bigger" prompt, and the warnings about self-grading and role play. The skill
quotes that prompt once, with attribution, and cites the research and
examples the article cites.

[robonuggets/be-ambitious](https://github.com/robonuggets/be-ambitious)
(MIT) and the earlier [DannyMac180/skills](https://github.com/DannyMac180/skills/tree/main/be-ambitious)
turned the same article into general-purpose skills, and prompted this one.
`ambition-engine` follows be-ambitious's outline (hard rules, a fit table per
type, the ladder, the Depth prompt, an output block) and reuses its
login-crash example, but the text is new, written for this package's beats: it sits between triage and spec, hands its judge to
`test-evidence`, files higher rungs as issues, records an `aim` beat in the
run ledger, and owns the `aimed-low` friction key.

## PolyForm Shield and `visual-diff`

PolyForm Shield 1.0.0 permits use, copying, modification, and distribution.
Shipping this skill inside the package is allowed, with two conditions that
bind you:

- **Clause 1**: you may not use the software to provide a product or service
  that competes with it. A skills bundle that drives the
  `@vercel/before-and-after` CLI consumes it rather than competing with it.
  Building a rival screenshot-diff product out of this skill would cross the
  line.
- **Clause 2**: you may not remove or obscure licensing or copyright notices.
  `skills/visual-diff/LICENSE` must stay in the published package. The
  `files` array in `package.json` ships the whole `skills/` tree, and CI fails
  the build if any vendored skill loses its LICENSE or if that LICENSE is
  missing from the npm tarball.

PolyForm Shield is source-available, not OSI-approved open source. The root MIT
grant does not extend to this folder.

## Modifications to vendored skills

### `prose-cleanup`

Body matches upstream. Frontmatter differs in three ways:

- Dropped `disable-model-invocation: true` so agents apply the skill on their
  own instead of waiting for a typed slash command.
- Rewrote the description to name the trigger (text the agent writes or edits
  for a human reader) in place of upstream's "any writing. Must always apply.",
  so auto-invocation matches the scope `AGENTS.md` gives it.
- Added `license`, `compatibility`, and `metadata`.

Restore `disable-model-invocation: true` for slash-command-only behaviour.

### `code-review-loop` and `code-review-loop-large`

Bodies match upstream. Added `metadata.vendored-from` and bumped
`metadata.version` to 1.4 to distinguish the packaged copy from upstream's 1.3.

### `visual-diff`

- Rewrote the Image Upload section. Upstream told the agent to call
  `./scripts/upload-and-copy.sh`, which resolves against the user's repository
  once the skill is installed under `.claude/skills/` and fails there. The skill
  now resolves its own directory first.
- Added the Windows and Git Bash constraint to `compatibility`, and two rows to
  the error table.

## Third-party tools these skills drive

The skills invoke tools they do not bundle. Installing and licensing those is
the user's responsibility.

`@vercel/before-and-after` and `agent-browser` (npm), Greptile (a hosted code
review service), the GitHub CLI `gh`, the GitLab CLI `glab`, Perforce `p4`,
FFmpeg (LGPL or GPL depending on build), and Playwright.
