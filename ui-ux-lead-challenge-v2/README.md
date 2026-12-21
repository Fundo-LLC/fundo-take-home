# Take-Home Test: UI/UX Lead (v2)

## The challenge in one paragraph

Our **Apply Now** flow is how gig workers, freelancers and small businesses decide whether to trust Fundo with their bank account and their SSN. After that, **Offer Confirmation** and **Review Agreement** are where they decide whether to take the advance. **Audit those screens, redesign the one screen or two-screen step that matters most, say how you would know the change worked, and show how you used AI to do it.** This is a hiring test, scoped to two hours.

**Start here:** open the [Apply Now prototype](https://claude.ai/artifact/KdUR9FzJjbYQ2GZfKCENzJ) and click through it on a phone-sized window. Then review the two QA screens below. Then do the three parts:

| Part | You deliver | Time |
|---|---|---|
| [1. Audit](#part-1--audit) | The top 5 trust, UX and conversion issues across Apply Now, Offer Confirmation and Review Agreement | ~35 min |
| [2. Improve](#part-2--improve) | Before and after of one high-impact screen, or one 2-screen step, with real copy and 2–3 edge cases | ~65 min |
| [3. Prove it, and how you worked](#part-3--prove-it-and-how-you-worked) | Primary and guardrail metrics, plus a short AI workflow note | ~20 min |

**Hard cap: 2 hours.** Stop at 2 hours even if the work feels unfinished. Tell us how long you actually spent, and list what you would tackle next. Extra hours do not earn extra credit. Speed with judgement is part of the role, so it is part of the test.

---

## Context

Fundo provides merchant cash advances and revenue-based financing of $500 to $10,000 to gig workers, freelancers and small businesses: drivers, contractors, salons, food trucks. They apply **on a phone, in a few spare minutes**, and they are deciding whether this is small business financing they can understand and trust.

This challenge covers the Apply Now experience **plus** the two screens we are improving right now: **Offer Confirmation** and **Review Agreement**. Use:

- the [Apply Now prototype](https://claude.ai/artifact/KdUR9FzJjbYQ2GZfKCENzJ), and the first live screen at [app.fundo.com/apply-now](https://app.fundo.com/apply-now) if you want to see how the flow starts;
- the two QA screenshots in [Offer Confirmation and Review Agreement](#offer-confirmation-and-review-agreement).

Do not audit the marketing site, blog, customer portal, email or social. Do not review competitors.

## The role, and why the test looks like this

This is a hands-on, AI-native fintech UX/CX lead role. We need someone who can:

- **see trust and conversion problems** in a financial flow, and rank them;
- **ship a mobile-first redesign** with the words a customer would actually read;
- **keep financial information clear** — cost, payback, eligibility, what happens next;
- **use Claude, Claude Design and Claude Code every day**, and catch what the tools get wrong.

---

## Offer Confirmation and Review Agreement

These two screens sit after Apply Now, bank connection and the offer. We rebuilt Apply Now as a prototype because the live flow asks for personal data. For the offer and the agreement, use the screenshots below.

Both images are **QA screens using sample/test data**: Maria Garcia / Garcia Cleaning LLC. They are not a real customer, a real offer, or a real signed agreement.

The screenshots are desktop captures. Redesign **mobile first**. Say what you assumed about the phone layout, the collapsed **More details** panel, and anything the still image does not show.

### Offer Confirmation

![QA screenshot of the Offer Confirmation screen for sample merchant Maria Garcia of Garcia Cleaning LLC, showing a $1,700 advance, a weekly remittance of $221.75, and a 16-week estimated duration](assets/03-offer.png)

*QA screen, sample/test data: Maria Garcia / Garcia Cleaning LLC. Offer Confirmation — amount, remittance, duration, and the primary action to take the advance.*

### Review Agreement

![QA screenshot of the Review Agreement screen for sample merchant Maria Garcia of Garcia Cleaning LLC, showing the Payment Rights Purchase and Sale Agreement, three checked consent boxes, and Sign and Continue](assets/04-agreement.png)

*QA screen, sample/test data: Maria Garcia / Garcia Cleaning LLC. Review Agreement — the purchase and sale agreement, consent checkboxes, and Sign & Continue.*

---

## Part 1 — Audit

Walk Apply Now **on a phone**, the way a new customer does. Then review Offer Confirmation and Review Agreement. Tell us the **five issues that matter most**, ranked by impact. Call out anything missing, unclear or creating friction on the offer or the agreement. A longer list is out of scope.

Look at:

- **Trust** — would a careful person hand over a phone number, address, date of birth and SSN, then accept an advance and sign? Where does the flow feel vague, rushed or unsafe?
- **UX** — steps, friction, unclear actions, mobile layout, tap targets, accessibility. On the offer: amount, remittance, duration, **More details**, Early Payment Discount. On the agreement: reading the contract, the three consents, Sign & Continue.
- **Words** — clarity, tone, the same thing called by different names, promises a customer cannot verify.
- **Financial clarity** — this is a financial product. Flag what a customer needs in order to make a safe decision and cannot find, or cannot understand: cost, repayment amount and frequency, total payback, what happens if a payment fails, eligibility, which states we serve, how fast funding really arrives, what "not a loan" means. Flag claims you think need a legal or compliance check.
- **Conversion** — where would you expect people to drop off, and why? Include Apply Now, the offer, and the agreement.

**Deliver** a ranked table of five issues. For each: which screen, what is wrong, why it matters to the customer or to Fundo, and the evidence (screenshot or a short quote).

| Rank | Screen | What is wrong | Why it matters | Evidence |
|---|---|---|---|---|
| 1 | Example: Offer Confirmation | The weekly remittance is visible; total payback sits behind More details | A customer can accept without seeing the full cost | QA screenshot |

Stop this part at about 35 minutes.

## Part 2 — Improve

Pick **one high-impact screen, or one 2-screen step**, from your audit. Say why you chose it.

You may choose:

- the **Offer Confirmation / Review Agreement** step shown above (**recommended** — this is the part of the flow we are improving now); or
- a step from Apply Now.

Redesign it **in the Apply Now design**, mobile first. We want Fundo to look clearer and more trustworthy, and still look like Fundo. If you change the design language itself, say what and why.

Show:

1. **Before and after.** Phone-sized. One screen, or two screens that belong together.
2. **The words you would ship.** No lorem ipsum. UX writing is part of the job. Include the labels, helper text, errors and the primary button. Use merchant-facing copy a real customer would read.
3. **Two or three edge cases** that matter for this screen. Choose from: a validation error, a slow connection, a 360 px screen, a screen reader, a declined customer, a customer in a state we do not serve, someone who returns later, a customer who lowers the offer amount, **More details** still collapsed, a consent left unchecked. Design those two or three. You do not need the rest.
4. **One conversion reason.** In a sentence or two: why this change should help more of the right people reach the next screen, without hiding cost or collecting applications we cannot fund.

Stop this part at about 65 minutes. A tight before-and-after beats a polished extra screen.

## Part 3 — Prove it, and how you worked

A redesign is a guess until customers tell us otherwise. In about 20 minutes, cover both of these.

### How you would test it

- **Hypothesis** — what should change, and for whom.
- **Primary metric** — the one number that says the change worked. For a screen-level change, that is usually the share of people who see this screen and reach the next one. For the offer or the agreement, that may be offer-accept or sign-and-continue.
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

- It is the first part of the real flow, rebuilt screen by screen from our production code: email, mobile number, name, income source, business details, home address, date of birth, SSN. The flow continues after SSN with bank connection and the offer.
- Offer Confirmation and Review Agreement are provided as the QA screenshots above. Bank connection is not included.
- It shows the business-owner path. The gig-worker and employee paths, error states and pop-ups are not included.
- Press **Play** on the first screen and click through. The fields work. Nothing you type is sent or saved.
- You can comment on the prototype or duplicate it as a starting point for your own work.

Rules:

- **Public information only.** No access to our systems, data, Figma or code is needed or given.
- **Do not submit an application** on fundo.com or app.fundo.com, with real or invented data. Fake applications reach our underwriting team and our marketing lists. Use the prototype and the QA screenshots.
- Screenshots of Fundo pages are fine. No personal data in anything you send. The names and figures on the QA screens are sample/test data.
- **Assumptions are fine.** Where you cannot see something — bank connection, a phone layout of the offer, an error state — say what you assumed and why.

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
- take one Apply Now, Offer Confirmation or Review Agreement screen we bring and improve it live with your AI tools, sharing your screen
- explain which parts an AI tool produced, and how you checked them

## What we evaluate

- **Audit** — did you find the five issues that really hurt trust or conversion across Apply Now, the offer and the agreement, with evidence, and rank them?
- **Financial clarity and trust** — do you see what a customer needs to make a safe decision, including cost and what they are signing?
- **Craft** — design and words, phone first, consistent with Apply Now.
- **Edge cases** — the two or three states that matter for the screen you chose.
- **Conversion** — a practical change, with a primary metric and guardrails that protect the customer.
- **Speed with AI** — what you delivered inside two hours, and how well you directed and checked the tools.
- **Clarity** — a person and Claude both get the point fast.
- **Scope** — you stopped at two hours and named what comes next.

If something is missing, say so rather than rushing it. An honest gap costs less than a confident guess.

Questions about scope are welcome. Reply to the email you received. Send us the link when you are done.
