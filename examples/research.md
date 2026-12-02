# Example: Research and Analysis

## Input (ordinary language)

> Analyse this Excel file and find important trends.

## Analysis

- **Objective:** find important trends in a spreadsheet
- **Known:** a spreadsheet exists; user wants trends
- **Missing:** the file itself is not provided, its subject, the question behind "important", time period, preferred output
- **Not assumed:** what the data contains, which columns matter, any business context

Important: the file is not in the request. PromptCraft AI does not analyse it. It writes a prompt for the user to use with an AI that can accept the file or pasted data.

## Clarifying questions

1. What does the data represent (sales, survey results, measurements)?
2. What decision or question should the trends help with?
3. Can your AI tool accept file uploads, or will you paste the data?

## Generated prompt

```
Objective:
Analyse the data I provide and identify the most important trends.

Context:
- Data subject: [DESCRIBE THE DATA]
- Purpose of the analysis: [QUESTION OR DECISION]
- Data will be provided as: [ATTACHED FILE or PASTED TEXT]

Execution instructions:
1. First, confirm that you can read the data. If you cannot access an attached file, tell me and ask me to paste the data instead.
2. Summarise the structure: columns, row count, and any obvious data-quality problems (blanks, duplicates, inconsistent formats).
3. Identify trends that are supported by the data, such as changes over time, groups that differ, and relationships between columns.
4. For each trend, state the evidence (values or comparisons) and how confident you are.

Requirements:
- Distinguish clearly between what the data shows and your interpretation.
- Do not claim causes the data cannot support.
- Note limitations such as small sample size or missing values.

Deliverables:
- Short summary of the data
- A ranked list of the most important trends with supporting evidence
- Data-quality issues found
- Suggested follow-up questions or analyses

Output format:
Headings for each deliverable. Use tables for numeric comparisons. Keep the summary brief.

Error and uncertainty handling:
If something is unclear or the data is insufficient, say so and ask me. Do not fabricate numbers.
```

## Why this prompt is built this way

- Handles the missing file honestly instead of pretending to see it.
- Separates evidence from interpretation, which reduces overstated conclusions.
- Provides a paste fallback for platforms without file upload.
