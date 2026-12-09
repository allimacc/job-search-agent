---
name: daily-job-search
description: Find 5-10 new, verified job leads that match the user's criteria and haven't been shown before. Use for the daily job list or whenever the user asks for new leads.
---

# Daily job search

## Before searching

1. Read `private/search-criteria.md` (location, pay floor, values, level, open questions).
2. Read `private/logs/job-leads-log.md` so nothing is repeated. Read `private/applications-tracker.md` so roles already applied to are never resurfaced.
3. Read `private/job-sites.md` for the sites to check and the notes on which ones work.
4. Set the window: postings from the last 14 days (or whatever the criteria file says).

## Searching

1. Work through the sites in `private/job-sites.md`, mission-driven boards first if the criteria say so.
2. Run a **local pass** as well as remote: employers within the commute radius named in the criteria file.
3. For each candidate role, check it against the criteria in this order — stop at the first failure:
   - Posted inside the window
   - Location / remote eligibility (including state eligibility for remote roles)
   - Pay floor and benefits (contract roles: minimum length)
   - Values / excluded industries
   - Level and type of role (IC vs. people management)
   - Skills fit against `private/resume-bullet-bank.md`

## Verifying (do not skip)

Aggregators (Built In, job-board mirrors, newsletters) often show expired jobs as "posted 2 days ago." Confirm each lead on the employer's own page. Public ATS APIs are usually faster and more reliable than the HTML pages:

- Greenhouse: `https://boards-api.greenhouse.io/v1/boards/<company>/jobs/<id>` — use `first_published`, not `updated_at`
- Lever: `https://api.lever.co/v0/postings/<company>?mode=json`
- Ashby: `https://api.ashbyhq.com/posting-api/job-board/<company>?includeCompensation=true` — `publishedAt`
- Workday: `/wday/cxs/<tenant>/<site>/jobs` — `startDate`

Record the verification level for each lead: *verified on employer site*, *employer page live but undated*, or *unverified*.

## Delivering

List 5-10 leads, best fit first. For each:

> **Title** — Employer (one-line description) — Location/remote — Pay + benefits — Posted date (how verified) — 1-line fit summary — **FLAG:** catches — link

Then, briefly:
- **Local pass:** what it found, even if nothing qualified
- **Near-misses:** strong roles that failed one rule, with the reason
- **Questions:** anything you need the user to decide

If fewer than 5 real leads exist, deliver fewer and say so.

## After delivering

1. Append today's run to `private/logs/job-leads-log.md`: delivered leads, near-misses, excluded roles (one line each with reason), and site notes (what failed, what was stale).
2. If you found a promising new job board, propose it — don't add it to `private/job-sites.md` until the user approves.
3. When the user reacts to leads, record the lesson in `private/search-criteria.md` under a dated "Feedback" heading.
