---
name: draft-resume
description: Draft a tailored resume (and optionally application answers) for a specific job posting, using the bullet bank and the user's resume preferences. Use when the user decides to apply.
---

# Draft a tailored resume

## Inputs

- The job posting (link or pasted text). Save the full description to `private/job-descriptions/,<YYYY><MM><org>-<title>.md` — postings disappear, and you'll want it for interview prep.
- `private/resume-bullet-bank.md` — the only source of accomplishments.
- `private/search-criteria.md` → "Resume preferences" and "Confirmed facts" sections.
- The most recent resume in `private/resumes/` for layout and tone only.

## Steps

1. **Map the posting.** List the job's must-haves and nice-to-haves. Mark each as *strong match*, *partial*, or *gap* against the bullet bank.
2. **Ask about gaps before writing.** If a requirement might match something not in the bank, ask the user ("Have you worked with star schemas?"). Record the answer in the bank.
3. **Pick bullets.** Choose the bank bullets that hit the must-haves; condense each to 1-2 lines. Reorder so the most relevant work leads each section.
4. **Apply the user's preferences** (from the criteria file), e.g. section order, page limit, no summary, job titles as held, reverse-chronological order, file naming.
5. **Check for overclaiming.** Every claim must trace to a bank bullet or a confirmed fact. In-progress work stays "building," not "built."
6. **Check for "sounds like AI."** Cut hyper-specific counts and strings of technical jargon. Tool names only in the skills line.
7. **Deliver** the draft to `private/resumes/drafts/<Name> Resume <Org> <YYMM>.md` (or the format the user prefers), plus a short note: what you emphasized, gaps the user should be ready to discuss, and any choices to confirm.

## Application questions

- Check past answers first (`private/application-answers.md`) for anything reusable.
- If the employer asks for non-AI answers: the user writes; you only list what's missing, typos and grammar.
- Otherwise draft from confirmed facts only, ~150-175 words, in the user's voice, and list the details for them to confirm.
- Save approved answers to `private/application-answers.md` with the question, employer, and date.

## After

When the user approves wording or corrects a fact, update the bullet bank so the next resume starts from the improved version. Then run the `track-applications` skill once they apply.
