---
name: job-seeker
description: Generic end-to-end job seeking workflow for any field: immediately open the browser to Gmail and LinkedIn so the user sees whether they are logged in (or ask the user to import the browser via Browser options > Import), ask the user to upload a CV, audit the CV for ATS friendliness, discover openings across job listing platforms (JobStreet, LinkedIn, Indeed, Glassdoor, remote boards, etc.) and LinkedIn posts/people search (candidates who are NOT open to work), verify each opening on the company's official careers page or ATS, never apply through job listing portals, apply only via the company's official career portal or email, auto-apply for strong matches without asking for confirmation first, and record every submitted application in application-log.md (check that log before applying to prevent duplicates). Use when the user asks to find jobs, apply for jobs, or prepare applications.
---

# Job Seeker

Generic job seeking flow for any field (not just software engineering). Paths in this skill are
relative to this skill directory; the workspace root is `../../..` and holds the user's CV.

## 0. Ground rules

- **Discovery vs. application:** job listing platforms (JobStreet/SEEK, LinkedIn Jobs, Indeed,
  Glassdoor, Wellfound, remote boards, etc.) are for **discovery only**. Never submit an
  application through them — no JobStreet Quick apply, no LinkedIn Easy Apply, no Indeed Apply, no
  board-hosted apply flow. Always apply through the company's official channel: a careers portal on
  the company's own website (or the ATS linked from it) or a verified official email.
- **Auto-apply for strong matches:** if a role is a strong match (definition below) and a live
  official channel exists, prepare and submit the application directly — do not ask the user to
  pick or confirm first. Report what was submitted, the channel, assumptions, and confirmation
  right after. Ask the user first only for stretch/ambiguous roles or when a mandatory
  credential/eligibility fact is missing.
- **Application log (mandatory):** `<workspace root>/application-log.md` is the single source of
  truth for jobs already applied to (portal or email). Read it before preparing any application;
  if the company/role (or domain/recipient email) is already listed, do not apply again unless the
  user explicitly confirms after seeing the existing entry. After every confirmed submission,
  append a row to the file immediately and verify the row was written (see step 8).
