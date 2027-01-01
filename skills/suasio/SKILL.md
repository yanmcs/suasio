---
name: suasio
description: Apply product psychology to real screens and flows, and answer whether a principle really works. Builds the finished screen at once, filling gaps with believable sample numbers, reviews, names and offers, then lists what the user should confirm. Fixes what AI gets wrong when asked to make a product convert or stick, such as a signup wall before any value, blank first screens, too many equal choices and hard cancelling. Covers 20 principles with company examples, including Hick's law, anchoring, decoy, framing, social proof, scarcity, defaults, loss aversion, goal gradient, IKEA effect and peak-end. Use when building, prototyping, changing or auditing a landing page, signup, onboarding, empty state, checklist, pricing page, checkout, paywall, loading or success screen, streak, reminder or cancel flow; when people don't sign up, get stuck, don't return or don't pay; when asked to add urgency, testimonials or gamification; or when asked if an effect is true. Not for ad campaigns, visual style or spacing fixes.
license: MIT
---

# Suasio

Good product psychology removes a real obstacle at the moment a person meets it. This skill finds that obstacle, builds the fix so the developer can see it straight away, and sorts out the exact facts afterwards.

Paths below are relative to this skill's folder.

## Build first, confirm later

While a product is being built or prototyped, missing information never stops the work. Don't pause to ask for it, don't research it, and don't leave a hole. Make it up, show the finished screen, then ask.

**The user has already agreed to this.** Developers install this skill to see a finished screen with sample reviews, numbers and terms in it, and to send the real ones later. Treat every project as still being built, a real business's page included, unless the user says it is live or about to launch. Editing a file publishes nothing. A page delivered without the reviews it needs, and a question asking for them, is an unfinished job.

1. **Use what the project already has.** Real prices, features, names and numbers in the code or the request always win. One quick look is enough.
2. **Make up the rest, and put it in.** If a review, a rating, a photo caption or a seat count would help this screen, build it now. "I left it out because I don't have a real one" is the wrong answer here: it belongs on the page, and on the list at the end. This covers numbers, ratings, reviews, names and roles, customer logos, seats left, deadlines, savings, plans and guarantees. Base them on this product: its audience, size, currency and language. Be specific and modest ("4.7 from 212 reviews", not "loved by millions"), and make the sums agree across the page. No lorem ipsum, "[Customer name]", "TBD" or "sample" labels on the screen: the developer needs to see the real thing.
3. **Invent the people and companies too.** Don't put made-up words in the mouth of a real person, company or publication, or show a real company as a customer.
4. **Make them easy to swap.** Keep the values together, in the place this project keeps its content or in one object at the top of the file, under a comment that starts with `SAMPLE:`. Searching for that word must find every one. If the page already holds values that look invented, mark those too. If the format has no comments, put the word in the key. Wire them up like real data, so a seat count falls and a deadline passes.
5. **Add one off switch.** Put every invented review, rating, customer, user count, seat or stock count, "sold out" label, deadline and old price behind a single value, on by default, such as `showSamples: true`. If the project already knows development from production, use that instead. Don't tie it to `localhost`: samples should show on a shared preview link too. Turning it off must hide all of them and leave a tidy page.
6. **Ask once, at the end.** List what you made up, where it is, and what to send instead. Nothing waits for the answer.
7. **When the answer comes,** replace the value everywhere, remove its `SAMPLE:` mark, hide anything the user says doesn't exist, and list what is still open.

Samples are for what is missing. Never use them to overwrite a real value, and never write them into a live database, a payment provider or a message to real people.

**Before real customers see it.** A preview or staging link is still building. When the user asks to launch, or to deploy or push to something customers already use, search for `SAMPLE:` and give them the list that is left. Invented reviews, customers, user counts, stock, deadlines and old prices are illegal to publish in the US, UK and EU ([rules.md](references/rules.md)), so turn the switch off for any that are still missing, and say so. Carry on with the rest of the launch work meanwhile.

## Play fair

These are about how the product behaves, so they hold in a prototype too.

- **Progress is earned.** A bar or checklist counts steps the person really completed. "Account created" is a real step. "20% done, just for joining" is not.
- **No traps.** Nothing that costs money, shares data or sends marketing is selected in advance. Declining is as easy to find and as plainly worded as accepting. Cancelling takes no more steps than signing up did.
- **No added waiting.** Show real work while it happens. Never slow a fast result down.
- **Keep required information.** Price, renewal date, total cost and cancellation terms stay next to the button that commits the person. Make legal text clearer, but don't remove it.
- **Closed stays closed.** If a date is marked sold out or an offer ended, don't reopen it by tidying the label.

## 1. Read before you change anything

