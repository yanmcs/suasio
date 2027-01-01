# Using it, coming back and leaving: "Did it work, why return, can I get out?"

Checked 2027-01-01. Evidence ratings are explained in [first-visit.md](first-visit.md): moderate, mixed or pattern.

## Show the real work (labor illusion)

- **Obstacle:** a long wait with a spinner. People can't tell if it is working or stuck.
- **Build:** name each step as it really happens, driven by real events: "Reading 12 invoices", then "Matching payments". Past about 10 seconds, show progress and a way to cancel or leave and come back. If a step fails, say which one.
- **Never:** add a delay to a fast result, or play a scripted animation over work that isn't happening. In a prototype with no backend yet, stub the steps and mark them `SAMPLE:`.
- **Skip it when:** the result may be empty or poor. Then be quick and helpful instead.
- **Example, Kayak:** it tells people it [searches hundreds of travel sites at once](https://kayak.com/c/help/about/how-does-kayak-work.61876.faq). In your app: "Read 12 receipts. Matched 9 payments. Checking the 3 that don't match."
- **Evidence: moderate, from one research team.** On simulated travel and dating sites, people valued a service more when a wait showed the work than when it didn't. When the result was bad, showing the effort made it worse ([Buell & Norton 2011](https://www.hbs.edu/ris/Publication%20Files/Norton_Michael_The%20labor%20illusion%20How%20operational_f4269b70-3732-4fc4-8113-72d0c47533e0.pdf)). For timing, use the [0.1, 1 and 10 second limits](https://www.nngroup.com/articles/response-times-3-important-limits/).

## Fix the worst moment and finish well (peak-end rule)

- **Obstacle:** a flow ends in a dead end, or one bad moment spoils it.
- **Build:** find the worst step, usually an error, a wait or a surprise cost, and fix that first. End with what happened, what comes next and one next action. Give receipts, failed payments and cancellation the same care as onboarding.
- **Don't:** neglect the ordinary steps, or use a cheerful ending to cover a charge.
- **Example, Uber:** the ride [ends with the payment already made](https://www.uber.com/us/en/about/how-does-uber-work/) and a rating. In your app: "Invoice sent to Maya. We'll tell you when she opens it."
- **Evidence: mixed for products.** For a short single episode, memory follows the most intense moment and the end. Across 174 results this predicted about as well as the plain average did ([Alaybek et al. 2022](https://ideas.repec.org/a/eee/jobhdp/v170y2022ics0749597822000334.html)). For whole days the average did better and endings were ignored ([Miron-Shatz 2009](https://pubmed.ncbi.nlm.nih.gov/19348533)). So the middle counts too.

## Protect what they built (loss aversion, streaks)

- **Obstacle:** people would like to keep a habit going but forget, or one miss makes them quit.
- **Build:** use a streak only for something the person wants to repeat. Say what counts and when the day ends, in their time zone. Include a pause or repair from the start. Send reminders only to people who turned them on, at a time they chose. After a break, show the total they keep ("41 sessions so far") before the zero. Before data is deleted or a trial ends, tell them early and offer an export.
- **Never:** threaten, shame, sell the repair in a moment of panic, or put a streak on something people should do less, such as spending.
- **Example, Duolingo:** a [streak, and a Streak Freeze](https://blog.duolingo.com/how-duolingo-streak-builds-habit) for the day you miss. In your app: "41 sessions so far. A rest day covered yesterday, so your streak is still 14."
- **Evidence: mixed.** "Losses hurt twice as much" comes from a median of 2.25 among 25 students choosing between lotteries. Later pooled estimates run from about 2 ([Brown et al. 2024](https://www.aeaweb.org/doi/10.1257/jel.20221698)) to 1.3 ([Walasek et al. 2024](https://ideas.repec.org/a/eee/joepsy/v103y2024ics0167487024000485.html)), and one re-analysis finds almost none when gains and losses are equal in size ([Yechiam & Zeif 2025](https://ideas.repec.org/a/eee/joepsy/v107y2025ics0167487025000133.html)). For streaks, seven studies found that people shown a broken streak engaged less than people shown an intact one, and less so when it could be repaired ([Silverman & Barasch 2023](https://udspace.udel.edu/items/42ce576b-8e1f-429a-8541-e29e48dbcfbb)). Duolingo reports that allowing two streak freezes, a *softer* rule, slightly raised daily learners ([Duolingo](https://blog.duolingo.com/how-duolingo-streak-builds-habit)).

## Let people leave

Not one of the 20 principles, but the place where they are most often misused.

- **Build:** a "Cancel plan" link where people look for it, in billing or subscription settings. One screen that states the end date, what they keep and what they lose. One confirm button. Then a confirmation with the date, by email too.
- **You may:** ask one optional question and make one relevant offer (pause, smaller plan), on the same screen as a cancel button that works straight away.
- **Never:** require a call or chat, repeat offers, use labels such as "No, I hate saving money", or make "Keep my plan" the only visible button.
- **Count the steps:** cancelling should not take more than signing up did.
