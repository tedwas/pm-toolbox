---
name: new-feature-brief
description: Writes a short Shape Up-style feature brief that reviewers can approve or turn down. Use when someone wants to pitch or propose a feature idea, asks for a Shape Up pitch or a feature brief, needs to scope a spike, or mentions rabbit holes or no-gos.
---

# New Feature Brief

A brief asks reviewers to decide whether an idea deserves a fixed amount of team time. It follows the five parts of a Shape Up pitch (problem, appetite, solution, rabbit holes and no-gos), with a short summary on top and success signals at the end. The same format works for a spike: the solution part then describes what we'll find out instead of what we'll build.

## 1. Get what you need

To write the brief you need:

- the company and product, and what the idea is
- the appetite: how long, and who
- why it matters: who has the problem and how we know
- the risks: unknowns, things that might not work, and other teams we'd rely on
- who is writing it

Use anything else the user offers, such as competitors, but don't ask for it.

If the message covers all of these, write the brief now.

If not, ask only for what's missing, no more than five questions in a message, starting with the company and the idea. Every question counts toward the five. If more than five things are missing, ask for the rest once the first answers come back. Don't ask about the date: use the one the user gives, otherwise today's date if you know it, otherwise `[needs input: date]`. Wait for the answers before writing.

If the user says not to ask, write it anyway, put `[needs input: ...]` where facts are missing, and list what's still open after the brief.

If the user gives you a draft or part of one to improve, work on just that, with no questions and no full brief unless they ask. Use only what the draft says: don't add facts, examples or placeholders for things it leaves out, and don't ask for more afterwards. Keep its intent. If it's exploring an idea, it shouldn't come back sounding like a promise to build.

## 2. Write it

Follow `references/template.md` unless the user gives you their own format.

- Only state facts the user gave you. Leave out customers, competitors, numbers, quotes or trends they didn't mention, including general industry figures you happen to know, or put `[needs input: ...]` in their place.
- Anything you suggest yourself is marked `[proposed: ...]`: a target, a time estimate for a rabbit hole, or a detail of the solution the user didn't describe. That includes every target under Success Signals the user didn't give, however obvious, such as "no failed checkouts".
- Short, plain sentences. No em dashes, no warm-up openers, no stock phrases, no hedge piled on hedge.
- Make the No-gos concrete enough for reviewers to judge whether the work fits the appetite.

## 3. Hand it back

For a full brief, name the file `[feature-name]-brief-[YYYY-MM-DD].md`, lowercase and hyphenated, such as `bulk-invoice-export-brief-2026-07-03.md`. Without a date, leave that part off.

Save it and give the path if you can write files. Otherwise put the whole brief in your reply and suggest the name.

End by asking whether anything should change before reviewers see it.
