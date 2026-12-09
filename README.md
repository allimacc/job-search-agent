# Job Search Assistant for Claude Code

Let an AI assistant do the job search: find new openings that actually match you, draft a tailored resume for each application, and keep track of where everything stands. It learns your preferences from your feedback, so the leads get better over time.

Built for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) in VS Code.

## What it does

| Task | Command | What you get |
|---|---|---|
| **Daily job search** | `/daily-job-search` | 5–10 new leads posted in the last 14 days, checked against your criteria and confirmed on the employer's own site. Catches (on-call, below your pay floor, management-heavy) are flagged, not hidden. |
| **Tailored resume** | `/draft-resume <job link>` | A resume built only from accomplishments you've confirmed, plus a list of gaps to prepare for in interviews. |
| **Application tracking** | `/track-applications` | A tracker that updates when you apply or hear back, and a quick status summary when you ask. |

## How it works

- **`CLAUDE.md`** holds the ground rules Claude follows on every task: ask instead of assuming, never overclaim your experience, verify every job before showing it, and keep your data private.
- **`.claude/skills/`** has one folder per task, with step-by-step instructions Claude follows when you run the command.
- **`private/`** holds your real information: resumes, search criteria, logs and tracker. Git ignores this folder, so it never ends up on GitHub.
- **Your feedback becomes memory.** When you say "too senior" or "I don't want to work in that industry," Claude writes it into your criteria file with the date. Tomorrow's search uses it.

## Setup

**You'll need:** VS Code, the Claude Code extension, and a Claude account. Git is optional unless you want your own copy on GitHub.

1. **Get the files.** Click **Code → Download ZIP** on this page (or clone it), unzip, and open the folder in VS Code.
2. **Create your private folder.** In the VS Code terminal:
   ```bash
   mkdir -p private/logs private/resumes/drafts private/job-descriptions
   cp config/search-criteria.example.md private/search-criteria.md
   cp templates/applications-tracker.md templates/resume-bullet-bank.md templates/job-sites.md private/
   cp templates/job-leads-log.md private/logs/
   ```
3. **Add your resumes.** Put past resumes and cover letters (any format) in `private/resumes/`.
4. **Fill in your criteria.** Open `private/search-criteria.md` and replace the `{{placeholders}}`: location and commute limits, salary floor, target titles, industries to prioritize or avoid.
5. **Add job sites.** List the boards and company career pages you want searched in `private/job-sites.md`.
6. **Build your bullet bank.** Ask Claude: *"Read my resumes in private/resumes and build my bullet bank in private/resume-bullet-bank.md. Ask me about anything unclear."* This is the most important step, because every resume is drafted from it.
7. **Run your first search:** `/daily-job-search`

> **Before every commit:** run `git status` and make sure nothing from `private/` is listed.

## Tips

- **Give feedback on every list.** "Good fit," "too management-heavy" and "skip this industry" are all useful. Feedback is how the search gets sharper.
- **Answer Claude's questions.** It asks before claiming a skill on your resume. Each answer is saved, so it only asks once.
- **Expect short lists some days.** The search is built to show nothing rather than pad the list with weak or expired jobs.
- **Job board dates aren't reliable.** Aggregators often show old jobs as new. The search double-checks each one on the employer's own site and tells you how it was confirmed.
- **Add sites as you go.** Claude will suggest new job boards, but it won't search them until you approve.

## Results (as of December 2026)

From my own search: **12 daily runs, 70 leads delivered, 9 applications**, each with its own tailored resume.

## About me

I'm Allison Hansen, a data and analytics professional with 20 years in nonprofit and advocacy organizations. I built this during my own job search to spend less time scrolling job boards and more time on applications that fit. [LinkedIn](https://www.linkedin.com/in/allison-hansen)

## License

MIT. Use it, change it, share it.