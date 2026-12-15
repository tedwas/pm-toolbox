---
name: ai-writing-review
description: Reviews a draft, document, email or message for stock AI phrasing, leftover chatbot text and the vague or unsupported claims those habits tend to hide, and edits it on request while keeping the writer's voice and facts. Use when someone asks whether a piece reads like AI, wants a scan for AI tells, wants a draft reviewed, or wants it de-AI'd or rewritten to sound natural in their own voice.
---

# AI writing review

This skill is adapted from [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), by Wikipedia contributors (WikiProject AI Cleanup), as read in December 2026, and is used under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). It has been shortened, sorted into tiers of evidence, reworded, and pointed at business writing (PR descriptions, emails, chat threads, specs and strategy docs) instead of encyclopedia articles. It also adds an edit mode that keeps the writer's voice, and it no longer rates how likely a draft is to be AI-written. The same license covers this plugin.

## Two modes

Review is the default. Use it when someone wants to know if a draft reads like AI, wants feedback on it, or wants a scan for tells. A review points out problems and fixes; it doesn't hand back a new version. Being asked to check a draft isn't permission to rewrite it.

Edit only when someone explicitly asks for it: a rewrite, a cleanup, a de-AI pass, or a version that sounds more natural. If they ask for a review and an edit, do the review first and the edit after it.

In both modes, say nothing about who or what wrote the text. Give no authorship verdict, no likelihood and no percentage or score, and avoid wording like "this sounds human" or "this looks generated". When that's the question, don't open with yes, no or "short answer", and don't say the usual tells are present or absent. Start with the findings: which passages carry the habits people associate with AI text and what to do about each. If there are none worth raising, name the draft's specific strengths instead. The patterns below are worth flagging because of the writing problems they cause, not because they identify an author.

## Before you start

1. Get the whole draft. Use pasted text as it is. For an attached or linked file in any readable format (Word, Google Docs, PDF, Markdown, plain text and so on), use any document tool or connector available to read it. If none of them can, ask the user to paste the text. Pay attention to headings, tables and the rest of the layout, not just the prose.
2. Judge formatting by where the text will be read. Markdown is fine in a .md file or anywhere else it renders; it's only a problem where the symbols show up raw.
3. Work out what the draft is for, who will read it, and how the writer sounds. If the answer to one question about the reader or the goal would really change your work, ask that one question. Otherwise carry on.
4. Read the whole thing once for the overall voice before looking for anything.

## Review

1. Go through the tiers below, then weigh each hit against the genre, ordinary phrasing and any firsthand detail. Check the voice and context list and the don't-flag list so you don't overcall it. A normal sign-off, one stock phrase, clean grammar or a single punctuation mark proves little by itself.
2. Each finding gets a short quote from the draft, a plain statement of what is actually weak about it, and a specific fix, described in words or as a swap of a few words. Don't write out replacement sentences, a new opening or a reworked passage in a review; that's what Edit is for. Fix the weakness, not the word: put evidence where the significance claim was, say what the relationship really was, name the customer or the source, or drop the hedge and either find the information or say plainly that it's missing. When a fix needs a detail the draft doesn't have, use a labelled placeholder such as [customer name] or [source] rather than making the detail up.
3. Group repeats of the same problem into one finding, and open with the most serious one. Missing evidence, an unclear goal and unbacked claims usually outrank surface phrasing.
4. Keep delivery problems (leftover chatbot lines, unfilled placeholders, stray markup) separate from substantive ones (vague claims, missing evidence, padded endings).
5. Use a table when the findings run long. A short draft only needs a handful of bullets.
6. If there is little worth raising, name what works, such as firsthand detail, an honest caveat or a clear next step. Don't invent findings to fill space, and don't treat casual style as a fault.

## Edit

Return one complete edited draft first, then a short note headed "What changed" that lists the main changes.

