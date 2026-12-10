---
name: daily-job-search
description: Find 5-10 new, verified job leads that match the user's criteria and haven't been shown before. Use for the daily list or when asked for new leads.
---

# Daily job search

## Before
Read `private/search-criteria.md`, `private/logs/` (no repeats), `private/applications-tracker.md` (never resurface applied roles), and `private/job-sites.md`.

## Search
- Check every site in `job-sites.md`, plus a **local pass** for employers within the commute radius.
- Test each role in order, stopping at the first failure: posted in window → location → pay and benefits → values → level → skills fit.

## Verify
Confirm each lead on the employer's own site. ATS APIs are fastest:
- Greenhouse `boards-api.greenhouse.io/v1/boards/<co>/jobs/<id>` (use `first_published`)
- Lever `api.lever.co/v0/postings/<co>?mode=json`
- Ashby `api.ashbyhq.com/posting-api/job-board/<co>?includeCompensation=true` (`publishedAt`)
- Workday `/wday/cxs/<tenant>/<site>/jobs` (`startDate`)

Label each lead: *verified*, *live but undated*, or *unverified*.

## Deliver
Best fit first, one line each:
> **Title**, Employer (what they do), Location, Pay + benefits, Posted (how verified), why it fits, **FLAG:** catches, link

Then: local pass results (even if none), near-misses with reasons, and any questions.

## After
- Append the run to the leads log: delivered, near-misses, excluded (one line + reason), site notes.
- Propose new job boards; don't add them without approval.