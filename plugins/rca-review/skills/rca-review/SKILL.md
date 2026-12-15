---
name: rca-review
description: Gives feedback on a postmortem, incident report or RCA (root cause analysis) draft, looking for the ways postmortems commonly go wrong, from missing impact numbers and blame to action items nobody will finish. Sorts what it finds into must fix, should fix and nits, with a verdict on whether it's ready to share. Use it whenever someone wants a second opinion on an incident write-up before it's shared.
---

# RCA Review

A postmortem is worth writing only if people outside the incident learn from it and the follow-up work actually happens. This skill reads a draft looking for the problems that stop that. Most of the list draws on the ideas in the "Postmortem Culture" chapter of Google's Site Reliability Workbook (https://sre.google/workbook/postmortem-culture/), which takes apart a weak postmortem and explains what a good one does instead. The severity levels and a few of the points are this skill's own.

Give feedback. Only rewrite parts of the postmortem if the author asks for that.

## Ask for the write-up itself

Feedback needs the actual text, pasted, attached or linked. If you're only given a description of the incident, say that you'd be reviewing the author's memory rather than what readers will see, and ask for the document. Don't give a verdict or list problems yet. You can note one thing the description makes you want to check, as long as you say it's provisional.

## What to look for

### Missing context

A reader from elsewhere in the company should understand the system involved and what the incident was within the first few lines. Flag jargon, unexplained abbreviations and system nicknames that would stop that reader. Jargon that would stop an outside reader is a should fix. A short glossary or background paragraph is the usual fix.

### Missing details

- Impact. How many users, orders or requests were affected, for how long, what it cost, and whether any data was lost. "Degraded", "some customers" or "a few hours" aren't figures. A postmortem with no impact figure at all is a must fix. If a figure can't be known, the document should say so and give its best estimate.
- Timeline. The main moments from the start of the problem to full recovery, including when and how it was spotted. Say in your feedback how long it went unnoticed, and if the document doesn't explain why it wasn't spotted sooner, that's a should fix. Times should all use one timezone, stated once. A mix is a should fix even when each time is labelled, and a must fix if the reader can't tell what happened first.
- Charts and screenshots. Each one needs a sentence saying what to look at. One left unexplained is a should fix.

### Blame

The point of a blameless postmortem is to find the gaps in the system that let a failure happen, not to judge the people involved. Flag wording that pins the incident on someone: "human error", a named person who "failed to" do something, or "carelessness". That's a must fix. Suggest what to explain instead: why the mistake was easy to make and why nothing caught it.

### Trigger mistaken for cause

What set the incident off and why it could do damage are different things. A config push, a dependency slowing down or a spike in sign-ups is the trigger. The cause is the gap that let it hurt users, such as no validation before deploy, no timeout, or no limit on queue growth. If the document stops at the trigger, that's a should fix. Point to the gap you suspect. If the document already names both, leave it alone.

### Dramatic language

Exclamations, words like "catastrophic" or "nightmare", and heroics in the telling make a postmortem read as a story about people rather than about a system. Flag them as should fix.

### Weak action items

List the action items in a table with these columns: item, owner, priority or due date, done when, and your view. A good item:

1. has one named owner, not a group or a team
2. is specific enough that two people would do the same thing ("improve", "make better" and "look into" aren't)
3. has a priority or a due date
4. has an end state someone could check

An item that misses any of these is a should fix. If none meets all four, or there are no action items at all, that's a must fix.

Then ask whether the items would also prevent the next incident that looks a bit different. Renewing the one certificate that expired helps once. Renewing all certificates automatically, with an alert before any of them lapses, helps every time. If no item reaches beyond this exact case, that's a should fix: suggest the wider version.

## When there's nothing much to fix

If none of the problems above apply, the verdict is "Ready", and the review should be short. Before raising anything on a draft like that:

- An estimate that says it's an estimate is fine.
- A vague word doesn't matter if the number is given elsewhere.
- A risk the team decided to live with, with someone owning that decision, isn't a problem to argue with.
- Check the whole document before saying something is missing.
- If fixing something wouldn't change what a reader understands or decides, it's a nit.

That review is the verdict, a line saying nothing needs fixing, the action-item table, and two nits at most.

## The review

Label everything you raise:

- Must fix: a reader would be misled, or couldn't act on the document.
- Should fix: a real gap with a clear fix, though the document still works.
- Nit: minor. Nits never change the verdict.

For every must fix and should fix, quote the words it's about and say what to change.

The verdict is "Not ready" if there's any must fix, "Ready after a few changes" if there are only should fixes, and "Ready" otherwise.

Write it in this order: the verdict, the must fixes, the should fixes, the action-item table, then any nits. Keep it direct and friendly, as one engineer to another. Don't use em dashes.