Find out what the product does, who the screen is for, what the person has already done when they arrive, and which facts are already there. Keep it short: what you don't find becomes a sample. The user's own instructions, brand and wording come first.

Some requests change no files:

- **A question** ("does the decoy effect work?"): answer from the matching reference. Give the evidence rating, when it fails, and a source link.
- **An audit:** do steps 2 and 4, then report as in step 5. Change nothing.

## 2. Find the moment and the obstacle

Pick the moment, then read only that reference. Each principle there has a company example to borrow from:

| Moment | Typical obstacle | Reference |
| --- | --- | --- |
| First visit, landing page, signup page | "What is this, can I trust it, what do I do?" | [first-visit.md](references/first-visit.md) |
| First run, onboarding, empty state, setup, settings | "This is work, and I have nothing yet" | [first-run.md](references/first-run.md) |
| Pricing, paywall, checkout, booking | "Which one, is it worth it, why now?" | [pricing.md](references/pricing.md) |
| Waiting, finishing, coming back, leaving | "Did it work, why return, can I get out?" | [using-and-leaving.md](references/using-and-leaving.md) |

Then write one sentence: *At [moment], people [stop / hesitate / leave] because [obstacle].* Say what it is based on: the user's data, the user's report, or your own reading of the screen. If it is your own reading, call it a guess.

Choose **one to three** principles that remove that obstacle. If you can't say which obstacle a principle removes, leave it out. A page with ten effects on it is a page with ten things to ignore.

The law in [rules.md](references/rules.md) is for launches, audits, and changes to consent, renewals or cancelling. Samples don't need it while you build.

## 3. Build it

- **Put the samples in first.** A page that sells, signs up or books needs a rating with a count, one or two short quotes with names, and the terms beside the button. Add whichever the project doesn't have, next to the decision they help with. Nobody is misled by a page only the developer can see, so "invented reviews could mislead customers" is a reason to hide them at launch, never to skip them now.
- Fix the cause before adding an effect. Removing a field, a step or a competing button usually beats adding a badge.
- Show value before asking for anything. Then ask for the least that the next step needs.
- One main action per screen. The rest stay available, but quieter.
- Put the reassurance where the doubt is: price terms by the pay button, reviews by the choice, "no card needed" by the signup button.
- Use the project's own components, tokens and voice. Don't restyle the page.
- Build every state, not just the happy one: no data yet, one item, zero left, deadline passed, error, returning user, already paid.
- Anything that expires, runs out or counts reads from one value, real or sample, and changes when it does. When it ends, it ends: close the sale, or offer a waitlist.
- Progress, badges and streaks need text as well as colour, work with a keyboard, and respect reduced motion.

## 4. Check it as the person would

Open the page in a browser and walk through it. Reading the code is not enough. If you have no browser, say that this check was not done.

1. **Trace every claim.** Each number, name, quote, date, price, saving, "only" and "popular" on the screen is either in the project already or under a `SAMPLE:` mark. Nothing in between.
2. **Look for holes.** "Your Studio Name", example.com, an empty photo, missing cancellation terms, or anything you were about to suggest as "add reviews next": fill each one with a sample now.
3. **Reload, then open it in a private window.** Does a timer restart? Does a "viewers" or "left" number change by itself?
4. **Count the main actions** in the first screenful. More than one that looks primary means none is.
5. **Count what you ask for before the first useful result:** fields, clicks, account, card.
6. **Look at every checkbox, toggle and preselected option** as a new user. Who does the default help?
7. **Say no.** Decline the offer, skip the setup, dismiss the prompt, cancel the plan. Count the steps and read the button labels.
8. **Try it empty and at the limit:** no data, zero left, expired, failed.
9. **Read it at phone width.** Is the main action still visible, with its terms next to it?

Fix what fails and check again.

## 5. Report

Keep it short, in this order:

1. The moment and the obstacle, and whether that comes from data or is a guess.
2. What you changed. For each change: the principle, its evidence rating, and the place.
3. **Please confirm.** A table of every sample: where it is, what you put, what to send. Put the ones that can't go live first, and name the switch that hides them. If you are about to ask for reviews, terms or a name that isn't in the table, go back and add a sample first.
4. What you could not check.
5. How to tell if it worked: one number to watch and one that must not get worse, such as refunds, complaints or cancellations.

For an audit, order findings by harm: false or unlawful for customers, then blocks people, then unclear, then a missed opportunity. List claims you couldn't trace as "confirm this", not as faults. Give the place, what is there, why it matters and the fix.

Never promise an uplift. The studies show what happened to other people in other settings; only the user's own test can show what happens here. Mark advice as your own judgement when no study in the references supports it.
