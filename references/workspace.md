# ICM in this Workspace

This fork runs the ICM method inside one owner's `Workspace/`: a container of projects, each with its own `AGENTS.md`, plus an Obsidian vault. The Workspace already follows most of ICM under its own names. Use the house name for every ICM part, and never add a second system next to the one that exists. Where this file and the rest of the skill disagree, this file wins.

Read the Workspace rules first: `Workspace/AGENTS.md` (the index), `AGENTS Instructions/AGENTS - Ground rules.md`, `AGENTS Instructions/AGENTS - Layout.md`, and the target project's `AGENTS.md`. They override this file.

Contents: House names · The contract · Placement · Checks and status · Restructure in this Workspace · Walk test additions

## House names

| ICM part | In this Workspace |
|---|---|
| Entry file `AGENTS.md` | The same: `Workspace/AGENTS.md` (pure index, one When/Read table) and one `AGENTS.md` per project. Never a `CLAUDE.md`, not even as a one-line pointer: Claude Code reads `AGENTS.md` through the Workspace setup. |
| Root `CONTEXT.md` (L1 routing) | The project's `AGENTS.md` task table (Task / Read). No separate `CONTEXT.md`. |
| Stage `CONTEXT.md` (L2 contract) | `AGENTS Instructions/AGENTS - <Topic>.md` in the project, with a row in its `AGENTS.md` table. Template: `assets/templates/agents-topic.md`. |
| `_shared/` (factory) | What the project already uses: `references/`, `templates/`, `shared/`, a skill's `references/`. Supplied documents stay in `raw_input/` and are never edited. |
| Stage `output/` (product) | `raw_output/<kind>/` for deliverables. `.extracted/` is a generated text cache of `raw_input/`, never edited by hand. |
| `_templates/` | `templates/` in the project, or the vault's `Templates/`. |
| `_tools/` | The project's `tools/`. Vault tooling cannot live in the vault: it goes to `Workspace/tools/vault/`, tests to `Workspace/tests/vault/`, docs to `Workspace/docs/vault/`. |
| `_archive/` | Not used. Retired material goes to `~/Archive/<name>-YYYY-MM-DD/`, and only when the owner asks. |
| `_index.md` (generated index) | In the vault, a live Datacore or Dataview dashboard in `Notes/Dashboards/`. Elsewhere, a script in the project's `tools/`. |
| Scheduled run | A Dagu DAG in `Workspace/tools/infra/dagu/dags/`, not a script loop. |

Numbered folders (`01_`, `02_`) are for a new pipeline whose stages run in order. Never renumber or rename an existing folder to fit the method.

## The contract

A contract is an `AGENTS - <Topic>.md` file with these sections, in this order:

1. `# <Topic>`, then one line: when to follow this file.
2. `## Inputs`: the working inputs for this run and the reference inputs for every run, as exact backticked paths relative to the project root. Then one `Do NOT load:` line.
3. `## Process`: numbered steps. A step that is code names its command, such as `` Run `tools/extract.sh PATH` ``.
4. `## Outputs`: exact paths under `raw_output/`, or the vault folder for a note.
5. `## Check`: one concrete act by a person, a script or a small model.

Keep the file under 200 lines, so it can also be a Claude Code path rule. Write it in the Google developer documentation style (`google-style` skill), in a technical register, with no dated history: history goes to `Workspace/docs/` or the vault's `Changes/`.

A rule that applies to the whole project goes in its `AGENTS.md`; a rule for one task goes in that task's contract. One home per rule: link to it, never copy it.

## Placement

- A new pipeline inside an existing project: a contract in that project's `AGENTS Instructions/`, a row in its `AGENTS.md`, and outputs under its `raw_output/`. No new top-level folder.
- A new project: ask the owner first. Layout and repository rules are in `AGENTS - Layout.md`. Never create a git repository without asking, and never one at `Workspace/`.
- The vault (`ObsidianCore/`): Obsidian indexes every file, so put no scripts, JSON or `check.md` files in it. Notes use Title Case names, frontmatter `type:`, and wikilinks. Rules for notes are in `ObsidianCore/AGENTS Instructions/`.
- A skill: `Workspace/.claude/skills/<name>/`, linked from `.agents/skills/`. A third-party skill source goes to `Workspace/agent-skills/` and is linked into both.

## Checks and status

- A script or model check writes `check.md` beside the output in `raw_output/`, first line `pass` or `fail: <why>`. A fail stops the run.
- A procedure that the owner runs by hand records its check as Pass, Fail or N/A per step in the as-run record (Artifacts procedures).
- A vault note's check is the owner reading it, or the vault hook findings for a structural check.
- Status is what exists on disk: the files in `raw_output/` and their `check.md` verdicts.

## Restructure in this Workspace

These rules replace the matching parts of Restructure mode.

- **Never remove, narrow or archive anything the owner did not explicitly name.** Classify a file as dead and report it; do nothing more.
- **Never edit `raw_input/` or a `.bk` file, and never reset a working tree.**
- **Owner edits every note.** Edit a vault note in place and keep the owner's additions. Never regenerate a note from scratch.
- **Backup before a move.** If the tree is not a git repository, write a tar archive to `~/Archive/<name>-YYYY-MM-DD.tar.gz` first.
- **Syncthing propagates every move** to the other machines within seconds. A wrong move cannot be fixed on one machine only.
- **Find referrers outside the tree** before you propose a move. Check:
  - `Workspace/.claude/` (settings, hooks, `rules/` symlinks, skills) and `.agents/skills/` links;
  - Dagu DAGs in `Workspace/tools/infra/dagu/dags/` and any systemd unit;
  - Obsidian config in `ObsidianCore/.obsidian/` (template folders, plugin settings) and `dv.view()` paths;
  - the Artifacts `catalogue.json` and any dashboard tile;
  - the auto-memory files in `~/.claude/projects/*/memory/`;
  - `Workspace/.stignore`.
- **A move that changes a service's paths**, such as a Dagu job or a systemd unit, is a change to a service: write a `Changes/` entry in the vault before you report it done.

## Walk test additions

Run these after the steps in the skill's walk test:

- For the vault or any Workspace doc: `node tests/vault/doc-paths.js`, run from `Workspace/` (the `vault-audit` skill reads its output). It replaces `links.py` there.
- For a project tree outside the vault: `python3 -I <path to this skill>/scripts/links.py <project root>`. It does not check a backticked path that contains a space, such as `AGENTS Instructions/...`. Check those by hand.
- The cold agent reaches the task's contract from `Workspace/AGENTS.md` in at most three reads: the index, the project's `AGENTS.md`, and the contract.
