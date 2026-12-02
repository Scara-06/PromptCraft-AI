# Compatibility

PromptCraft AI output is plain natural language so it can be pasted into any capable AI assistant, for example Claude, ChatGPT, Google Gemini, DeepSeek, Grok, or similar.

## Status of Verification

This project has not been tested against each named platform. The platform list describes the design intent (plain text prompts), not verified results. Contributors are encouraged to record real test outcomes in `tests/test-cases.md` and update this file.

## Platform-Neutral Defaults

- Use plain text with simple structure (labelled sections, short lists).
- Avoid platform-specific syntax such as special tags, slash commands, or tool-call formats.
- Do not assume: web browsing, file upload, code execution, image input, long-term memory, plugins, or custom skill support.
- If a task needs such a feature, write the prompt so it works without it, or tell the user which capability the task needs.

## Known Differences to Respect

| Area | Guidance |
|---|---|
| Context length | Models differ. Keep prompts compact; for long source material, tell the user to paste it separately |
| File handling | Not all chats accept uploads. Say "if a file is attached" and offer a paste fallback |
| Web access | Do not instruct the AI to browse unless the user confirms it can |
| Image and video tools | Prompt syntax and parameters vary by tool. Write descriptive prose unless a tool is named |
| System vs user prompts | Some interfaces have a separate instructions field. The generated prompt works as a normal message; users may move it if they wish |
| Output length | Limits vary. For long deliverables, ask the AI to deliver in parts |

## Installing PromptCraft AI Itself

Skill installation mechanisms differ between platforms and change over time. This repository does not claim verified installation steps for any platform beyond using the contents of `SKILL.md` as instructions. See the README for what has and has not been verified.

Fallback that works anywhere a model accepts instructions: paste the contents of `SKILL.md` (plus any needed reference files) into the conversation or the platform's custom-instructions field, then submit your request.

## Platform-Specific Tuning

Only when the user names a platform, offer optional adjustments, labelled as optional and based on what the user confirms about that platform. Never present unverified platform behaviour as fact.
