---
name: suasio
description: Apply product psychology to real screens and flows without faking anything, and answer whether a principle really works. Fixes what AI gets wrong when asked to make a product convert or stick, such as invented reviews and user counts, hard-coded "only 2 left", made-up deadlines, a signup wall before any value, blank first screens, too many equal choices and cancelling made hard. Covers 20 principles checked against the research, including Hick's law, anchoring, decoy, framing, social proof, scarcity, defaults, loss aversion, goal gradient, IKEA effect and peak-end. Use when building, changing or auditing a landing page, signup, onboarding, empty state, checklist, pricing page, checkout, paywall, loading or success screen, streak, reminder or cancel flow; when people don't sign up, get stuck, don't return or don't pay; when asked to add urgency, testimonials or gamification; or when asked if any such effect is true. Not for ad campaigns, marketing strategy, visual style, or layout and spacing fixes.
license: MIT
---

# Suasio

Good product psychology removes a real obstacle at the moment a person meets it. Bad product psychology invents a reason to act. This skill does the first and refuses the second.

Paths below are relative to this skill's folder.

## Never fake it

These rules apply to every task here, even when the user asks for the effect by name. They outrank conversion.

1. **No invented evidence.** Never write a review, rating, customer name, logo, user count, "people viewing now", seat count, stock level, deadline, previous price, saving or result that you were not given or cannot read from the project's data. Placeholder text counts: placeholders ship.
2. **No invented terms.** Don't add a trial, guarantee, refund, discount or feature the user has not confirmed.
3. **Progress is earned.** A bar or checklist only counts steps the person really completed. "Account created" is a real step. "20% done, just for joining" is not.
4. **No traps.** Nothing that costs money, shares data or sends marketing is selected in advance. Declining is as easy to find and as plainly worded as accepting. Cancelling takes no more steps than signing up did.
5. **No added waiting.** Show real work while it happens. Never slow a fast result down.
6. **Keep required information.** Price, renewal date, total cost and cancellation terms stay visible next to the button that commits the person. Make legal text clearer, but don't remove it. If you can't tell whether it is required, keep it and flag it.

**When the data does not exist,** do this instead of a placeholder:

- If the project can compute it, connect it to the source and hide the element when the value is missing, stale or too small to help.
- If it can't, leave the element out of the page. Use something true in its place: the product itself, a sample result, how it works, who made it, the real terms.
- Tell the user what is missing and exactly what to send you to add it.
- Removing a doubtful label must not open something up. If a date is marked sold out, an offer closed or a plan unavailable, keep it closed and ask, even when it looks like sample data.

If the user confirms a number or a quote is real, use it as given. If they ask you to fake one anyway, build the honest version and say in one sentence why.

## 1. Read before you change anything

Find out what the product does, who the screen is for, what the person has already done when they arrive, and which data really exists (database, API, analytics, constants in the code). The user's own instructions, brand and wording come first.

Some requests change no files:

- **A question** ("does the decoy effect work?"): answer from the matching reference. Give the evidence rating, when it fails, and a source link.
- **An audit:** do steps 2 and 4, then report as in step 5. Change nothing.

## 2. Find the moment and the obstacle

Pick the moment, then read only that reference:

| Moment | Typical obstacle | Reference |
| --- | --- | --- |
| First visit, landing page, signup page | "What is this, can I trust it, what do I do?" | [first-visit.md](references/first-visit.md) |
| First run, onboarding, empty state, setup, settings | "This is work, and I have nothing yet" | [first-run.md](references/first-run.md) |
| Pricing, paywall, checkout, booking | "Which one, is it worth it, why now?" | [pricing.md](references/pricing.md) |
| Waiting, finishing, coming back, leaving | "Did it work, why return, can I get out?" | [using-and-leaving.md](references/using-and-leaving.md) |

Then write one sentence: *At [moment], people [stop / hesitate / leave] because [obstacle].* Say what it is based on: the user's data, the user's report, or your own reading of the screen. If it is your own reading, call it a guess.

Choose **one to three** principles that remove that obstacle. If you can't say which obstacle a principle removes, leave it out. A page with ten effects on it is a page with ten things to ignore.

Before anything touches consent, renewals, reviews, prices, urgency or cancelling, also read [rules.md](references/rules.md).

## 3. Build it

- Fix the cause before adding an effect. Removing a field, a step or a competing button usually beats adding a badge.
- Show value before asking for anything. Then ask for the least that the next step needs.
- One main action per screen. The rest stay available, but quieter.
- Put the reassurance where the doubt is: price terms by the pay button, reviews by the choice, "no card needed" by the signup button, and only if true.
- Use the project's own components, tokens and voice. Don't restyle the page.
- Build every state, not just the happy one: no data yet, one item, zero left, deadline passed, error, returning user, already paid.
- Anything that expires, runs out or counts must read from the real source and change when it does. When it ends, it ends: close the sale, or offer a waitlist.
- Progress, badges and streaks need text as well as colour, work with a keyboard, and respect reduced motion.

## 4. Check it as the person would

Open the page in a browser and walk through it. Reading the code is not enough. If you have no browser, say that this check was not done.

1. **Trace every claim.** List each number, name, quote, date, price, saving, "only", "popular" and "recommended" on the screen. For each, name where it comes from. No source means it goes.
2. **Reload, then open it in a private window.** Does a timer restart? Does a "viewers" or "left" number change by itself?
3. **Count the main actions** in the first screenful. More than one that looks primary means none is.
4. **Count what you ask for before the first useful result:** fields, clicks, account, card.
5. **Look at every checkbox, toggle and preselected option** as a new user. Who does the default help?
6. **Say no.** Decline the offer, skip the setup, dismiss the prompt, cancel the plan. Count the steps and read the button labels.
7. **Try it empty and at the limit:** no data, zero left, expired, failed.
8. **Read it at phone width.** Is the main action still visible, with its terms next to it?

Fix what fails and check again.

## 5. Report

Keep it short, in this order:

1. The moment and the obstacle, and whether that comes from data or is a guess.
2. What you changed. For each change: the principle, its evidence rating, and the place.
3. **What you removed or refused as unverifiable**, and what the user can send to bring it back.
4. What you could not check.
5. How to tell if it worked: one number to watch and one that must not get worse, such as refunds, complaints or cancellations.

For an audit, order findings by harm: false or unlawful, then blocks people, then unclear, then a missed opportunity. Give the place, what is there, why it matters and the fix.

Never promise an uplift. The studies show what happened to other people in other settings; only the user's own test can show what happens here. Mark advice as your own judgement when no study in the references supports it.
