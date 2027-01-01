# Job Analyzer

**Know if a job is worth your time, before you apply.**

Job Analyzer is a personal tool for job hunting in the UK on a work visa. Every saved job raises the
same three questions: *can they sponsor my visa, do I really fit, and is the company healthy?*
Answering them by hand takes 20 to 30 minutes per job. Job Analyzer answers them in about three
minutes, then helps you apply.

https://github.com/user-attachments/assets/c5b1b958-797c-4e6f-a215-0819fd5f4a3a

> This repository is a showcase only: the overview and the demo video. The source code is private.

## How it works

1. **Save jobs on LinkedIn, as usual.** On your laptop or your phone. A small browser extension
   picks up your saved jobs and brings each one into the dashboard, with the logo, the company and
   the full job description. There's no "Add job" form to fill in.
2. **Pick a job and go step by step.** Nothing runs until you ask, and each step shows its result
   and waits for you before the next one
   (see [Product thinking](#product-thinking-spend-only-on-what-decides)):
   1. **Visa sponsorship, free:** the job description and the company's own application form (the page
      LinkedIn's Apply button opens) are read for what they say about visas ("we can't sponsor", "you must
      already have the right to work in the UK", "sponsorship available"), and today's
      **UK Register of Licensed Sponsors** (from gov.uk) is checked for the company. No AI is used. If they can't sponsor your visa, you can stop right there.
   2. **Company financial status:** Claude researches it on the web (what it does, funding, revenue, runway,
      headcount and risks), with a small, fixed research budget. Your CV isn't sent.
   3. **Your fit:** Claude compares the job with your CV and profile, reusing the company research when
      there is some instead of searching again.

   Steps 2 and 3 are separate: after the visa check, skip the company research and go straight to your
   fit, or run both at once, side by side.
   4. **Cover letter, tailored CV and interview prep:** only for the jobs you decide to apply to.
   A horizontal stepper shows where you are and what each step found, and each job shows the company's
   type, size, founding year and **funding stage** (Seed, Series A, B, C…). **See company insights** opens
   LinkedIn Premium's numbers: headcount over time, growth, the design team's size and people by team.
3. **Get a straight answer.** One card with a fit score out of 10, a verdict (for example
   *Apply with caveats*) and a one line summary, followed by:
   - **Visa:** whether the company can sponsor a **Skilled Worker** or **Scale-up** visa, with the
     evidence from the register.
   - **Company health:** stable, growing or risky, with the numbers behind it.
   - **Why you fit / Watch outs:** your real strengths for the role and the gaps to be ready for.
     Nothing is stretched and no experience is invented.
   - **Worth checking:** questions about things the role asks for that your CV doesn't show yet.
4. **Apply with Claude beside you.** A chat panel sits next to the report. Ask for a tailored CV or a
   cover letter, or paste application questions, and download the result as a PDF.
5. **Track where every job stands:** Saved → Analyzed → Applying → Applied.

## Changelog

### 2 January 2027 (night)

**Updates reach the Mac within a few minutes**

- **Why:** the Mac checked for new versions every 30 minutes, so a fix could take up to half an hour to
  arrive, and trying it straight away still showed the old behaviour.
- **What changed:** the Mac now checks every 2 minutes. A new version usually arrives within about
  3 minutes of being published (if an analysis or chat is running, it waits for that to finish first,
  as before), and the open dashboard reloads itself. Each check is one small download from GitHub, so
  it costs nothing noticeable and uses no Claude tokens.

### 2 January 2027 (evening)

**Things that stay on your CV only, and a ready answer for notice period**

- **Why:** some things on your CV (the hackathon win) should stay there and nowhere else, but Claude could
  bring them up in cover letters and answers. And your notice period needs the same careful wording every
  time it's asked.
- **What changed:**
  - A new **Only on my CV** box on the Profile page, one item per line. Claude never mentions, describes or
    hints at these in cover letters, application answers, interview prep or anything else it writes, and
    doesn't use them as evidence. They can stay as a line on a tailored CV, as on your current CV. It
    starts with the hackathon; edit it any time.
  - A new **Notice period** box on the Profile page, filled in with: "My notice period is three months, but
    I would be happy to discuss an earlier start with my manager once I have an offer." Whenever a form or
    recruiter asks about notice period, availability or start date, Claude uses this wording, only
    shortening it for a short field. If a field takes just a number, it tells you what to enter.

### 2 January 2027 (later)

**Application answers in copyable boxes, written to match the real problem**

- **Why:** answers to application questions came as ordinary chat text, mixed with notes, so copying just
  the answer was fiddly. And answers tended to echo the job's keywords ("you want design systems, I have
  design systems"), open with company names ("At Perlego, I..."), stack examples, and repeat themselves.
- **What changed:**
  - Each answer you'll paste into a form comes in its own box, under the question, with a word and
    character count and a **Copy** button that copies clean text. Notes and questions for you stay
    outside the boxes. Yes/no and factual fields are answered in normal text.
  - Claude checks its sources in a fixed order: your CV first, then everything else it knows about you
    (LinkedIn, your notes, what you've said in the chat), then the job description, then the fit analysis
    (strengths, gaps, and which experience answers which requirement). If a question needs experience it
    can't find, it asks you before writing that answer.
  - It matches the problem, not the keyword: it works out what problem the company is trying to solve and
    shows how you solved that same problem before, with what you did and what changed.
  - It writes like a person talks: first person, full sentences, starting with the point rather than a
    company name, one example per point, a clear order (answer, evidence, why it matters here), no
    padding or repetition, British spelling, and within any word limit.
  - The same rules are in the skill, so they apply outside the dashboard too.

### 2 January 2027

**Fixes for opening application forms in the chat**

- **Why:** asked to "try again" on an Ashby form, the chat still said it could only see the job title
  and asked you to paste the questions. It answered from the earlier replies in the conversation instead of
  trying the new browser tool. Separately, any chat reply that took longer than 15 seconds ended with a
  false "Claude's reply was interrupted" message, even though the reply arrived.
- **What changed:**
  - Claude is told plainly that it has the browser tool, that Ashby, Workday, SmartRecruiters,
    Teamtailor, Workable and company career sites need it, and that it must try it before saying it can't
    see a form, even if earlier messages said a page wouldn't load.
  - Ashby forms are read from Ashby's own page data first, which gives each question exactly as written,
    with its description (for example a word limit) and its choices, with no browser needed. If that
    doesn't work, the browser opens the job's application tab directly.
  - Chrome is found in more places on a Mac: installed just for you in your own Applications folder,
    Chrome Beta or Canary, or anywhere Spotlight knows about.
  - The Profile page's footer says whether application forms can be opened and with which browser
    ("Opens application forms with Google Chrome"), and the app logs it when it starts.
  - The false "interrupted" message is gone: the check for replies cut off by a restart no longer runs
    while a reply is being saved.

### 1 January 2027 (later)

**The chat can open application forms built with JavaScript**

- **Why:** many application forms (Ashby, Workday, SmartRecruiters, Teamtailor and most company career
  sites) are built by JavaScript in the browser. Claude's web fetch only downloads the raw page, so for these
  it saw an empty shell: it couldn't tell you what the form asks, or help answer its questions.
- **What changed:**
  - The chat has a new tool, **render_page**. It opens the page in your own Chrome, in the background with
    no window, lets the JavaScript run, and gives Claude the visible text and every form field: the
    question, the type, whether it's required, and the choices. If the form is behind a button, Claude
    can press it (for example "Apply"). While it works, the chat says "Opening … in a browser".
  - It's read only: it can't sign in, fill in or submit anything, and it starts with a fresh, empty
    browser profile, so none of your logins or cookies are used.
  - It uses Chrome, or Chromium, Edge or Brave if that's what you have. Nothing new to install. It's only
    added to chat runs, so analyses stay as lean as before, and a chat that uses it stays around 10k
    tokens.
  - The visa step uses it too: when the company's application page arrives empty, it's opened in the
    browser before being checked for sponsorship and security clearance wording.
  - On Node older than 22 it still renders pages, but can't press buttons.

### 1 January 2027

**Mark as applied works from the start**

- **Why:** the **Mark as applied** button next to the progress line (Saved, Analyzed, Applying, Applied)
  only appeared after a job had been analyzed. Jobs you applied to without analyzing, often PM roles, had
  no visible way to move out of **To review**: the option was hidden in the ⋯ menu.
- **What changed:** the button is there for every job, analyzed or not. Marking a job moves it from
  **To review** to **Applied**, takes it out of the open count on the Designer / PM tabs, and a short
  notice says where it went. **Undo** brings it back.

### 30 December 2026

**Re-check the fit when your CV changes**

- **Why:** when you update a CV, every fit score made before is based on the old one, and there was no way
  to tell which ones, or to redo just those.
- **What changed:**
  - Each fit check now remembers which CV it used (designer or PM) and a fingerprint of its text.
  - When that CV has changed since, a box next to the fit score says so ("Your designer CV changed 2 days
    ago, after this fit check") with a **Re-check my fit** button. Nothing re-runs on its own: it's your
    call, job by job. A re-check runs only the fit step (no web searches) and keeps the company research.
  - It also shows when a PM job got a PM CV after it was checked with the designer CV.
  - Changes to spacing or line breaks don't count, and changing a CV back to what it was makes the box go
    away.
  - Jobs checked with an old CV show a small **CV changed** pill in the jobs list, and after you save or
    upload a CV a notice says how many fit checks used the old one.
  - Fit checks made before this update are compared by date: if the CV was uploaded or edited after the
    check, the box shows.

### 29 December 2026

**The fit score no longer counts visa sponsorship**

- **Why:** the fit score should say how well your skills and experience match the job. But the fit step
  was told to "weigh visa sponsorship in the verdict and headline", and it was given the visa result, so a
  company that can't sponsor could pull a strong match down, and "no sponsorship" showed up as a weakness.
  Visa is its own question, and step 1 already answers it.
- **What changed:**
  - The fit step no longer receives any visa information (neither the visa check nor the visa part of the
    company research), and it's told to score only your CV and LinkedIn against the job: responsibilities,
    must haves, seniority, domain, and the company's stage when researched. Even when the job ad says it
    doesn't sponsor, the score, verdict, headline, strengths and gaps leave that out.
  - Company health can still shape the verdict, but not the score.
  - The skill itself now says the same in Step 5, so it holds outside the dashboard too.
  - Under the score, a short line says what it measures.
  - Older fit reports that talk about sponsorship show **This score may count the visa** with a
    **Re-check my fit** button (no web searches). The company research is kept.

### 18 December 2026

**The numbers on the All / Designer / PM tabs count only open jobs**

- **Why:** the tabs counted every job that wasn't removed, including ones you'd already applied to, so the
  number didn't say how much was left to look at.
- **What changed:** each tab now counts the jobs that are still open: not marked as applied and not
  removed. Hover a tab to see that spelled out. The All / To review / Sponsors / Applied filters below are
  unchanged.

**Add a job by hand**

- **Why:** some jobs come from company sites, referrals or other boards, not LinkedIn, and there was no
  way to put them in the dashboard.
- **What changed:**
  - An **Add job** button next to the search box opens a short form: job title (the only required
    field), company, location, a link, and the job description.
  - The title decides whether it goes under **Designer**, **PM** or **Other**, with the same rule as the
    tabs. The form shows the guess as you type and you can change it before saving.
  - After saving, the dashboard switches to that tab and opens the job, ready for the visa check. PM jobs
    you add are checked against your PM CV, like ones from LinkedIn.
  - Any job can be moved to another group later from its **⋯** menu (**Move to Designer / PM / Other**),
    which also changes which CV it's checked against.

### 10 December 2026

**Company research and the fit check are now separate steps: either one, or both at once**

- **Why:** after the visa check, the flow made you research the company before you could see your fit.
  Often the company doesn't need more research: once you know they can sponsor you, the only question
  left is whether you fit. Forcing step 2 first cost time and Claude usage (up to 4 web searches) on jobs
  where it didn't change the decision.
- **What changed:**
  - After step 1, steps 2 (**Company financial status**) and 3 (**Your fit**) sit side by side, each with
    its own button, in any order. The stepper joins them with a dashed line to show they're separate.
  - **Do both at once** runs the two as two Claude runs side by side, so it takes about as long as the
    slower one instead of the two added up. **Stop** stops both.
  - **Your fit on its own** works without company research: it uses the free visa check instead, and the
    report says the company wasn't researched. If you research the company later, it's added to the same
    report. When the research is already there, the fit check still uses it.
  - Once your fit is done, step 4 (cover letter, tailored CV, interview prep) opens, and the company step
    stays available as **Optional**.
  - Fixes: the fit score under the stepper now reads out of 10, and the dashboard switches to the progress
    view straight away when you start a step.

**Security clearance (SC, DV) is flagged as soon as a job arrives**

- **Why:** some roles ask "Do you currently hold or are you willing to undergo UK National Security
  clearance to SC?". SC usually needs at least 5 years' continuous UK residency (DV about 10), which can
  rule a job out for someone on a work visa. It was easy to miss: it's often only in the application
  form, and finding it late wastes the analysis and the time spent applying.
- **What changed:**
  - When a job comes in from LinkedIn, its job description and its application form are read for
    security clearance: SC, DV, "national security clearance" or vetting, a required number of years of
    UK residency, and the lighter BPSS and NPPV checks. It's free and uses no Claude. The form is read
    once per link, and again during the visa check.
  - A red box at the top of the job says which clearance it asks for and how many years of residency
    that usually needs, with the exact sentences and where they came from. BPSS and NPPV show as a
    lighter note. The jobs list shows an **SC clearance** (or **DV clearance**) pill.
  - It only informs: nothing is blocked or hidden, and whether to apply is your call.
  - Jobs saved earlier are checked once when the dashboard starts.

**Designer / PM tabs above the jobs list, and the chat box clears when you press Enter**

- **Why:** the list mixes product designer and product manager jobs, and they're reviewed with different
  eyes. And in the Claude chat, pressing Enter sometimes left the typed text sitting in the box instead of
  sending it: if Claude was still writing the previous reply, the message was refused with a small notice
  and the text stayed; voice typing could also put the text back after sending; and an open dashboard
  could keep running old code after an update, because the reload was skipped whenever a box had focus.
- **What changed:**
  - New tabs above **All / To review / Sponsors / Applied**: **All**, **Designer**, **PM** and **Other**
    (only when there is one), each with a count. They're based on the job title, and the filters below
    them count only that kind of role. The tab you pick is remembered.
  - Enter always empties the box. If Claude is still replying, your message waits at the bottom of the
    chat ("Sends when Claude finishes", with **Cancel**) and sends itself when the reply is done.
  - Voice typing can no longer refill the box after a message is sent.
  - If the app restarted in the middle of a reply, the chat is no longer stuck as busy for six minutes:
    it's freed within seconds.
  - The dashboard now reloads to a new version as soon as you're not typing, and shows its version at
    the bottom of the jobs list.

**Two CVs: one for designer jobs, one for PM jobs**

- **Why:** you apply to both product designer and product manager roles, and the two CVs tell different
  stories. Checking a PM job against the designer CV undersold the product work and scored the fit
  against the wrong story.
- **What changed:**
  - The profile has two CV slots, **Designer CV** and **PM CV**, each with its own upload, file and
    editable text.
  - PM jobs (product manager, product owner, head of product and so on, by job title, the same rule as the
    **PM** tab) are checked against the PM CV, and Claude is told to judge them as a PM application.
    Everything else uses the designer CV. Until a PM CV is added, PM jobs fall back to the designer CV.
  - The chat uses the same CV, so tailored CVs and cover letters for a PM job start from the PM CV.
  - The fit step says which CV it will use, and the report says which one it was checked against.
  - Removing the PM CV sends PM jobs back to the designer CV. Both CVs are copied when you bring your data
    over to the website.

### 8 December 2026

**1. A clearer step-by-step flow**

- **Why:** the progress view was a vertical list of four circles with the next step in bold. It didn't
  show what each step had found or what to do next, and when no sponsor was found the only way on was a
  button called "Research the company anyway".
- **What changed:** a horizontal stepper at the top of the analysis shows each step as done, current,
  running or "no sponsor", with its result underneath (for example *No sponsor found* or
  *Health: Healthy*). Under it, one card explains the current step: what step 1 found and where it looked,
  then the next step with its button. Step 2 is now called **Company financial status**, the button just
  says **Research the company**, and step 1 has a **Check again** button.

**2. Company stage and LinkedIn Premium insights on every job**

- **Why:** as a designer, a Series A startup with three designers and a shrinking headcount is a very
  different job from a Series D company with a 40-person design team. Finding that out meant opening
  LinkedIn Premium's Insights page by hand for every company.
- **What changed:**
  - A **funding stage** pill (Seed, Series A, B, C…) at the top of each job. It comes from LinkedIn
    Premium's funding data, else the job description, else Claude's company research. Hovering shows the
    source.
  - A **See company insights** button under the company details (it already shows the design team size)
    opens a card with: employees and growth over 6 months, 1 year and 2 years; the **design team** size
    and its share of the company; open jobs; funding; a **headcount over time** chart (hover for each
    month, or show it as a table); and **people by team**, with Design highlighted.
  - The extension reads the company's Insights page out of sight, in a sandboxed frame that can't take
    over your tab. It reads one company at a time and keeps each result for 3 days: right after you save
    a job, and a few companies with each hourly sync. No Claude is used.

**3. The visa check also reads the company's application form**

- **Why:** many companies only say "we're unable to sponsor visas" on their own application form (the
  page LinkedIn's Apply button opens), not in the LinkedIn ad. Step 1 could say "they can sponsor", and
  you'd only find out after spending Claude on company research, or halfway through the form.
- **What changed:**
  - The extension now collects where each job's Apply button goes; the dashboard also reads it from
    LinkedIn's public job page.
  - Step 1 reads that page: Greenhouse and Lever through their public job APIs, including the form's
    questions, and any other page as text, including the data that pages built in the browser (Ashby and
    others) keep inside the page.
  - A "no sponsorship" in the ad **or** the form stops the flow. A form question such as "Will you now or
    in the future require sponsorship?" is shown to you, but doesn't count either way.
  - Step 1 now lists three sources: the sponsor register, the job description and the application form,
    each with the exact sentence found. It's still free and uses no Claude.
  - Known limits: Workday pages build almost everything in the browser and may not be readable (you get a
    link to check yourself), and LinkedIn Easy Apply jobs have no company form.

The dashboard and the extension update themselves on the laptop: nothing to install by hand.

## Product thinking: spend only on what decides

**The problem.** Every analysis costs part of the user's Claude plan. The first version ran everything at
once for every job: visa check, company research, fit against the CV, a cover letter and interview prep,
about 40k to 70k tokens per job. User research into the user's main concern showed the decision doesn't
work that way. People drop a job the moment one deal breaker shows up: if the company can't sponsor a
visa, nothing else in the report matters, and if the company looks unstable or unappealing, the fit score
doesn't matter either. So most of the tokens were spent on reports for jobs the user had already ruled
out, and the user had to read past a lot of information they didn't want.

**The decision.** I ranked the signals by how decisive they are, so that if one fails the rest is never
needed, and made each later step something the user asks for:

| Step | What it answers | If it fails | Cost (tokens, estimated) |
|---|---|---|---|
| 1. Visa: job ad + sponsor register | Will they sponsor my visa for this role? | Stop. Nothing else matters. | 0 (no AI) |
| 2. Company research | What is it, is the money and runway healthy? | User stops here. | ~10k to 20k, on request |
| 3. Fit with my CV | Am I a match, and where are the gaps? | User stops here. | ~12k to 18k, on request |
| 4. Cover letter, CV, interview prep | Help me apply | | ~15k to 20k each, on request |

**Steps added**

- **A free sponsorship gate** before any AI, in code: the job description is read for what it says about
  visas ("we can't offer sponsorship", "you must already have the right to work in the UK", "sponsorship
  available"), and the company is looked up on the sponsor register. The ad wins when it is explicit,
  because a licensed sponsor can still refuse for a given role. Jobs that fail never reach Claude.
- **A company only step** that sends no CV and has a hard research budget (4 searches, 2 fetches; there was
  no limit before).
- **User approval checkpoints:** every step shows its result and waits for a click before the next one
  (Research the company, Check my fit, Cover letter, Interview prep).
- **A fit step with no web tools**, reusing the company research instead of searching again.
- **Cover letter and interview prep on demand**, instead of being written for every job.

**Tokens saved per job analysis** (estimates from prompt sizes and the research budget; real numbers are
logged for every run):

| What happened to the job | Before | Now | Saved |
|---|---|---|---|
| Company doesn't sponsor visas | 40k to 70k | 0 | all of it (100%) |
| Sponsors, but the user doesn't like the company | 40k to 70k | 10k to 20k | ~30k to 50k (about 70%) |
| User likes the company and checks fit | 40k to 70k | 25k to 35k | ~15k to 35k (about 40%) |
| Cover letter and interview prep | in every job | only for jobs being applied to | ~3k to 6k of writing per job not applied to |

Per user, the saving depends on how many saved jobs fail early. For example, if half the saved jobs don't
sponsor visas, a quarter are dropped after the company step and a quarter go on to the fit check, an
average job costs about 11k tokens instead of about 55k: **roughly 80% less per job analysis**, and the
user only reads what helps the next decision.

**The right model for each step.** I also looked at what each step really needs from the model, and
stopped using the same model for everything:

| Step | Model | Why |
|---|---|---|
| 1. Sponsor register | none | A lookup in code. |
| 2. Company research | Haiku (small, fast) | Searching and summarising public facts. A bigger model adds cost, not accuracy. |
| 3. Fit with my CV | Sonnet | Judging gaps honestly, without stretching experience, needs careful reasoning. |
| 4. Cover letter, CV, interview prep | Sonnet | Writing quality and tone matter here. |

Haiku uses a fraction of what Sonnet does per token, so the company step, which runs on far more jobs
than the later steps, now costs a fraction of what it did, on top of the savings above. The bigger model
is kept for the steps where its judgement changes the result.

## Your profile

Upload your CV (PDF or Word) and the CV text is rebuilt automatically. Add your LinkedIn and portfolio,
plus notes, and every analysis uses them.

## Private by design

- **Runs on your own laptop.** The analysis uses Claude Code with your own Claude subscription.
  There's **no API key** and no per-request bill.
- **Your data stays with you.** Jobs, reports and your CV are stored locally.
- **Optional online dashboard.** It's useful on your phone. The website only queues the work; your
  laptop does the analysis and sends the result back.

## Built with

Node.js · Claude Code · a Chrome extension (Manifest V3) · the gov.uk sponsor register · PDF
generation for CVs and cover letters.

---

© 2026 @MahshidAtabaki on GitHub. All rights reserved. No licence is granted to use, copy, modify or
distribute this project, its design or its demo.

*The person in the demo, "Alex Morgan", is fictional. Company information shown comes from a real
analysis of a public job listing.*