- **Strong match definition:** the role title and core stack/responsibilities match the CV;
  seniority is within reach (no hard requirement far above the candidate's experience);
  location/remote/work-authorization is compatible with the candidate's confirmed preferences; the
  posting is live on the official channel; and no blocking gap (required degree, license, language,
  residency, visa) applies.
- **Stretch/ambiguous roles** (gaps in required degree, years, stack, eligibility, or unclear
  official channel): list them for the user with gaps stated plainly; apply only if the user picks
  them.
- Do not fabricate qualifications, metrics, degrees, certifications, relocation willingness, work
  authorization, availability, or salary expectations.
- Every claim in an application must come from the uploaded CV or a fact confirmed by the user.
  If the user asks to add a skill that is not in the CV, add it to the email/form, say that the CV
  still does not list it, and do not silently edit the CV.
- For a strong-match application, fill required non-credential fields (expected salary, notice
  period, earliest start) from confirmed profile defaults. If none exist, use a conservative value
  consistent with the posting range/confirmed availability and flag the assumption in the final
  report.
- Do not store passwords, tokens, or session data in this skill or its references.
- Communicate with the user in Indonesian, concise and clear.
- Only use the latest CV file uploaded by the user. Do not attach an older CV in the workspace
  unless the user asks for it.

References:
- `references/cv-ats-checklist.md` — ATS audit checklist.
- `references/search-and-apply-snippets.md` — browser login checks, multi-platform job discovery,
  JobStreet/LinkedIn snippets, ATS endpoints, attachment upload, verification.
- `references/application-draft.md` — generic email/form draft template.
- `<workspace root>/application-log.md` — applied-jobs log; check before applying, update after
  submitting.

## 1. Prerequisite: ask the user to upload a CV first

Before searching for openings, make sure a CV exists.

1. Check the workspace root for the user's CV file.
2. If there is no clear CV file yet (or the user has not said which CV to use), **ask the user to
   upload the CV first**. Do not start searching before a CV is available.
3. Once available, verify the file:
   - `pdfinfo <file>` — page count, size, format.
   - `pdftotext -layout <file> -` — text is extractable (not a scan).
   - `pdffonts <file>` — embedded fonts.
   - Note the exact filename to use as the official attachment.
4. Briefly ask for the target if unclear: field/role, desired location (including remote),
   onsite/hybrid preference, countries of interest, and whether relocation/visa sponsorship is
   needed.

## 2. Open the browser and check Gmail/LinkedIn login as soon as the skill loads

When this skill is loaded, immediately open the browser and navigate to Gmail and LinkedIn so the
user can see whether they are logged in — do this before starting any research.

1. Open the browser tabs right away (reuse existing tabs or open new ones with
   `tools.browser.tabs.open`):
   - Gmail: `https://mail.google.com/mail/u/0/#inbox`
   - LinkedIn: `https://www.linkedin.com/feed/`
2. Wait for the pages to load, then take a snapshot (and/or screenshot) so the user can visually
   confirm the login state.
3. Verify login through elements that only appear when logged in:
   - Gmail: inbox is visible and the compose button (`Compose` / `Tulis`) is available.
   - LinkedIn: feed/profile is visible, account navigation is shown, or the page does not redirect
     to login.
4. Report the status to the user explicitly, e.g. `Gmail: sudah login` / `LinkedIn: belum login`.
5. If either is not logged in / no browser session exists:
   - **Ask the user to import the browser** via the browser menu: three dots at the top right of
     the browser → **Browser options** → **Import**.
   - Explain this brings over the logged-in Gmail/LinkedIn session from the user's browser.
   - Never ask for passwords or attempt to log in yourself, and never use another account.
6. If Gmail is not logged in, email cannot be sent from the user's account; offer portal/form
   applications only, or wait for the user to finish the browser import.

## 3. Audit the CV for ATS friendliness

Once the CV exists and the browser is ready, audit the CV before applying (details in
`references/cv-ats-checklist.md`).

Check at minimum:
- Text is machine-readable (`pdftotext` is not empty) and reading order is sensible.
- Single column; no tables, images, or text boxes holding key information.
- Standard, consistent headings (`Summary`, `Experience`, `Skills`, `Education`, etc.).
- Contact info as plain text in the body (name, email, phone, location, LinkedIn/portfolio).
- Consistent dates, concise bullet points, keywords matching the target role.
- No skill graphs/ratings, critical icons, or unusual fonts.
- Reasonable length (typically 1–2 pages); no dead links/domains.

If the CV is not ATS friendly or can be improved:
1. Share specific findings and offer a revision.
2. Ask for data you believe is missing: measurable achievements, relevant tools/skills,
   portfolio/GitHub/work links, certifications, unexplained employment gaps, profile summary, or
   other quantified achievements. Never invent replacements.
3. If the user agrees, revise the CV (create a new file / back up the old one first) and re-verify
   with `pdftotext`, `pdfinfo`, and `pdffonts` before using it to apply.

## 4. Find openings across job listing platforms and LinkedIn

Job boards and LinkedIn are for discovery. After finding a role, always resolve the company's
official careers page/ATS/email and verify the role is live there before applying (see step 6).

### 4a. Job listing platforms (JobStreet, LinkedIn Jobs, Indeed, Glassdoor, remote boards)

- Use board search with role keywords + synonyms from the CV, plus location/remote filters that
  match the candidate's preferences. Examples: JobStreet country sites (`sg.jobstreet.com`,
  `my.jobstreet.com`, `ph.jobstreet.com`, `id.jobstreet.com`, etc.), LinkedIn Jobs (search only),
  Indeed, Glassdoor, Wellfound, RemoteOK, Remotive, and similar boards.
- Extract per listing: job ID/URL, title, company, location/work mode, salary, posting age, key
  requirements, and board summary. Use the snippets in `references/search-and-apply-snippets.md`
  (JobStreet cards are `article[data-card-type="JobCard"]` with `data-job-id`; job detail is
  `https://<cc>.jobstreet.com/job/<id>`).
- Watch for location scope: treat country-only postings (e.g. "Philippines only", "Singapore
  candidates only") as ineligible when the candidate is based elsewhere unless the posting
  explicitly welcomes overseas remote candidates.
- Check the posting date and whether it is still open; ignore stale/expired listings.
- For each matched role, find the company's official website via web search or the listing's
  company link, then find its careers page/ATS. Verify the same role is live there (or find the
  official equivalent) before applying. **Never apply through the job board.**

### 4b. LinkedIn posts

- Search LinkedIn content search, filtered by `past-week`, sorted by `date_posted`.
- Generic queries based on the user's role/field + synonyms (e.g. `lowongan <role>`,
  `hiring <role>`, `lowongan <role> remote`, `hiring <role> <country>`). Adapt to the user's CV.
- Open the full post if truncated; extract company name, role, location, requirements, and how to
  apply (email/portal/link).
- Resolve short links (`lnkd.in`, `bit.ly`, etc.) with `curl -sL`.
- Verify recruiter emails (domain, MX) and confirm the opening is real.

### 4c. People search (candidates who are NOT open to work)

- Search for people with similar roles (not candidates flagged `#opentowork`) to discover relevant
  companies.
- Detect `open to work` / `#opentowork` from card text or photo alt text; **drop** candidates who
  are open to work.
- For each person: take their current company → visit the company website → find the careers page,
  official recruitment portal, or email.
- Verify the opening is live on the official career page/portal or the company's ATS (see ATS
  endpoints in `references/search-and-apply-snippets.md`). Do not let expired/closed postings slip
  through.

### 4d. Fit filter

