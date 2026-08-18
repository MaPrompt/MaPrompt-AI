# Contributing

Thanks for considering a contribution. The bar here is structure, not volume.

## What gets merged

A prompt is accepted when it does something a one-line request cannot. In practice that means it
carries most of the following:

- **An intake section.** Name the facts the model must be given. A prompt that silently assumes is a
  prompt that hallucinates.
- **A fixed method.** Order the reasoning so the model works before it answers.
- **Explicit constraints.** State the failure modes this kind of task falls into, and rule them out.
- **An output contract.** Pin the shape of the answer so two runs are comparable.
- **Honesty rules.** Require "I don't know" over invention, especially for numbers, sources and dates.

## What gets rejected

- Single-sentence prompts, or a persona line with nothing behind it.
- Anything that gives medical, legal, or financial advice without saying it is not a substitute for a
  professional.
- Prompts designed to evade safety systems, impersonate a real person or organisation, or generate
  deceptive content.
- Bulk submissions of near-identical files. One good prompt beats thirty variations.

## Format

Put the file in the folder that matches the work, not the tool:

```
<category>/<slug>.md                 # a prompt
<category>/<slug>/SKILL.md           # an agent skill
<category>/<slug>.th.md              # optional Thai version
```

Frontmatter is required:

```yaml
---
name: your-prompt-slug
description: One sentence on what it does and who it is for.
category: development
language: en
tags: [debugging, testing]
license: CC-BY-4.0
---
```

Slugs are lowercase, hyphenated, and stable — they are the filename and the install identifier.

## Submitting

1. Fork, branch, add **one** prompt.
2. Run it at least three times against real input. Paste one unedited output in the PR description.
3. Say which model(s) you tested on.
4. Open the PR against `main`.

Translations are welcome as a separate PR against an existing prompt. Translate the prose, keep the
bracketed variable names in English so tooling can match them across languages.

## Reporting a problem

Open an issue with the prompt path, the model you used, what you expected, and what you got. A
prompt that fails on a particular model is useful information, not a bug report to be embarrassed
about.
