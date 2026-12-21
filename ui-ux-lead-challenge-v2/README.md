# Take-Home Test: UI/UX Lead (v2)

## The challenge in one paragraph

Our **Apply Now** flow is how gig workers, freelancers and small businesses decide whether to trust Fundo with their bank account and their SSN. **Audit that flow, redesign the one screen or two-screen step that matters most, say how you would know the change worked, and show how you used AI to do it.** Stay inside the Apply Now prototype. This is a hiring test, scoped to two hours.

**Start here:** open the [Apply Now prototype](https://claude.ai/artifact/KdUR9FzJjbYQ2GZfKCENzJ) and click through it on a phone-sized window. Then do the three parts:

| Part | You deliver | Time |
|---|---|---|
| [1. Audit](#part-1--audit) | The top 5 trust, UX and conversion issues in Apply Now | ~35 min |
| [2. Improve](#part-2--improve) | Before and after of one high-impact screen, or one 2-screen step, with real copy and 2–3 edge cases | ~65 min |
| [3. Prove it, and how you worked](#part-3--prove-it-and-how-you-worked) | Primary and guardrail metrics, plus a short AI workflow note | ~20 min |

**Hard cap: 2 hours.** Stop at 2 hours even if the work feels unfinished. Tell us how long you actually spent, and list what you would tackle next. Extra hours do not earn extra credit. Speed with judgement is part of the role, so it is part of the test.

---

## Context

Fundo provides merchant cash advances and revenue-based financing of $500 to $10,000 to gig workers, freelancers and small businesses: drivers, contractors, salons, food trucks. They apply **on a phone, in a few spare minutes**, and they are deciding whether this is small business financing they can understand and trust.

This challenge covers **Apply Now only**: the [Apply Now prototype](https://claude.ai/artifact/KdUR9FzJjbYQ2GZfKCENzJ), plus the first live screen at [app.fundo.com/apply-now](https://app.fundo.com/apply-now) if you want to see how the flow starts. Do not audit the marketing site, blog, customer portal, email or social. Do not review competitors.

## The role, and why the test looks like this

This is a hands-on, AI-native fintech UX/CX lead role. We need someone who can:

- **see trust and conversion problems** in a financial flow, and rank them;
- **ship a mobile-first redesign** with the words a customer would actually read;
- **keep financial information clear** — cost, payback, eligibility, what happens next;
- **use Claude, Claude Design and Claude Code every day**, and catch what the tools get wrong.

---

## Part 1 — Audit

Walk Apply Now **on a phone**, the way a new customer does. Then tell us the **five issues that matter most**. A longer list is out of scope.

Look at:

- **Trust** — would a careful person hand over a phone number, address, date of birth and SSN here? Where does the flow feel vague, rushed or unsafe?
- **UX** — steps, friction, unclear actions, mobile layout, tap targets, accessibility.
- **Words** — clarity, tone, the same thing called by different names, promises a customer cannot verify.
- **Financial clarity** — this is a financial product. Flag what a customer needs in order to make a safe decision and cannot find, or cannot understand: cost, repayment amount and frequency, total payback, what happens if a payment fails, eligibility, which states we serve, how fast funding really arrives, what "not a loan" means. Flag claims you think need a legal or compliance check. Some of this may sit after SSN, which the prototype does not include; say what you assumed.
- **Conversion** — where would you expect people to drop off, and why?

**Deliver** a ranked table of five issues. For each: which screen, what is wrong, why it matters to the customer or to Fundo, and the evidence (screenshot or a short quote from the prototype).

| Rank | Screen | What is wrong | Why it matters | Evidence |
|---|---|---|---|---|
| 1 | Example: Mobile number | The screen asks for a number and does not say why | Fear of spam calls; people leave before First name | Screenshot |

Stop this part at about 35 minutes.

## Part 2 — Improve

Pick **one high-impact screen, or one 2-screen step**, from your audit. Say why you chose it.

Redesign it **in the Apply Now design**, mobile first. We want Fundo to look clearer and more trustworthy, and still look like Fundo. If you change the design language itself, say what and why.

Show:

1. **Before and after.** Phone-sized. One screen, or two screens that belong together.
2. **The words you would ship.** No lorem ipsum. UX writing is part of the job. Include the labels, helper text, errors and the primary button.
3. **Two or three edge cases** that matter for this screen. Choose from: a validation error, a slow connection, a 360 px screen, a screen reader, a declined customer, a customer in a state we do not serve, someone who returns later. Design those two or three. You do not need the rest.
4. **One conversion reason.** In a sentence or two: why this change should help more of the right people reach the next screen, without hiding cost or collecting applications we cannot fund.

Stop this part at about 65 minutes. A tight before-and-after beats a polished extra screen.

## Part 3 — Prove it, and how you worked

A redesign is a guess until customers tell us otherwise. In about 20 minutes, cover both of these.

### How you would test it

- **Hypothesis** — what should change, and for whom.
- **Primary metric** — the one number that says the change worked. For a screen-level change, that is usually the share of people who see this screen and reach the next one.
- **Guardrail metrics** — what must not get worse. For merchant cash advance and revenue-based financing, more completed applications is not a win if customers do not understand the cost, or if we collect applications we cannot fund.
- **How you would run it** — an A/B test, a short usability check, or both. Name the events you would track. We use Amplitude today. Say what you assumed about traffic.
- **The result that makes you undo it.**

Half a page is enough. Skip interview recruiting plans, full-funnel dashboards and tool bake-offs.

### How you worked with AI

- Which tools you used — Claude, Claude Design, Claude Code, or others — and for what: research, design, copy, prototype.
- Two or three real prompts.
- **What the tool got wrong**, and how you caught it.

### What you would do next

A short list of the work you did not do in these two hours. That list is part of the submission.

---

## The Apply Now prototype

You cannot see the full Apply Now flow without submitting personal data, so we rebuilt it for you: **[Apply Now prototype](https://claude.ai/artifact/KdUR9FzJjbYQ2GZfKCENzJ)**.

- It is the first part of the real flow, rebuilt screen by screen from our production code: email, mobile number, name, income source, business details, home address, date of birth, SSN. The flow continues after SSN with bank connection and the offer; that part is not included.
- It shows the business-owner path. The gig-worker and employee paths, error states and pop-ups are not included.
- Press **Play** on the first screen and click through. The fields work. Nothing you type is sent or saved.
- You can comment on the prototype or duplicate it as a starting point for your own work.

Rules:

- **Public information only.** No access to our systems, data, Figma or code is needed or given.
- **Do not submit an application** on fundo.com or app.fundo.com, with real or invented data. Fake applications reach our underwriting team and our marketing lists. Use the prototype.
- Screenshots of Fundo pages are fine. No personal data in anything you send.
- **Assumptions are fine.** Where you cannot see something — a screen after SSN, an error state the prototype does not include — say what you assumed and why.

---

## How to deliver

Pick one format:

| Format | What it is |
|---|---|
| **A Claude artifact or Claude Design project** (preferred) | One shareable link that opens without asking us for access. Interactive is welcome. |
| **A GitHub repository** | Markdown and images. A coded prototype is welcome but not required. |

Open with a short summary: the top issues, the screen you improved, and the before and after. Then the three parts. Then the time you spent, and what you would tackle next.

### It will be read by a person and by Claude

We review every submission twice: once with Claude, once by people on the team. Build for both.

- **A person must understand the point in two minutes**, from the first screen, without you explaining it.
- **Claude must be able to read every claim.** Put text in text, not only inside images. Give every image a caption that says what it shows. Link every source.

A submission that only works for one of the two loses points.

---

## The debrief

Every submission is followed by a **short live session** with the team, about 30 minutes. Expect to:

- present your work in five minutes, then defend your choices
- change your mind when we give you a reason, or hold your position with a better one
- take one Apply Now screen we bring and improve it live with your AI tools, sharing your screen
- explain which parts an AI tool produced, and how you checked them

## What we evaluate

- **Audit** — did you find the five issues that really hurt trust or conversion in Apply Now, with evidence, and rank them?
- **Financial clarity and trust** — do you see what a customer needs to make a safe decision?
- **Craft** — design and words, phone first, consistent with Apply Now.
- **Edge cases** — the two or three states that matter for the screen you chose.
- **Conversion** — a practical change, with a primary metric and guardrails that protect the customer.
- **Speed with AI** — what you delivered inside two hours, and how well you directed and checked the tools.
- **Clarity** — a person and Claude both get the point fast.
- **Scope** — you stopped at two hours and named what comes next.

If something is missing, say so rather than rushing it. An honest gap costs less than a confident guess.

Questions about scope are welcome. Reply to the email you received. Send us the link when you are done.
