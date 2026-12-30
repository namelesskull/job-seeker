# CV ATS Checklist

Use this to audit a CV before searching/applying. ATS (Applicant Tracking System) reads text, not
visual design. All findings must be specific and actionable.

## Quick checks

```bash
pdfinfo "<cv-file>.pdf"
pdftotext -layout "<cv-file>.pdf" -
pdffonts "<cv-file>.pdf"
```

- Empty/garbled `pdftotext` output → likely a scan/image or a multi-column layout that parses badly.
- Check extraction order: name, contact, experience, and education should read in a sensible order.
- Check links (`pdftotext`/`strings` or PDF metadata) for dead domains.

## Checklist

- [ ] One main column; reading order top-to-bottom, left-to-right.
- [ ] Real text (not images) for all important content.
- [ ] No tables, text boxes, important header/footer content, or side-by-side columns.
- [ ] Standard headings: Summary/Professional Summary, Skills, Work Experience/Experience,
      Education, Projects/Certifications (as relevant).
- [ ] Name, email, phone, location, and LinkedIn/portfolio are plain text, not icons/logos.
- [ ] Consistent dates (e.g. `Month YYYY - Month YYYY`) with no typos.
- [ ] Concise bullets starting with action verbs, not long paragraphs.
- [ ] PDF with embedded fonts; avoid DOCX unless the posting asks for it.
- [ ] Role-relevant keywords appear naturally in skills/experience without stuffing.
- [ ] No skill rating charts, stars, or progress bars.
- [ ] Reasonable length (1–2 pages) and information-dense.
- [ ] No claims the user does not have or cannot substantiate.
- [ ] If modified, keep the old version; do not overwrite the original without permission.

## If issues are found

1. Explain the specific finding (e.g. "skills are shown as progress bars, so ATS cannot read them").
2. Describe the proposed fix.
3. Ask for missing CV data: measurable achievements, tools mastered, portfolio/work links,
   certifications, employment gaps, or clarifications.
4. Revise only after the user agrees, then re-check the resulting PDF.