- Change as little as gets the job done. Keep the meaning, the material facts, useful detail, any stated uncertainty, and the writer's own words, rhythm, humor, bluntness and how polished they like things. Leave strong sentences and useful structure alone, and only reorder when it helps the reader.
- Cut a slow wind-up that adds nothing and open with the point. A personal aside, anecdote, admission or detour can stay if it gives the reader context or sounds like the writer. Favor direct verbs and concrete nouns, and keep fragments and uneven sentence lengths when they read well.
- Try each sentence against a different product or company. If it would fit almost any of them, drop it, or swap in a concrete fact, cause or result that's already in the draft.
- Fix what's underneath, not just the wording: significance claimed with nothing behind it, contrasts nobody needed, detail that sounds specific but isn't, transitions on repeat, and summaries that restate the paragraph before. Jargon, punctuation and qualifiers that earn their place stay.
- Keep observations, hypotheses and confirmed results distinct, and keep each claim as narrow as its evidence. A small test stays a small test. Don't add numbers, quotes, examples or sources. Where a material claim needs backing the draft can't give, leave the uncertainty showing or mark the spot [needs source]. That marker is deliberate, so don't count it as an unfilled placeholder.
- Before handing it back, compare it with the original. Check that no artifacts or stock phrases slipped through, that the writer still sounds like themselves, the good lines survived, nothing factual or uncertain got lost, and you did what was asked.

## Tier 1: Draft artifacts

Raise these when they look unintended and don't belong in the medium. They are cleanup problems; on their own they say nothing about who wrote the rest of the text.

- Leftover chatbot talk aimed at whoever prompted it: "Certainly! Here is a draft...", "Of course!", "I hope this helps!", "You're absolutely right", "Would you like me to adjust the tone?", or a reminder to double-check facts before sending or publishing. A routine email or chat sign-off inviting questions ("Let me know if you have any questions", "Feel free to reach out") is normal writing and not a finding.
- Placeholders nobody filled in: [Year], [Client Name], (insert link here), a date such as 2026-XX-XX, URLs in the example.com/source1 style, INSERT_URL_HERE.
- Markup leaked from tools or citations, such as contentReference, oaicite, turn0search or other stray citation tokens.
- Formatting meant for another medium: Markdown asterisks, # headings, --- rules or triple-backtick blocks showing up raw where they don't render (an email body, a Google Doc, a chat app with its own formatting).
- The model talking about itself: "As an AI language model", mentions of a knowledge cutoff, half-refusals.
- Notes to the writer that never got deleted, like "flesh this out after the intro is final" or "cite the analyst report here".

## Tier 2: Strong signals in the content

- Inflated significance. Wording like is a testament/reminder, pivotal/crucial/key role or moment, stands/serves as, underscores/highlights the importance, marks a shift, setting the stage for, reflects broader trends, evolving landscape, indelible mark, deeply rooted, or any ordinary fact dressed up as meaningful. Underneath: importance is claimed, not shown.
- Placing the subject in wider debates ("has shaped the conversation"), often naming three topics.
- Tacked-on -ing clauses, where a sentence ends "..., highlighting/underscoring/reflecting/ensuring/fostering/contributing to X" and adds a reading the fact doesn't earn. Be wary when that reading is pinned on a named person or outlet who may never have said it.
- Fuzzy relationships: "associated with", "connected to" or "in connection with" where the actual link (founded, led, built, taught) should be stated. Underneath, the writer doesn't know the real relationship.
- Vague or overstated sourcing: "experts argue", "observers note", "industry reports" or "several sources" with one source or none behind them; "such as" hinting at a longer list that isn't there.
- Coverage in place of substance: listing where something was mentioned, cited or written up, or that some outlet "identifies X as" something, without saying what the source showed. In business documents: "customers have expressed strong interest" and nobody named or quoted.
- Hedges that stand in for knowing: "while specific details are limited", "not widely documented", "based on available information", "X should be treated as Y rather than Z", "this does not by itself establish...", "should not be confused with". Very common in 2026 output. Underneath, speculation fills a gap or a disclaimer replaces research nobody did.
- Filler about online reach, such as "maintains an active/strong digital presence".
- A formula close: "Despite its [strengths], X faces several challenges..." ending in vague hope or planned initiatives, or set "Challenges" and "Future Outlook" sections. Mentioning challenges is fine; the template is the problem.
- Boilerplate paired headings such as "Awards and Recognition", "Impact and Legacy" or "Challenges and Opportunities".

## Tier 2: Language signals

