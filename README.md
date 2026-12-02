# PromptCraft AI

**Think Naturally. Prompt Professionally.**

PromptCraft AI is an open-source, model-agnostic prompt-engineering skill. You describe what you want in ordinary language; it analyses the request and produces a structured, professional prompt you can review, edit, and approve before using it with any AI assistant.

> You bring the idea. PromptCraft AI engineers the instructions. Your AI brings the idea to life.

## Status

**Version 0.1.0 (early).** See `CHANGELOG.md`.

This is an early version. The skill is a set of written instructions (`SKILL.md`) with references, examples, and manual test cases. It has **not yet been tested** against any specific AI platform. See [Compatibility](#compatibility-and-limitations).

## Goals and Philosophy

- Make professional prompt engineering accessible without requiring prompt-engineering knowledge
- Keep the user in control: every prompt is shown in full and approved before use
- Never invent information the user did not provide
- Stay platform-neutral and free to use
- Prefer accuracy and simplicity over complexity
- Professional mode only; there is no beginner mode

## What It Does

- Understands natural language requests and identifies the real objective
- Detects missing information, ambiguity, and conflicting requirements
- Asks focused clarifying questions only when needed
- Generates structured prompts using only the sections the task needs
- Optimises existing prompts while preserving their intent
- Checks draft quality against ten criteria before presenting
- Lets you edit, regenerate, and approve the final prompt

It does **not** execute your underlying task. It produces the prompt; you decide when and where to use it.

## How It Works

1. **Detect mode**: generate a new prompt, optimise an existing one, or review one
2. **Analyse**: objective, category, context, requirements, constraints, output, audience, technical details
3. **Clarify**: ask only if a gap would change the prompt materially
4. **Draft**: build the prompt from the framework in `references/prompt-framework.md`
5. **Check**: apply `references/quality-checks.md` and fix weak areas
6. **Present**: show the complete prompt, key improvements, and assumptions
7. **Iterate**: edit, regenerate, or approve

No numeric quality scores are produced, and no results are guaranteed.

## Installation

Skill installation differs between platforms and changes over time, and **no platform-specific installation method has been verified for this repository.** Only the following universal method is documented:

**Manual method (any AI assistant that accepts text instructions)**

0. Get the files: download the repository as a ZIP from GitHub, or run `git clone https://github.com/Scara-06/PromptCraft-AI.git`.
1. Open `SKILL.md`.
2. Copy its contents (and, if you want fuller guidance, the files in `references/`).
3. Paste them into the conversation, or into the assistant's custom-instructions field if it has one.
4. Send your request in ordinary language.

If a platform offers a native skill or custom-instruction feature, consult that platform's current documentation. Contributors who verify an installation method are welcome to add it (see `CONTRIBUTING.md`).

## Usage

**Generate a prompt**

> Make a website for my business.

PromptCraft AI will ask a few focused questions, then present a prompt.

**Optimise a prompt**

> Improve this prompt: "Write about dogs."

PromptCraft AI will explain what was unclear, improve it without changing your intent, and list the changes.

**Review and approve**

After the prompt appears, you can ask to edit it, regenerate it, or approve it. Nothing is executed until you say so.

## Supported Use Cases

Not limited to a fixed list. Designed for:

- Programming and software development
- Education and teaching
- Research and analysis
- Business and management
- Content creation
- Creative writing
- Image generation
- Video generation
- Automation
- Engineering and technical projects
- Planning and problem-solving

## Compatibility and Limitations

- Output is plain natural language intended to be pasteable into assistants such as Claude, ChatGPT, Google Gemini, DeepSeek, and Grok. **This is design intent; it has not been verified on each platform.**
- Platforms differ in context length, file upload, web access, and tool support. The skill does not assume any of these.
- Image and video tools use different syntax and limits; default output is descriptive prose.
- A good prompt improves the odds of a good result but cannot guarantee one.
- Results depend on how well the host AI follows the instructions.
- There is no automated test runner; tests are manual (`tests/test-cases.md`).

## Repository Structure

```
PromptCraft-AI/
├── SKILL.md              Core skill instructions
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── references/
│   ├── prompt-framework.md
│   ├── quality-checks.md
│   └── compatibility.md
├── examples/
│   ├── coding.md
│   ├── education.md
│   ├── business.md
│   ├── research.md
│   ├── image-generation.md
│   └── video-generation.md
└── tests/
    └── test-cases.md
```

## Contributing

Contributions are welcome, especially real test results and verified installation steps. See `CONTRIBUTING.md`.

## License

MIT. See `LICENSE`.
