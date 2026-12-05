# Platform playbooks

Use a connector when one exists and can do the step. Otherwise use the browser (the user stays logged in with
their own account). Never type the user's password. If logged out, ask them to log in, then continue.

## LinkedIn
- Search: Jobs → keywords = role, location, filters: **Easy Apply**, Date posted (past week), Experience level.
- Easy Apply flow: contact info (prefilled) → resume (pick or upload the user's CV) → screening questions → review → submit.
- Shows "Applied" on jobs already applied to, so skip those.
- Watch for: "Follow company" checkbox (untick unless the user wants it), daily Easy Apply limits, and an
  "unusual activity" warning (stop LinkedIn for this run).
- External "Apply" (not Easy Apply) goes to the company ATS. Treat it as an external site.

## Naukri (India)
- Search: keywords + location + experience (years) + freshness (last 7 days).
- "Apply" on Naukri-hosted jobs uses the Naukri profile. Some jobs ask questionnaire items: answer from the
  answer bank, and park unknowns.
- "Apply on company site" means an external site.
- Tip: an up-to-date Naukri profile increases recruiter views. Offer, don't do it automatically: "Want me to update
  your Naukri headline/skills from your CV?" (needs approval, since it changes the account).

## Indeed
- Search: what + where, filter "Easily apply" / date posted.
- Indeed Apply: resume (upload CV) → questions → review → submit.

## Gulf portals (Bayt, Naukrigulf, GulfTalent, Dubizzle Jobs)
- Same pattern: search → quick apply where available.
- Forms often ask about nationality, visa status, current location and notice period. Use only what the user stated.
- Be extra alert for scams: visa or "processing" fees and WhatsApp-only recruiters. Skip them and note it in the tracker.

## External company sites / ATS (Workday, Greenhouse, Lever, SmartRecruiters, Zoho Recruit)
- Greenhouse / Lever: usually no account needed. Upload CV, fill fields, submit.
- Workday / SmartRecruiters: usually need an account. Ask the user first, and the user enters the password themselves.
- Autofill from CV often fills things wrong. Always check the parsed fields before submitting.

## Email applications
- Subject: `Application – <Role> – <Full Name>`
- Body: tailored cover letter (short). Attach the original CV.
- Draft first and send only after approval.
