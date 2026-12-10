---
name: draft-resume
description: Draft a tailored resume and application answers for a specific job posting, using the bullet bank and the user's resume preferences. Use when the user decides to apply.
---

# Draft a tailored resume

## Before
- Save the full posting to `private/job-descriptions/<org>-<title>.md` (postings disappear; useful for interview prep).
- Read `private/resume-bullet-bank.md` and the Resume preferences and Confirmed facts in `private/search-criteria.md`.

## Draft
1. **Map the posting.** List must-haves and nice-to-haves; mark each strong match, partial, or gap.
2. **Ask about gaps** before writing. Record answers in the bullet bank.
3. **Pick and condense** the bullets that hit the must-haves (1-2 lines each), most relevant first.
4. **Apply preferences** from the criteria file (sections, length, naming).
5. **Check:** every claim traces to the bank; no hyper-specific counts or jargon strings.
6. **Check page count.** Render the draft to PDF with the formatting in the criteria file and report how many pages it runs. If it's over the limit, say by how much and suggest which bullets to cut. Don't shrink the font or margins below the preferences to make it fit.
7. **Save** to `private/resumes/drafts/` with a short note: page count, what's emphasized, gaps to prep for, choices to confirm.

## Application questions
- Check past answers first. Draft from confirmed facts, ~150-175 words, in the user's voice.
- Non-AI answers requested: the user writes; only flag gaps, typos, and grammar.
- Save approved answers to `private/application-answers.md` with question, employer, and date.

## After
Update the bullet bank with any approved wording or corrected facts. When the user applies, run `track-applications`.