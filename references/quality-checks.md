# Quality Checks

Run these checks silently on every draft before presenting it. Fix failures first. Do not output numeric scores or percentages, and do not claim the prompt will guarantee a result.

## The Ten Checks

| # | Check | Question to ask | Common fix |
|---|---|---|---|
| 1 | Clarity | Could two readers interpret any instruction differently? | Replace vague words with the user's own concrete terms; split compound sentences |
| 2 | Completeness | Does the target AI have what it needs to start? | Add missing sections, placeholders, or a "ask me first" instruction |
| 3 | Accuracy of intent | Does the prompt do what the user meant, nothing more? | Remove added goals; restore dropped requirements |
| 4 | Context relevance | Is every context line useful and user-supplied? | Delete filler; remove anything invented |
| 5 | Requirement coverage | Is every stated requirement present? | Cross-check against the original request line by line |
| 6 | Constraint consistency | Do any requirements conflict? | Surface the conflict to the user; do not silently choose |
| 7 | Output specification | Is the deliverable and format clear? | State format, length, structure, and what to hand back |
| 8 | Practical feasibility | Can a typical AI do this in one response or session? | Split into stages; flag tasks needing tools or files the AI may lack |
| 9 | Platform compatibility | Does it rely on a feature not every platform has? | Rephrase in plain language; see `compatibility.md` |
| 10 | Unnecessary complexity | Is any part longer than the task justifies? | Cut padding, redundant roles, and stacked rules |

## Intent Audit (check 3 and 5)

1. List every requirement in the user's original text.
2. Confirm each appears in the prompt.
3. List everything in the prompt not traceable to the user's text. Each item must be either a structural instruction (format, uncertainty handling) or a labelled assumption/placeholder. Remove anything else.

## Red Flags

- Invented audience, budget, brand name, tech stack, or deadline
- "Best", "perfect", "world-class" with no measurable meaning
- Instructions that require tools the user never mentioned (web browsing, file access, code execution)
- Role stacking ("act as an expert developer, designer, and marketer") without need
- Requests for fabricated citations, statistics, or sources
- Anything that tries to override a model's safety behaviour
- A prompt longer than the original need justifies

## Reporting Results to the User

Describe checks in plain language, for example "Checked requirement coverage against your request; two items left as placeholders." Never write "Quality score: 9/10" or similar.

## Limits

These checks reduce common prompt problems. They cannot predict how any specific model will respond. Say so if the user asks about guarantees.
