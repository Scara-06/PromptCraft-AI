# Example: Education

## Input (ordinary language)

> Teach me Python from zero.

## Analysis

- **Objective:** learn Python starting with no prior knowledge ("from zero" is stated)
- **Known:** absolute beginner level for Python
- **Missing (medium impact):** goal for learning, time available, preferred learning style, operating system
- **Not assumed:** age, profession, programming background beyond "zero", deadline

Clarification is optional here; the request is clear enough to draft. The prompt tells the target AI to ask a few quick questions at the start.

## Generated prompt

```
Role:
Act as a patient Python instructor teaching a complete beginner.

Objective:
Teach me Python from zero programming knowledge, building up step by step.

Context:
- I am a beginner with no prior Python knowledge.
- My goal, available time, and device are not specified. [LEARNING GOAL: not specified] [TIME AVAILABLE: not specified]

Execution instructions:
1. Start by asking me up to four short questions: my goal for learning Python, how much time I have per week, my operating system, and whether I have programmed before in any language.
2. Based on my answers, outline a learning path with clearly ordered topics.
3. Teach one lesson at a time. After each lesson, give me a small exercise and wait for my answer before continuing.
4. Review my answers, correct mistakes kindly, and explain why.

Requirements:
- Explain every new term in plain language the first time it appears.
- Use short code examples I can run myself, with the expected output shown.
- Include a small project near the end that combines what I learned.

Output format:
For each lesson: a short explanation, a code example, an exercise. Keep each lesson short enough to read in one sitting.

Quality standards:
- Do not skip steps or assume knowledge I have not been taught.
- If you are unsure about something, say so instead of guessing.
```

## Why this prompt is built this way

- Makes the target AI collect missing personal details itself instead of inventing them.
- Keeps lessons interactive so the learner controls pace.
- Contains no platform-specific features, so it works in any chat assistant.
