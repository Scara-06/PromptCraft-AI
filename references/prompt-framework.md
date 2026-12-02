# Prompt Framework

Defines the building blocks PromptCraft AI uses. Use only the sections that serve the task.

## The Ten Sections

| # | Section | Purpose | Include when |
|---|---|---|---|
| 1 | Role and expertise | Sets the perspective and depth of the answer | Domain expertise changes the answer |
| 2 | Primary objective | One clear sentence on the goal | Always |
| 3 | Background and context | Facts the AI cannot guess | The user supplied context |
| 4 | Detailed requirements | What the output must contain or do | Always for non-trivial tasks |
| 5 | Execution instructions | How to approach the work (steps, order, what to ask first) | Multi-step or ambiguous tasks |
| 6 | Technical constraints | Languages, versions, tools, limits, budgets | Technical or bounded tasks |
| 7 | Expected deliverables | What the AI hands back | Always |
| 8 | Output formatting | Structure, length, tone, file or code format | Format matters |
| 9 | Quality standards | What "good" means for this task | Quality bar is stated or implied by the task |
| 10 | Error and uncertainty handling | What to do when information is missing or unsure | Facts, data, or research are involved |

## Writing Rules

- **One instruction, one sentence.** Avoid stacked, hard-to-parse requirements.
- **Positive phrasing first.** Say what to do; add "do not" only for real risks.
- **Concrete over vague.** Replace "good", "professional", "modern" with a testable meaning if the user supplied one; otherwise leave it as the user's word or ask.
- **No invented specifics.** Unknown values become explicit placeholders such as `[BUSINESS TYPE: not specified]`.
- **Ask the AI to flag, not guess.** For missing inputs, tell the target AI to ask or state assumptions.
- **Keep it proportionate.** A simple request needs a short prompt. Complexity must earn its place.
- **Separate data from instructions.** Mark pasted content clearly (for example with labelled delimiters) so it is not mistaken for instructions.

## Template Skeleton

```
Role: [only if it helps]
Objective: [one sentence]
Context: [user-provided facts only]
Requirements:
- ...
Constraints:
- ...
Deliverables:
- ...
Output format: [structure, length, tone]
Quality standards:
- ...
If information is missing or you are unsure: [ask / state assumptions / flag clearly]
```

## Category Guidance

Categories are guidance, not a closed list. If a task fits none, derive sections from the framework above.

- **Programming**: language and version, existing code or stack, scope, tests, error handling, explain-vs-code-only, file structure. Ask the AI to state assumptions and to avoid inventing APIs or libraries.
- **Education**: learner level (only if provided), goal, time available, format (lessons, exercises, projects), how progress is checked.
- **Research and analysis**: question, scope, source expectations, citation rules (never fabricate citations), how to report uncertainty, structure of findings.
- **Business and management**: objective, audience, constraints (budget, time, team), decision to support, output format (memo, plan, table).
- **Content creation**: audience, channel, tone, length, key messages, calls to action, what to avoid.
- **Creative writing**: genre, point of view, tone, length, characters and setting as supplied, style references the user named. Leave creative choices open when the user did.
- **Image generation**: subject, setting, composition, style, lighting, colour, mood, aspect ratio, and exclusions. Prefer a descriptive paragraph; use platform-specific syntax only if the platform is named. Do not claim a prompt controls exact output.
- **Video generation**: subject and action, shot types and camera movement, scene order, duration, style, audio if relevant, consistency notes. Note that many video tools only support short clips; do not assume specific limits.
- **Automation**: trigger, inputs, steps, outputs, error handling, tools involved, what needs human approval. Do not assume integrations exist.
- **Engineering and technical projects**: requirements, constraints, standards, units, safety considerations, and deliverables (calculations, specs, diagrams). Ask the AI to state formulas and assumptions and flag anything needing professional verification.
- **Planning and problem-solving**: goal, constraints, resources, timeline, decision criteria, options to compare, output as steps or a decision matrix.

## When to Ask Instead of Draft

Ask first if a missing item would change the whole prompt, for example:

- the deliverable type is unknown ("make a website" with no purpose)
- the target audience or platform changes the approach
- two stated requirements conflict
- the user referenced an input (file, code, link) that is not provided

Otherwise draft the prompt with labelled assumptions.