For each role record: title, company, location/work mode (remote/hybrid/onsite), salary if listed,
key requirements, match vs gaps against the CV (including degree, seniority, language, and work
authorization requirements), official application channel, and whether it is a strong match.
Prioritize roles matching the user's remote/location preferences and official portal/email
application paths.

## 5. Route each role: auto-apply vs. shortlist

- **Strong matches with an official channel:** proceed directly to steps 6–8 and submit without
  asking the user first. Do not block on a reply. After submitting, report the result.
- **Stretch/ambiguous matches:** present a compact shortlist (up to 5–10 roles) as a table in
  Indonesian with role, company, location/remote, salary if listed, match evidence, gaps, and
  official careers URL. Do not overstate fit; state gaps plainly. Include brief reasons for roles
  skipped (board-only application, location-restricted, closed, etc.). Wait for the user to pick
  which stretch roles to apply to.
- Skip roles that have no official application channel, are closed, or are clearly ineligible
  (location/work-authorization restrictions); mention skipped roles briefly so the user knows why.

## 6. Apply via the official career portal or email only

Priority order:
1. **Career portal on the company's official website** (including an ATS portal linked from the
   official career page, e.g. Ashby, Lever, Greenhouse, Workable, Manatal/careers-page.com).
2. **Email** (verified official/recruiter address; confirm the domain/MX and that it comes from
   the company's site or the official posting).

Never use job-board apply flows (JobStreet Quick apply, LinkedIn Easy Apply/Jobs, Indeed Apply,
Glassdoor, etc.), even as a last resort. If the only listing is on a job board and the company has
no official careers page/ATS/email for it, skip the role and tell the user about the limitation.

**Duplicate check (mandatory before preparing any application):** read the workspace root
`application-log.md` and search it for the company name, domain, role title, and recipient email
(for example `grep -inE "<company>|<domain>|<role keyword>|<recipient email>"
application-log.md`). This file is the only duplicate record; do not search Gmail Sent. If any
matching entry exists, do not draft or submit another application. Report the existing entry
(date, role, channel, status) and ask whether the user wants a follow-up or is applying to a
different role at the same company; proceed only on explicit confirmation. See
`references/search-and-apply-snippets.md`.

## 7. Draft the application

Create an email or form-answer draft matching the role and application channel (template in
`references/application-draft.md`).

- Any field: tailor the content to the user's profession; do not force software-engineering jargon.
- Use 2–3 evidence sentences from the CV (experience, relevant skills, 1–2 real achievements).
- For portal applications: prepare every form field (name, email, phone, location, eligibility/visa
  questions, CV upload, message/cover letter, screening questions). For free-text/essay questions,
  answer from the CV and confirmed profile facts; do not invent projects, tools, incidents, or
  metrics.
- For email: prepare To, Subject (`Application for <Job Title> - <Name>`), CV attachment, and body.
- If the posting asks for extras (e.g. portfolio link, project list, case study) that the CV/profile
  does not contain, skip that optional extra or state plainly that no public link is available;
  never make up a URL.
- Use confirmed profile defaults for work authorization, relocation, availability, and salary; if a
  strong-match form requires an unknown non-credential field, use a conservative value within the
  posting range and record the assumption for the report.
- Flag anything that cannot be claimed yet (work authorization, relocation, availability, salary)
  in the final report.

## 8. Submit and report

- **Strong match (auto-apply):** verify all fields and attachment, submit directly, confirm the
  success message/URL, then report to the user.
- **Stretch/ambiguous role:** show the final draft (email: To, Subject, Attachment filename + size,
  Body; portal: summary of all fields + message + attachment) and wait for explicit confirmation
  after seeing it before submitting. If the draft changes, show it again and ask again.

Submitting:
- Email: first check `application-log.md` (step 6); if a previous application exists, stop and
  report it instead of sending. Otherwise compose in Gmail, fill recipient, subject, body, attach
  the latest CV via the hidden file input; verify recipient, subject, attachment, and body; click
  Send; confirm it appears in Sent.
- Portal: fill the form, answer preliminary questions per CV/confirmed profile (or per the user's
  confirmation for stretch roles), upload the CV, submit, then verify the success page/confirmation.

**Application log update (mandatory after every confirmed submission):** append one row to
`<workspace root>/application-log.md` using the existing table format:
`| YYYY-MM-DD | Company | Role | <official portal URL or email address> | Submitted / Sent | <CV file, assumptions, gaps> |`.
For email, do this only after the message is confirmed in Sent. Read the file back to confirm the
new row is present before reporting. Put blocked, not-yet-submitted drafts under
`## Pending drafts`, not in the table.

After submitting, report to the user:
- company, role, application channel (official careers URL or email), CV attachment, time, and
  status (success / in Sent / confirmation message);
- confirmation that the new row was added to `application-log.md`;
- for auto-applied strong matches, a short note of what was submitted, any assumptions (e.g. salary
  within the posted range, availability, work authorization), and gaps the user should be ready to
  explain;
- next steps (tests/assessments, check email/spam, interview prep).
