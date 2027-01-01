# First run: "This is work, and I have nothing yet"

Checked 2027-01-01. Evidence ratings are explained in [first-visit.md](first-visit.md): moderate, mixed or pattern.

## Try before you sign up (foot in the door)

- **Obstacle:** an account, card or long form stands before the first useful result.
- **Build:** let people do the core action first. Ask for an account when it buys them something: saving, syncing, sharing. Carry their work through signup so nothing is retyped or lost. Ask for a card only when they choose to pay. Offer guest checkout.
- **Skip it when:** the product can't work without identity, for example banking, health records or a shared workspace. Then say why you need each detail.
- **Say:** what happens to their data if they leave without an account.
- **Example, ChatGPT:** you can [ask a question without an account](https://help.openai.com/en/articles/9125172-the-chatgpt-home-page) in supported countries, and sign in to keep the history. In your app: "Your invoice is ready", then "Download" or "Save it with a free account".
- **Evidence: mixed, and the name is misleading.** A small favour can lead to a bigger one, but the average effect is small ([Dillard et al. 1984](https://pure.psu.edu/en/publications/sequentialrequest-persuasive-strategies-metaanalysis-of-footinthe/)), and a close repeat of the original study found it fading ([Gamian-Wilk & Dolinski 2020](https://doi.org/10.1177/0033294119872208)). Trying before signup works, when it works, by removing a barrier. In a 2026 survey, 18% of US online shoppers said they had abandoned a purchase because the site wanted an account ([Baymard](https://baymard.com/blog/cart-abandonment-rate)).

## Show less, keep the rest close (progressive disclosure)

- **Obstacle:** every setting is on screen at once.
- **Build:** show what most people need. Put the rest behind one label that says what is inside: "Tax ID and billing address", not "More". Go one level deep, two at most. Open it automatically when something inside needs attention.
- **Never collapse:** total price, renewal terms, consent, cancellation, or a field that is required.
- **Example, Stripe:** by default Checkout asks for a [billing address only when it is needed](https://docs.stripe.com/api/checkout/sessions/create). In your app: client and amount first, with "Tax ID and billing address" folded below.
- **Evidence: pattern.** Expert guidance, not an effect ([Nielsen Norman Group](https://www.nngroup.com/articles/progressive-disclosure/)). Hiding has a cost: in a test with 179 people, hidden desktop menus were used about half as often as visible ones ([NN/g 2016](https://www.nngroup.com/articles/hamburger-menus/)).

## Choose good defaults (default effect)

- **Obstacle:** the person must make decisions they have no basis for yet.
- **Build:** preselect what most people would choose if they understood the question: detected time zone, common units, a sensible duration. Show the value, and let them change it in place.
- **Never preselect:** marketing, notifications, tracking, data sharing, paid extras, or a longer or dearer plan than the one they picked.
- **Test:** would the person thank you for this if they noticed it later?
- **Example, Calendly:** it [detects your time zone and your guest's](https://help.calendly.com/hc/en-us/articles/14078163170071-Time-Zones?locale=en-us). In your app: currency and "Due in 14 days" are filled in, and "Send me tips" is not ticked.
- **Evidence: moderate.** Across 58 studies defaults had a sizeable average effect ([Jachimowicz et al. 2019](https://doi.org/10.1017/bpp.2018.43)), but some studies found none. A 2022 re-analysis that corrected for unpublished results found a small and uncertain effect for the wider group of nudges that includes defaults ([Maier et al. 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9351501)). Quoted figures such as "12% turn it on, 84% leave it on" have no source we could find.

## Make it theirs (endowment effect)

- **Obstacle:** an empty product feels like nobody's, so leaving costs nothing.
- **Build:** let people name something, bring in their own data or start from a template they then change. Keep it when they return. Make export easy.
- **Skip it when:** you would be holding their work back to force an upgrade. Before a trial starts, say what will be locked, deleted or charged when it ends.
- **Example, Notion:** new users get [starter pages chosen from their answers](https://www.notion.com/help/start-with-a-template), to keep or delete. In your app: "Bright Studio. 1 client, 1 draft invoice", in the person's own colour, within the first minute.
- **Evidence: mixed.** People often ask more to give something up than they would pay to get it: about $5.25 against $2.25 to $2.75 for the same mug ([Kahneman et al. 1990](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Behavioral_Decision_Theory/Kahneman_et_al_1990_Experimental_tests.pdf)). With more careful procedures the gap can disappear ([Plott & Zeiler 2005](https://authors.library.caltech.edu/records/61zef-vpy88)). We found no controlled test on software, templates or trials.

## Let them build a small part (IKEA effect)

- **Obstacle:** the product hands over a finished result that people don't trust or recognise as theirs.
- **Build:** one or two choices that visibly change the result, with a preview, that end in something finished. For AI output, let people adjust it before saving.
- **Skip it when:** the effort only exists to make people feel invested, or many people drop out before the end.
- **Example, Figma:** people [copy a community file](https://help.figma.com/hc/en-us/articles/360038510693-Guide-to-the-Figma-Community) and change it. In your app: pick a colour and watch the invoice change.
- **Evidence: moderate.** People bid more for things they built themselves, but only when they finished: $1.46 for completed boxes against $0.59 for boxes stopped two steps short ([Norton et al. 2011](https://www.hbs.edu/ris/Publication%20Files/11-091.pdf)). The studies were small and used physical objects. An unfinished setup loses the benefit.

## Make it easy to pick up again (Zeigarnik effect)

- **Obstacle:** setup was interrupted and the person doesn't know what is left.
- **Build:** save every step. On return, show the one next step and how many remain. Use a short list where each item has a benefit to the user. Let people dismiss it. When it is done, it is done.
- **Never:** add new items after the last one, or invent items to keep the list open.
- **Example, LinkedIn:** a [profile level meter](https://www.linkedin.com/help/learning/answer/391) goes from Intermediate to All-star at seven sections, then disappears. In your app: "Welcome back. 2 steps left", opened on "Add your bank details".
- **Evidence: mixed.** The popular claim, that we remember unfinished tasks better, does not hold: a 2025 meta-analysis found recall about equal (ratio 0.99). What does hold is that people tend to resume an interrupted task: 67% did in the lab, known as the Ovsiankina effect ([Ghibellini & Meier 2025](https://www.nature.com/articles/s41599-025-05000-w)). Those tasks were already started and still at hand, unlike a blank profile field a week later.

## Show how close they are (goal gradient, endowed progress)

- **Obstacle:** the goal feels far away or its size is unknown.
- **Build:** show steps done and steps left in real units: "2 of 5", "3 invoices to go". Count what the person really did, such as creating the account. A head start must be real credit towards the reward, with the reason stated.
- **Never:** start a bar at a made-up percentage, move the goal, or let progress expire without clear notice.
- **Plan for:** the drop after a reward. Show what the finished setup now does for them.
- **Example, Starbucks:** the app [counts Stars towards the next reward](https://about.starbucks.com/press/2026/starbucks-unveils-reimagined-loyalty-program-to-deliver-more-meaningful-value-personalization-and-engagement-to-members/), from 60 Stars for $2 off. In your app: "3 of 5 invoices sent. 2 to go for a free month."
- **Evidence: moderate.** At a car wash, 34% of people given a 10-stamp card with 2 stamps already filled completed it, against 19% given an empty 8-stamp card. Both needed 8 washes ([Nunes & Drèze 2006](https://www.psicologo-milano.it/wp-content/uploads/2013/08/images_immagini_file_endowedloyalty.pdf)). A café card with two bonus stamps was finished about 20% faster ([Kivetz et al. 2006](https://home.uchicago.edu/ourminsky/Goal-Gradient_Illusionary_Goal_Progress.pdf)). Both tested loyalty cards, not onboarding, and people slowed down again after the first reward.
