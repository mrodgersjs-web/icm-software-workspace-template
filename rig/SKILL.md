---
name: icm-software-template-rig
description: "A reusable software-delivery workspace taking work from intent through decisions, implementation, review and proof, with scoped context, one owner per decision, and proportionate work. Ships seven stages (Understand, Design, Build, Validate, Assess Readiness, Release, Learn) plus eleven agent skills. Use when asked to 'start a new software repo with an ICM template', 'set up delivery stages', 'add a decision ladder', or 'set up release gates'. RIG layer over bipin-a/icm-software-workspace-template."
---

# ICM Software Workspace Template (RIG layer over bipin-a/icm-software-workspace-template)

A reusable workspace for taking software work from intent through decisions,
implementation, review and proof. It uses **scoped context, useful initiative, one owner
per decision, and proportionate work**.

The template deliberately has **no release-version lifecycle, no changelog, no upgrade
framework, and no instance version field.** Git holds the changes and the exact
revisions used for review and proof. That is a design choice, not an omission — it
removes the second source of truth.

Upstream's template is untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/icm-software-workspace-template` (fork of `bipin-a/icm-software-workspace-template`, MIT)
- Upstream pinned: `97ab8fb`
- Upstream skills: `.agents/skills/` carries eleven — `bro`, `decision-ladder`, `handoff`,
  `human-call`, `integration-review`, `ketchup`, `release-pulse`, `to-tickets`, plus two
  vendored packs (`mattpocock-skills`, `pstack`)

## How work runs

- **Bounded work:** keep the request, material choices, implementation and proof in chat
  and the PR. **Clear intent and known owners do not need a Project.**
- **Coordinated work:** use one living `PROJECT.md` when unresolved product,
  architecture, ownership or work-order decisions need durable planning.
- **Evidence changes a decision:** revisit that decision and its dependent proof.
  Continue authorized work; **intermediate documents are not completion.**
- **Review:** chat or the PR owns human authority. Compare the current decision
  documents with the exact reviewed revision before reusing that review.
- **Proof:** use focused checks for the actual change and risk. A full integration gate
  or release procedure applies when the work requires it.

## The seven stages

`workflows/CONTEXT.md#stages` keeps them: **Understand, Design, Build, Validate, Assess
Readiness, Release, Learn.**

Each works with chat/PR context or a selected Project brief. **Enter only the stages the
work needs**, each with one contract and explicit rule selections. A clear fix can start
at Build and Validate; carry existing authority and evidence forward.

## The eleven skills

| Skill | What it does |
|-------|--------------|
| `bro` | Redo the last message in the repository voice and the glossary's words, answer first |
| `decision-ladder` | Work a decision up a ladder rather than answering flat |
| `handoff` | Hand off work with the context another agent needs |
| `human-call` | Bring a human into the loop at a named point |
| `integration-review` | Review integration, not just the diff |
| `ketchup` | Gather the pieces for a piece of work |
| `release-pulse` | Check the state of a release |
| `to-tickets` | Turn work into tickets |
| `mattpocock-skills` | A vendored pack |
| `pstack` | A vendored pack |

## When to reach for it

- You are starting a **new software repository** and want the delivery shape already in
  place.
- You want a decision ladder, an explicit human-call point, or an integration review as
  first-class skills rather than conventions.
- You want the "proportionate work" rule: bounded work stays in chat and the PR.

## When not to

- You are retrofitting an existing repo. This is a **template for a new repository**;
  use `/icm-retrofit` for a live one.
- You want a generic knowledge workspace. Use `/icm-workspace-builder-rig`.
- You want the same stages with script-enforced gates. Use `/icm-spec-rig`, whose hooks
  refuse rather than advise.

## RIG gates (binding)

- **Gate-D.** Creating the workspace in a new repo is internal and needs no gate.
  **Pushing, opening a PR, and releasing** are outward and stay
  `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false` until Mike approves the exact
  text and diff. This template has a whole Release stage; that stage must not self-
  approve. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in the repo.** Keychain names only; never print or store raw keys.
  Source: `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  files and the exact reviewed revision, taken through a different path than the one
  that wrote them. Source: `~/.aside/u/0/AGENTS.md`, "Done is proven by
  output/path/read-back".

## RIG traps

- **Do not add a version lifecycle.** Upstream deliberately omits a changelog, an
  upgrade framework and an instance version field because Git already holds the
  revisions used for review and proof. Adding one creates a second source of truth.
- **Intermediate documents are not completion.** A `PROJECT.md` that exists is not a
  finished piece of work. The evidence is what completes it.
- **"Clear intent and known owners do not need a Project."** Do not spin up a
  `PROJECT.md` for a small fix. Proportionate work is the rule.
- **Enter only the stages the work needs.** Running all seven every time is the
  bureaucratic failure this template exists to avoid.
- **Two vendored skill packs ship inside it.** `mattpocock-skills` and `pstack` carry
  their own LICENSE files in the skills folder. Read them before redistributing.
- **The Release stage needs a human.** Chat or the PR owns human authority upstream.
  That is non-negotiable here.

## Files

| Path | What it is |
|------|------------|
| `AGENTS.md`, `CONTEXT.md`, `GEMINI.md` | The entry points; `CONTEXT.md` holds the route table |
| `workflows/` | The seven stages and their contracts |
| `_templates/project/PROJECT.md` | The living Project brief |
| `projects/` | Where Project briefs live |
| `architecture/`, `app/`, `roadmap/`, `setup/`, `tools/`, `extras/`, `_shared/` | The workspace folders |
| `icm.config.json` | The workspace configuration |
| `.agents/skills/` | The eleven skills |
| `rig/SKILL.md` | This layer |

## Terms

- **Bounded work** — work whose request, choices, implementation and proof all fit in
  chat and the PR.
- **Coordinated work** — work that needs one living `PROJECT.md`.
- **Proportionate work** — do only the stages the work needs.
- **Decision ladder** — the skill that works a decision up rather than answering flat.
- **Human call** — the named point where a human decides.
- **Integration review** — a review of integration, not of a diff.
- **Interim document** — a planning file that is not completion.

## Limits

- It is a template for a **new** repository. It does not retrofit an existing one.
- The eleven skills are upstream's, plus two vendored packs with their own licenses.
- The stages are contracts, not enforced hooks. `/icm-spec-rig` has hooks that refuse.
- This layer documents and installs the template. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `README.md` — the no-version-lifecycle decision, the five work rules (bounded,
  coordinated, evidence changes a decision, review, proof), the seven stages and the
  "enter only the stages the work needs" instruction
- `workflows/CONTEXT.md` — the stage definitions
- `.agents/skills/` — the eleven skills, including the two vendored packs with their own
  LICENSE files
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance |
  <https://github.com/mrodgersjs-web/icm-software-workspace-template> at `97ab8fb`;
  upstream <https://github.com/bipin-a/icm-software-workspace-template> at `97ab8fb`;
  both MIT
