# Contributing to PromptCraft AI

Thank you for helping improve PromptCraft AI. The project values accuracy, portability, and simplicity over feature count.

## Principles

- **Model-agnostic.** Core files must not depend on any specific AI provider.
- **No paid keys.** The core skill must work without API keys or paid services. Integrations must be optional and kept outside the core.
- **Honest documentation.** Document only what has been verified. Never claim a platform works, or an install method works, without testing it.
- **No invented facts.** Examples must not fabricate citations, statistics, or capabilities.
- **Proportionate.** Prefer the smallest change that solves the problem.

## What You Can Contribute

- Test results from real platforms (recorded in `tests/test-cases.md` with date and model)
- New or improved test cases, especially ambiguous and conflicting requests
- New examples in `examples/`
- Corrections to `references/`
- Verified installation instructions for a specific platform
- Clearer wording in `SKILL.md`

## How to Contribute

1. Open an issue describing the problem or proposal.
2. Fork the repository and make your change on a branch.
3. Keep changes focused; one topic per pull request.
4. Explain what you changed and how you verified it.
5. Submit a pull request.

## Guidelines for Files

**SKILL.md**
- Keep the YAML frontmatter (`name`, `description`) valid.
- Keep instructions imperative, specific, and provider-neutral.
- Do not add features the skill cannot deliver in plain conversation.

**references/**
- Keep each file focused on one topic.
- Update cross-references if you rename anything.

**examples/**
- Show input, analysis, and generated prompt.
- Use placeholders for unknown details; never invent them.
- Keep prompts platform-neutral.

**tests/**
- State the input, expected behaviour, and which criteria apply.
- Log only results you actually observed.

## Reporting Results

When you record a test result, include the date, platform and model, the case ID, pass or fail, and brief notes. Do not generalise from one run to a guarantee.

## Safety

Do not submit content intended to bypass AI safety policies, produce deceptive material, or fabricate information. Such contributions will be declined.

## License

By contributing, you agree your contributions are licensed under the MIT License in `LICENSE`.