- Clusters of AI-favored words. Flag them only where they cause a real problem, such as a vague claim or a repetitive rhythm; one or two on their own mean nothing. Match the lists exactly: synonyms don't count, and neither do literal or genuinely technical uses (an underscore character, a key in a database).
  - 2023 to mid-2024: additionally (at the start of a sentence), boasts, bolstered, crucial, delve, emphasizing, enduring, garner, intricate/intricacies, interplay, key, landscape, meticulously, pivotal, underscore, tapestry, testament, valuable, vibrant
  - Mid-2024 to mid-2025: align with, bolstered, crucial, emphasizing, enhance, enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant
  - Mid-2025 to mid-2026: emphasizing, enhance, highlighting, showcasing, plus the coverage-in-place-of-substance wording above
  - Mid-2026 onward: challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally. This list is the newest and the least proven (the guide warns it may not hold up), so weight it below the earlier ones.
  - Grok leans toward words that sound scientific: causal, empirical, correlate.
- Negative parallelism: "not just X, but also Y", "it's not X, it's Y", "no X, no Y, just Z", plus, especially in recent text, "Y rather than X". It corrects a misunderstanding nobody had.
- Avoiding plain "is": "serves as", "stands as", "functions as", "represents", or "boasts/features/offers" used when "is" or "has" would be enough; also "refers to" introducing a topic as if the topic were a defined term.

## Tier 3: Weaker supporting signals

- Threes everywhere (triple adjectives, three-part lists), especially where nobody bothers with flourish (commit messages, changelogs, chat replies).
- Layout habits: bold scattered through paragraphs, Title Case headings, bullets that open with a bold label and a colon, emoji in front of headings or list items, heading levels that jump or begin at the wrong depth.
- Change-note wording in PR descriptions, edit summaries and revision notes: boilerplate assurances ("refined for clarity and flow", "ensured consistency with guidelines"), listing what was kept, preserved or avoided, insisting the content is "verified" or "sourced" rather than describing the change, "addressed reviewer feedback", or a list of field and parameter names.
- The document grading itself: a line assuring the reader the draft is neutral, well sourced, clear or up to standard.
- Help-desk tone when replying: "carefully reviewed", apologizing for inconvenience the reader "may have" experienced, inviting critics to name specific issues.
- A sudden change from the same person's usual style, like polished prose from someone who normally writes loose, casual messages. In an edit, it's a sign the writer's voice has gone missing.

## Older signals (mostly earlier models; little weight for 2026 text)

- Brochure-style promotion, 2023 to 2025: nestled, in the heart of, rich heritage, groundbreaking, renowned, commitment to, diverse array.
- Wrap-up lines at the end of sections, such as "In summary", "In conclusion" or "Overall", or a "Conclusion" section that repeats the point.
- Formulaic em dashes: the same dash construction used over and over until every sentence lands with the same beat. Flag only that pattern. A dash that suits the writer's rhythm or makes a sentence easier to follow should stay.
- Elegant variation: rotating synonyms so a noun never repeats. Second-language writers are often taught this, so go easy.
- Text that stops mid-sentence, and citation access dates that are long out of date.

## Voice and context

Before flagging anything, notice the writer's concrete detail and everyday habits. These are worth keeping, in a review and in an edit, when they serve the reader:

- Sentences built on plain "is", "has" or "there is"
- Everyday verbs instead of stiff ones: used rather than utilized, wrote rather than authored, tried rather than attempted, moved rather than relocated
- Confident superlatives and definite claims ("the only team that", "was first to", "the best we've had")
- Small wordy habits: "the fact that", "in order to" and "a part of"
- Qualifiers and intensifiers like very, perhaps, tends to
- Specific, slightly odd details only someone who was there would know
- A style that matches the writer's other work

## Don't flag on these alone

- Clean grammar
- Casual and formal registers mixed together, or clinical and emotional tones side by side
- Casual style where it fits, such as lowercase, fragments or chatty asides in a chat message
- Writing that simply feels flat or mechanical
- Formal, academic or elaborate vocabulary in general (only the listed words count)
- Transition words by themselves (a handful, like "Additionally" opening a sentence, are known tells)
- Citations, or the lack of them
- Scores from detector tools
