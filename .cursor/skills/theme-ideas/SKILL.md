---
name: theme-ideas
description: Use only when the user explicitly invokes `/theme-ideas` or explicitly asks for app theme ideas for this assignment. Reads docs/theme-conditions.md and docs/research.md and proposes app themes that meet every condition, with an AI feature of one of the listed types at the core. Does not write code.
---

# Propose app themes

Use this skill only when the user explicitly calls `/theme-ideas` or explicitly asks for theme ideas.

**Do not write code.** Do not create files unless the user asks you to save the result.

## How to run it

### 1. Read the inputs

- `docs/theme-conditions.md` — the 9 conditions every theme must meet, the AI feature types, and what must not be the core feature
- `docs/research.md` — the business processes, pain points and judgement or planning work the user researched

If `docs/research.md` does not exist, stop and tell the user to do the research first.

### 2. Propose themes

Propose **3 themes** unless the user asks for a different number. Make them differ:

- **Each theme uses a different AI feature type** from "AI の機能の型" in `docs/theme-conditions.md`.
- Use a different business process from the research for each one where possible.
- Do not give the three themes the same shape (the same tables with only the names changed).

For each theme, write these items (in the user's language):

| Item                | Content                                                                                 |
| ------------------- | --------------------------------------------------------------------------------------- |
| Theme               | App name and a one-sentence description                                                 |
| Business process    | Which process from `docs/research.md` it handles                                        |
| User                | Who uses it (one kind of user)                                                          |
| AI feature type     | One type from "AI の機能の型"                                                           |
| AI feature          | Which registered data (2 or more tables) the app sends to the AI, and what comes back   |
| Why AI is needed    | Which pain point from `docs/research.md` it solves                                      |
| Business rules      | 2–3 rules of this business that the AI feature must follow, with numbers where possible |
| Data                | Candidate tables (3–5, including the users table)                                       |
| App-specific screen | The screen that uses the AI result (calendar, board, comparison table, preview, …)      |
| Screens             | Candidate screens (5–7, including log-in and sign-up)                                   |
| Conditions          | Conditions 1–9: met / not met, one line each                                            |

### 3. Rules for the AI feature

- The AI feature must be the core value of the app. If the app is still useful with the AI feature removed (just registering and listing data), it is not a valid theme.
- The AI feature must be one of the types in "AI の機能の型", and it must combine data the user registered in the app (2 or more tables). Text the user pastes in on the spot is not enough.
- Do not propose, as the core feature, anything listed under "中心の機能にしないもの": summarising, tidying or rewriting text the user typed (notes, daily reports, minutes, record summaries, handover notes), writing drafts of descriptions, emails or comments, or a chatbot / question answering. A memo or log app with an AI summary is not a valid theme.
- The AI result must be saved as separate fields and used on an app-specific screen, not only shown as a block of text.
- The feature must work with one call to a text-generation API: send text and structured data, get text or structured fields back. No images, audio, file uploads or external services.

### 4. Check before answering

For each theme, check the conditions yourself and be honest. If a theme does not meet a condition, fix the theme or replace it — do not mark it as met. Check that the three themes use three different AI feature types.

Remind the user to look at the shared theme list before deciding: if a theme with the same industry and the same AI feature type is already there, they choose another process or another type.

## Out of scope for this skill

- Choosing a theme for the user
- Writing requirements, design or code
- Researching on the web (that is done before this skill)
