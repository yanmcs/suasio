# First visit: "What is this, can I trust it, what do I do?"

Checked 2027-01-01. The **Evidence** line rates how well the research supports using the idea *on a screen*, not how famous it is:

- **Moderate:** the effect is real on average, but its size varies or it was tested in other settings.
- **Mixed:** good studies disagree, or it does not transfer cleanly to products.
- **Pattern:** useful design practice, not a psychological effect.

No principle here is rated strong. Treat each as a reason to try something, then measure.

## One clear next step (Hick's law)

- **Obstacle:** several things ask to be clicked and none is obviously first.
- **Build:** decide the one job of the screen. Make that action the only filled button. Keep the others as links or outlined buttons. Group and label long lists so people can skip to the right part.
- **Skip it when:** people came to browse or compare. Never hide navigation, price or help to look minimal.
- **Forms:** splitting a form into steps is a choice to test, not a rule. Removing fields is the safer win.
- **Example, Google:** the [homepage](https://about.google/company-info/philosophy/) is one search box and two buttons. In your app: "Create an invoice" is the only filled button, and "See a sample" and "Pricing" are links.
- **Evidence: mixed.** Hick's law describes reaction time among a few known, practised signals. A review for interface designers argues it rarely applies to interfaces and does not support "less is better" ([Liu et al. 2020](https://hal.science/hal-02867301v1/document)). In one small test with 20 nurses, a single-page form was rated easier to use than a multi-page one ([Iftikhar et al. 2021](https://humanfactors.jmir.org/2021/2/e25787)). GOV.UK still advises [starting with one thing per page](https://www.gov.uk/service-manual/design/form-structure) and letting user research decide. So call "one main action" sound visual hierarchy, not Hick's law.

## Make one thing different (Von Restorff effect)

- **Obstacle:** the important item looks like everything around it.
- **Build:** quiet the neighbours first, then give one item a different fill, size or position. Add a label or icon, so colour is not the only cue.
- **Skip it when:** something else on the view is already emphasised. Never use it to make "decline" or "cancel" hard to see.
- **Example, Linear:** it [turned its interface down to quieter greys](https://linear.app/now/behind-the-latest-design-refresh), which leaves room for one coloured item. In your app: in a list of paid invoices, only "$1,180 · 12 days late" has colour.
- **Evidence: moderate, for memory.** An item that differs from its neighbours is remembered better ([Hunt 1995](https://link.springer.com/content/pdf/10.3758/BF03214414.pdf)). That it will be noticed first or clicked more is a separate question this research does not answer. Emphasis by colour alone can also fail [WCAG 1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).

## Easy to read (processing fluency)

- **Obstacle:** people have to work out what the words mean.
- **Build:** say what it is and who it is for in the first line. Use the words customers use. Keep contrast legible. Make a button name what happens next.
- **Keep:** price, renewal, cancellation and other required terms. Rewrite them plainly, never delete them. "No hidden fees" and "cancel in one click" must match what the product does.
- **Example, Apple Pay:** [one sheet](https://developer.apple.com/design/human-interface-guidelines/apple-pay) with the card, the total and one action. In your app: "$12 a month. Renews on 1 March. Cancel in Settings at any time."
- **Evidence: mixed.** Statements that are easier to read are judged truer in lab studies ([Reber & Schwarz 1999](https://pubmed.ncbi.nlm.nih.gov/10487787)). No study we found shows that plain wording raises sales. In five experiments, plain-language terms raised trust because they felt easy, but lowered it when people understood what they were agreeing to ([Dagogo-Jack & Samples 2025](https://www.journals.uchicago.edu/doi/abs/10.1086/735026)). If clear terms scare people off, fix the terms.

## Show that others chose it (social proof)

- **Obstacle:** "Is this any good? Is it even real?"
- **Build:** put ratings, reviews or named customers beside the decision they help with. Show the number of reviews, not only the average. One quote that names a specific result, from someone like the buyer, says more than five that say "great product".
- **Sample while building:** a modest rating with a count, and one quote with a made-up name and role.
- **Ask for afterwards:** the source of each number, and written permission for each quote, name, photo or logo.
- **Nothing real by launch?** Hide the block. Show the product working, a sample result, who built it, or how to reach a person. Saying "new" works too.
- **Example, Airbnb:** listings show a rating, a review count and a [Guest Favorite badge](https://www.airbnb.com/help/article/3495). In your app: "I used to chase clients every Friday. Now the reminders do it." Priya N., illustrator, and "4.7 from 212 reviews", above the signup button.
- **Evidence: mixed.** In retail data, products with five reviews were far more likely to be bought than products with none. Most of the gain came from the first few reviews, and purchases peaked at ratings of 4.0 to 4.7, not 5.0 ([Spiegel Research Center](https://spiegel.medill.northwestern.edu/how-online-reviews-influence-sales/)). That is observational and shows a link, not a cause. "People just like you did this" is weaker than its reputation: the well-known hotel towel result did not hold in a German repeat ([Bohner & Schlüter 2014](https://pmc.ncbi.nlm.nih.gov/articles/PMC4118982)).
- **At launch:** invented reviews must be hidden or replaced. See [rules.md](rules.md).

## Give something useful first (reciprocity)

- **Obstacle:** you ask for an email or an account before the person has received anything.
- **Build:** let people run the check, calculator, preview or sample and see the actual result. Then offer to save, send or extend it. Say what the email is for. Keep marketing consent separate and unticked.
- **Skip it when:** the free thing is a teaser with the answer blurred out. That is a wall, not a gift. Never suggest people owe you.
- **Example, HubSpot:** [Website Grader](https://website.grader.com/) gives a free report, but asks for an email address before the score. In your app, do better: show "74 out of 100" and three fixes, then offer to email the report.
- **Evidence: mixed.** People return favours, in person and by post. In one large field experiment, charity letters with a small gift brought 17% more donations, and a large gift 75% more ([Falk 2007](https://doi.org/10.1111/j.1468-0262.2007.00800.x)). The effect can fade within a week ([Burger et al. 1997](http://communicationcache.com/uploads/1/0/8/8/10887248/effects_of_time_on_the_norm_of_reciprocity.pdf)). None of this tested free web tools. The better reason to do it is simple: people can judge a product they have used.
