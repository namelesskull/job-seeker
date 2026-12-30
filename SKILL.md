---
name: job-seeker
description: Generic end-to-end job seeking workflow for any field: immediately open the browser to Gmail and LinkedIn so the user sees whether they are logged in (or ask the user to import the browser via Browser options > Import), ask the user to upload a CV, audit the CV for ATS friendliness, search openings via LinkedIn posts and people search (candidates who are NOT open to work), verify the company, prefer applying through the official company career portal or email (avoid LinkedIn Jobs), then draft the application and submit only after explicit user confirmation. Use when the user asks to find jobs, apply for jobs, or prepare applications.
---

# Job Seeker

Generic job seeking flow for any field (not just software engineering). Paths in this skill are
relative to this skill directory; the workspace root is `../../..` and holds the user's CV.

## 0. Ground rules

- Never click **Send / Submit** until the user explicitly confirms the final draft and attachment
  (or final form fields).
- Do not fabricate qualifications, metrics, degrees, certifications, relocation willingness, work
  authorization, availability, or salary expectations.
- Every claim in an application must come from the uploaded CV or a fact confirmed by the user.
  If the user asks to add a skill that is not in the CV, add it to the email/form, say that the CV
  still does not list it, and do not silently edit the CV.
- Do not store passwords, tokens, or session data in this skill or its references.
- Communicate with the user in Indonesian, concise and clear.
- Only use the latest CV file uploaded by the user. Do not attach an older CV in the workspace
  unless the user asks for it.

References:
- `references/cv-ats-checklist.md` — ATS audit checklist.
- `references/search-and-apply-snippets.md` — browser login checks, LinkedIn posts/people search
  snippets, ATS endpoints, attachment upload, verification.
- `references/application-draft.md` — generic email/form draft template.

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

## 4. Find openings via LinkedIn posts and people search

Do not use the LinkedIn Jobs tab to apply (see application rules in step 5). Search sources:
**LinkedIn posts** and **people search**.

### 4a. Posts

- Search LinkedIn content search, filtered by `past-week`, sorted by `date_posted`.
- Generic queries based on the user's role/field + synonyms (e.g. `lowongan <role>`,
  `hiring <role>`, `lowongan <role> remote`, `hiring <role> <country>`). Adapt to the user's CV.
- Open the full post if truncated; extract company name, role, location, requirements, and how to
  apply (email/portal/link).
- Resolve short links (`lnkd.in`, `bit.ly`, etc.) with `curl -sL`.
- Verify recruiter emails (domain, MX) and confirm the opening is real.

### 4b. People search (candidates who are NOT open to work)

- Search for people with similar roles (not candidates flagged `#opentowork`) to discover relevant
  companies.
- Detect `open to work` / `#opentowork` from card text and photo alt text; **drop** candidates who
  are open to work.
- For each person: take their current company → visit the company website → find the careers page,
  official recruitment portal, or email.
- Verify the opening is live on the official career page/portal or the company's ATS (see ATS
  endpoints in `references/search-and-apply-snippets.md`). Do not let expired/closed postings slip
  through.

### 4c. Fit filter

For each role record: title, company, location/work mode (remote/hybrid/onsite), salary if listed,
key requirements, match vs gaps against the CV (including degree, seniority, language, and work
authorization requirements), and how to apply. Prioritize roles matching the user's remote/location
preferences and official portal/email application paths.

## 5. Shortlist and ask the user to pick

Present a compact shortlist (5–10 roles) as a table in Indonesian. Do not overstate fit; state
gaps or mismatches plainly. Include brief reasons for roles skipped. Wait for the user to choose
which role(s) to apply to.

## 6. Prefer applying via the official career portal or email

Priority order:
1. **Career portal on the company's official website** (including an ATS portal linked from the
   official career page).
2. **Email** (verified official/recruiter address).
3. LinkedIn Easy Apply / LinkedIn Jobs only as a last resort, and only if the user agrees; still
   prefer reporting via portal/email when available.

Avoid applying from LinkedIn Jobs. If the only listing found is on LinkedIn Jobs, first look for an
official application path on the company website; if none exists, tell the user about that
limitation before proceeding.

## 7. Draft the application

Create an email or form-answer draft matching the role and application channel (template in
`references/application-draft.md`).

- Any field: tailor the content to the user's profession; do not force software-engineering jargon.
- Use 2–3 evidence sentences from the CV (experience, relevant skills, 1–2 real achievements).
- For portal applications: prepare every form field (name, email, phone, location, eligibility/visa
  questions, CV upload, message/cover letter).
- For email: prepare To, Subject (`Application for <Job Title> - <Name>`), CV attachment, and body.
- If the posting asks for extras (e.g. portfolio link, project list, case study), ask the user for
  that data; never make it up.
- Flag anything that cannot be claimed yet (work authorization, relocation, availability, salary)
  and ask the user to confirm it.

## 8. Show the final draft, wait for explicit confirmation, then submit

Show the user:
- Email: To, Subject, Attachment (filename + size), Body.
- Portal: summary of all fields + message/cover letter + attachment.
- Closing question example: `Send now?` / `Submit application now?`

Proceed only after the user gives explicit confirmation after seeing the final draft. If the draft
changes, show it again and ask for confirmation again.

Submitting:
- Email: compose in Gmail, fill recipient, subject, body, attach the CV via the hidden file input;
  verify recipient, subject, attachment, and body; click Send; confirm it appears in Sent.
- Portal: fill the form, answer preliminary questions per the user's confirmation, upload the CV,
  submit, then verify the success page/confirmation and record the status.

After submitting, report to the user: company, role, application channel, attachment, time, and
status (success / in Sent / confirmation message). Include notes for any assumptions (e.g. visa
answer) or next steps (tests/assessments, check email/spam).
