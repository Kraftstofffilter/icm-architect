# {Topic}

Follow this when {the task, in the words the project's AGENTS.md table uses}.

## Inputs
- Working (this run): `{raw_input/... or the previous step's raw_output/... path}`
- Reference (every run): `{references/... or templates/... path}`
- Example (optional): `{raw_output/... path of one good output worth matching}`

Do NOT load: {what an eager agent would wrongly pull in: other projects, the whole vault, earlier runs, PDFs (use the .extracted/ text)}.

## Process
1. If an input is missing or empty, stop and say which.
2. {The transform. A step that is code names its command, run from the project root: Run `tools/{script} {args}`.}
3. {Hard limits worth restating: format, length, count.}

## Outputs
- `raw_output/{kind}/{file}`

## Check
{One concrete act: the owner reads it / `tools/{script}` confirms the totals / a small model answers {question}. A check that is not the owner writes `check.md` beside the output, first line `pass` or `fail: <why>`. A fail stops the run.}
