# Ted's PM Toolbox

Reusable AI skills and plugins for product managers. Examples and evals use fictional scenarios.

![One product manager at a desk, with four more hats on a rack above research notes, a wireframe, a systems diagram, and a chart](assets/pm-many-hats-wide_2026-12-14.jpg)

## Skills

Each skill has its own section below covering how to install and use it.

| Skill | What it does | Command |
| --- | --- | --- |
| [Brutally Honest Advisor](#brutally-honest-advisor) | Direct, evidence-based critique of a product plan, work decision, or career bet | `/brutally-honest-advisor:brutal` |
| [Root Cause Analysis (RCA) Review](#rca-review) | Flags the ways a postmortem or root cause analysis commonly goes wrong | `/rca-review:review` |
| [Weekly Competitor Briefing](#weekly-competitor-briefing) | Weekly competitor news report with implications for your company, ready to forward | `/weekly-competitor-briefing:brief` |
| [AI Writing Review](#ai-writing-review) | Review a draft for vague claims and stock phrasing, or get an edit that keeps your voice | `/ai-writing-review:check` |
| [New Feature Brief](#new-feature-brief) | Shape Up-style brief for a feature idea, built from a short interview | `/new-feature-brief:draft` |
| [Meeting Workflow](#meeting-workflow) | Meeting prep, follow-up drafts, team recaps, and action items | `/meeting-workflow:prep`, `/meeting-workflow:follow-up` |

## Brutally Honest Advisor

Get a direct, evidence-based critique of a product plan, work decision, or career bet.

- [Skill instructions](plugins/brutally-honest-advisor/skills/brutally-honest-advisor/SKILL.md)
- [Five eval cases and pass criteria](plugins/brutally-honest-advisor/skills/brutally-honest-advisor/evals/evals.json)

### Claude Code

With repository access, add the marketplace and install the plugin. You can also add the marketplace from a local checkout.

```text
/plugin marketplace add tedwas/pm-toolbox
/plugin install brutally-honest-advisor@pm-toolbox
```

Ask Claude to poke holes in a plan or invoke `/brutally-honest-advisor:brutal` with the situation.

### ChatGPT

Paste the instructions from `SKILL.md` into a conversation. Then describe the situation, what you want to achieve, and what has happened so far.

### Run the evals

Run each prompt in a fresh conversation with the skill instructions loaded. Save the model name, date, outputs, and assertion-level results. For a baseline, repeat with the same model and prompts in fresh conversations without the skill instructions.

## RCA Review

Have your postmortem or root cause analysis reviewed before leadership sees it. The review looks for the kinds of problems that the ["Postmortem Culture" chapter](https://sre.google/workbook/postmortem-culture/) of Google's Site Reliability Workbook warns about, such as missing context, missing impact figures, blame, dramatic language and weak action items. It sorts what it finds into must fix, should fix and nits, and quotes the text behind everything that needs fixing. A strong postmortem gets a short review.

- [Skill instructions](plugins/rca-review/skills/rca-review/SKILL.md)
- [Four eval cases and pass criteria](plugins/rca-review/skills/rca-review/evals/evals.json)

### Claude Code

With repository access, add the marketplace and install the plugin. You can also add the marketplace from a local checkout.

```text
/plugin marketplace add tedwas/pm-toolbox
/plugin install rca-review@pm-toolbox
```

Ask Claude to review a postmortem, or invoke `/rca-review:review` with the document or a link to it.

### ChatGPT

Paste the instructions from `SKILL.md` into a conversation, then paste the postmortem.

### Run the evals

Run them the same way as the advisor evals above.

## Weekly Competitor Briefing

Get a skimmable weekly report on what your competitors launched, priced, bought, raised, or announced, with implications for your company and suggested follow-ups. It reads like an analyst wrote it, flags anything unconfirmed right where it comes up, and can save the report as a formatted email draft when you ask or have saved recipients.

- [Skill instructions](plugins/weekly-competitor-briefing/skills/weekly-competitor-briefing/SKILL.md)
- [Five eval cases and pass criteria](plugins/weekly-competitor-briefing/skills/weekly-competitor-briefing/evals/evals.json)

### Claude Code

With repository access, add the marketplace and install the plugin. You can also add the marketplace from a local checkout.

```text
/plugin marketplace add tedwas/pm-toolbox
/plugin install weekly-competitor-briefing@pm-toolbox
```

Run `/weekly-competitor-briefing:brief`. The first time, it asks for any of your company, market, and competitors you didn't include, saves them to `~/.claude/weekly-competitor-briefing.md`, and writes the report. After that it just runs.

To change your details, just ask in chat, for example "add Acme to my competitors", or use the settings command:

```text
/weekly-competitor-briefing:settings add Acme, remove Keel Pay
/weekly-competitor-briefing:settings always send it to product@example.com
/weekly-competitor-briefing:settings
```

The last one shows your current settings. You never need to open the settings file, but it holds your company, market, competitor list, and any recipient emails in plain text, so leave it out of any public dotfiles repo.

To get the report every week, use a local scheduled task (for example in the Claude desktop app), since cloud runs can't see the settings file. For a cloud schedule, put your company, market, and competitors in the scheduled prompt. It works best with web search on, and with an email connector if you want a draft.

### Claude.ai, Cowork, and ChatGPT

Install the skill, or in ChatGPT paste the instructions from `SKILL.md` into a conversation with web search on. Then ask for a briefing and answer its questions. These apps can't keep the settings file between sessions, so if the app has a memory feature the skill can use, it offers to remember your details there. Otherwise it asks once per conversation.

### Run the evals

Run them the same way as the advisor evals above. They use fictional companies and supplied news, so they don't need web search. Run them without project or personal instructions loaded, and with no email connector. Each case expects no settings file, so move `~/.claude/weekly-competitor-briefing.md` aside before you start and delete any file a case creates before running the next one.

## AI Writing Review

Get a review of a draft, email or message that points out vague or unbacked claims, padding, stock phrasing and leftover chatbot text, with a short quote and a concrete fix for each. It doesn't guess who wrote the draft or give a score. Ask for an edit and you get the full revised draft back, with the writer's facts, caveats and voice kept, plus a short note on what changed. It adapts Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide to business writing, so unlike the rest of this repo it's shared under CC BY-SA 4.0.

- [Skill instructions](plugins/ai-writing-review/skills/ai-writing-review/SKILL.md)
- [Six eval cases and pass criteria](plugins/ai-writing-review/skills/ai-writing-review/evals/evals.json)

### Claude Code

With repository access, add the marketplace and install the plugin. You can also add the marketplace from a local checkout.

```text
/plugin marketplace add tedwas/pm-toolbox
/plugin install ai-writing-review@pm-toolbox
```

Run `/ai-writing-review:check` with the draft to get a review. Say you want it edited if you'd like a rewrite, or just ask Claude to edit the draft.

### Claude.ai and ChatGPT

Paste the instructions from `SKILL.md` into a conversation, then paste, attach or link the draft and ask for a review or an edit. It works on Word, Google Docs, Markdown, PDFs and other formats the assistant can read. In Claude.ai, you can also zip the plugin's `skills/ai-writing-review` folder and upload it as a skill.

### Run the evals

Run them the same way as the advisor evals above, without project or personal instructions loaded, since writing rules there can help the baseline.

## New Feature Brief

Turn a feature idea into a Shape Up-style brief for whoever decides what gets built next. It interviews you for the missing details, such as the appetite, who has the problem, and the risks, then writes a short brief covering the problem and the evidence for it, the appetite, a rough solution, the rabbit holes, and what's deliberately left out. If you skip the questions, it marks the gaps instead of making things up.

- [Skill instructions](plugins/new-feature-brief/skills/new-feature-brief/SKILL.md)
- [Brief template](plugins/new-feature-brief/skills/new-feature-brief/references/template.md)
- [Four eval cases and pass criteria](plugins/new-feature-brief/skills/new-feature-brief/evals/evals.json)

### Claude Code

With repository access, add the marketplace and install the plugin. You can also add the marketplace from a local checkout.

```text
/plugin marketplace add tedwas/pm-toolbox
/plugin install new-feature-brief@pm-toolbox
```

Ask Claude for a feature brief, or invoke `/new-feature-brief:draft` with your idea.

### Claude.ai and ChatGPT

Paste the instructions from `SKILL.md` and the template from `references/template.md` into a conversation, then describe the feature. In Claude.ai, you can also zip the plugin's `skills/new-feature-brief` folder, including its `references` folder, and upload it as a skill.

### Run the evals

Run them the same way as the advisor evals above, with the template added to the skill instructions, no file tools so the brief appears in the response, and no project or personal instructions loaded.

## Meeting Workflow

Before a meeting, build a brief, agenda, and attendee notes from the context you have. Afterward, turn notes or a transcript into a follow-up draft, team recap, and action list. Ask for the full workflow or just the output you need.

Use pasted text, screenshots, attachments, or links from whichever calendar, document, or meeting app you use. Drafts work without integrations. If a file or link is inaccessible, paste the relevant excerpt. Sending, posting, task creation, and scheduling are optional and require an explicit request and available access.

- [Skill instructions](plugins/meeting-workflow/skills/meeting-workflow/SKILL.md)
- [Five eval cases and pass criteria](plugins/meeting-workflow/skills/meeting-workflow/evals/evals.json)

### Claude Code

With repository access, add the marketplace and install the plugin. You can also add the marketplace from a local checkout.

```text
/plugin marketplace add tedwas/pm-toolbox
/plugin install meeting-workflow@pm-toolbox
```

Use `/meeting-workflow:prep` with an invite or a meeting goal. Use `/meeting-workflow:follow-up` with meeting notes or a transcript.

### Claude.ai and ChatGPT

Paste the instructions from `SKILL.md` into a conversation, then share the meeting material and say what you want to produce. In Claude.ai, you can also zip the plugin's `skills/meeting-workflow` folder and upload it as a skill.

### Run the evals

Run them the same way as the advisor evals above, without project or personal instructions loaded, and with no calendar, email or chat tools connected, so the drafts appear in the response.

## License

[MIT](LICENSE), except AI Writing Review, which is adapted from Wikipedia and shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) like its source. See its [NOTICE](plugins/ai-writing-review/NOTICE).
