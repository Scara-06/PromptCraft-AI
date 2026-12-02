# Example: Programming

## Input (ordinary language)

> Build an automated inventory management system.

## Analysis

- **Objective:** an automated inventory management system
- **Known:** it should be automated
- **Missing (high impact):** what is being stocked, scale, existing tools, preferred language or stack, who uses it, what "automated" means (alerts, reordering, syncing)
- **Not assumed:** industry, database, user interface, budget

## Clarifying questions (asked first)

1. What kind of inventory (e.g. retail goods, parts, supplies) and roughly how many items and locations?
2. What should be automated (low-stock alerts, reordering, stock counts, reports)?
3. Any required language, framework, or existing system to integrate with?
4. Who will use it and on what (web, desktop, command line)?

Reply "decide for me" to any question to have it left open and labelled as an assumption.

## Generated prompt (assuming the user answered "decide for me" on stack and scale)

```
Objective:
Design and build an automated inventory management system.

Context:
- The user has not specified the type of inventory, scale, users, or existing systems.
- [INVENTORY TYPE: not specified]
- [SCALE: not specified]
- [AUTOMATION SCOPE: not specified]

Execution instructions:
1. Before writing code, list the assumptions you are making about the missing details above and ask me to confirm or correct them.
2. After confirmation, propose a simple architecture and explain the choices briefly.
3. Then implement it in stages: data model, core operations (add, update, remove, search stock), automation features, and reporting.

Requirements:
- Track items with quantity and basic identifying details.
- Automate at least the tasks I confirm in step 1.
- Any other requirements: [PROVIDE OR LEAVE OPEN]

Technical constraints:
- Propose a stack, explain why, and ask me to confirm before building.
- Do not assume external integrations exist unless I confirm them.

Deliverables:
- Architecture summary
- Complete working code, organised by file
- Setup and run instructions
- A short list of limitations and suggested next steps

Output format:
Use headings for each stage. Put code in labelled code blocks, one per file.

Quality standards:
- Code should be readable and easy to run.
- Tell me how to check that it works.

If information is missing or you are unsure:
Ask before proceeding. Do not invent requirements, libraries, or APIs.
```

## Why this prompt is built this way

- Asks the target AI to confirm assumptions before coding, so nothing is silently invented.
- Stages the work so it fits within one model's practical limits.
- Uses plain text only, so it transfers between platforms.
