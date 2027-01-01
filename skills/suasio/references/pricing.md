# Pricing, paywall and checkout: "Which one, is it worth it, why now?"

Checked 2027-01-01. Evidence ratings are explained in [first-visit.md](first-visit.md): moderate, mixed or pattern. Read [rules.md](rules.md) before launch.

If prices and plans exist, don't change them: reorder, relabel and explain them, and propose anything else. If they don't exist yet, make up a sensible set for this product, mark it `SAMPLE:` and ask afterwards.

## Help people choose (choice overload)

- **Obstacle:** the options are hard to compare and people don't yet know what they need.
- **Build:** say who each option is for. Show the few differences that decide it, in the same order in every option. Recommend one, and give the reason ("for teams of 2 to 10"). Offer a question or filter that narrows the list. Keep the full list one click away.
- **Skip it when:** people know what they want. They may be happier with more options.
- **"Most popular" is a claim** that needs sales data by launch. "Recommended for…" with a reason never does, so prefer it.
- **Example, Spotify:** [Discover Weekly](https://newsroom.spotify.com/2025-06-30/discover-weekly-turns-10-celebrating-100-billion-tracks-streamed-and-a-decade-of-personalized-discovery) picks 30 songs for you every Monday. In your app: three templates labelled by who they suit, and "See all 48 templates".
- **Evidence: mixed.** In the famous jam display, nearly 30% of people who stopped at 6 jams bought, against 3% at 24 ([Iyengar & Lepper 2000](https://doi.org/10.1037/0022-3514.79.6.995)). Across 50 experiments the average effect was virtually zero ([Scheibehenne et al. 2010](https://doi.org/10.1086/651235)). A later analysis found it does appear when options are complex, the choice is hard, preferences are unclear or people want to decide quickly ([Chernev et al. 2015](https://doi.org/10.1016/j.jcps.2014.08.002)). There is no magic number of options.

## Give the price a fair comparison (anchoring)

- **Obstacle:** the price stands alone, so people can't tell if it is high.
- **Build:** put it next to something real: another plan you sell, the monthly equivalent of the yearly total, or a cost the user can confirm. Test plan order, high to low against low to high, on revenue and refunds.
- **Not at launch:** a crossed-out price that was not really charged, a "worth $499" nobody pays, or an enterprise plan that isn't for sale.
- **Example, Apple:** on 1 January 2027 the [iPhone page](https://www.apple.com/iphone/) listed the $1,999 model first, then $1,199, $1,099 and $899. In your app: Studio $79, then Pro $29, then Solo $9.
- **Evidence: moderate.** A first number does pull later estimates. For what people will pay, a meta-analysis of 53 studies found a modest effect and calls its own figure an upper bound ([Li et al. 2021](https://eprints.soton.ac.uk/444828)). A repeat of one classic experiment found a much smaller effect ([Maniadis et al. 2014](https://voices.uchicago.edu/jlist/files/2018/09/11-anchoringeffects-13ihkwj.pdf)).

## Make the better deal obvious (decoy effect)

- **The idea:** a clearly worse option makes its neighbour look better.
- **Do:** check whether an existing plan is one almost nobody should buy. Suggest fixing or removing it. If the user wants to try a third plan, it must be worth buying for someone, and it is an experiment.
- **Never:** create a plan whose only purpose is to lose.
- **Example, The Economist:** web $59, print $125, print and web $125, [as retold by Dan Ariely](https://arxiv.org/html/1904.11532v2). In your app: Plus at $26 for 10 clients next to Pro at $29 with no limit.
- **Evidence: mixed.** The well-known Economist figures (16%, 0%, 84%) came from 100 MIT students making a hypothetical choice, not from Economist readers. A repeat of the same kind of offer with 515 people found no benefit, and a larger one with 2,003 was hard to interpret ([Frederick et al. 2014](https://marketing.wharton.upenn.edu/wp-content/uploads/2016/10/The-Limits-of-Attraction-1.pdf)). In 91 further attempts, 11 worked ([Yang & Lynn 2014](https://ecommons.cornell.edu/entities/publication/0c5b506a-f8d3-4a4c-8825-b2c715e9f956)). On the other side, one online diamond shop did gain from it ([Wu & Cosguner 2020](https://doi.org/10.1287/mksc.2020.1231)).

## Say the same fact more clearly (framing)

- **Obstacle:** the offer needs mental arithmetic.
- **Build:** use the form people can picture, then show the plain numbers beside it: "2 months free. $100 a year instead of $120." Calculate it from the real prices. Describe results the product really delivers.
- **Check the sum:** "2 months free" is true only if the yearly price is ten times the monthly one.
- **Never:** show a monthly price in large type for a plan billed yearly without the yearly total next to it.
- **Example, Dropbox:** on 1 January 2027 its [plans page](https://www.dropbox.com/plans) offered "3 free months" on yearly billing. In your app: "2 months free. $290 a year instead of $348."
- **Evidence: moderate for the effect, none for the slogan.** Describing the same outcome as a gain or a loss changes risky choices, and that repeats well ([Klein et al. 2014](https://stanford.edu/~knutson/jdm/klein14.pdf)). We found no controlled test showing "2 months free" beats a percentage. Try it and compare.

## Tell people about real limits (scarcity and urgency)

- **Obstacle:** a true limit exists and people find out too late.
- **Build:** read the number from one value that the booking or sale changes. Say what it counts: "2 seats left on 10 January". Show it beside the action. Update it. At zero, close the sale or offer a waitlist. State a deadline as a date and time with its time zone, and enforce it on the server.
- **Sample while building:** a believable count or date, marked `SAMPLE:`. Ask afterwards where the real one lives.
- **No live source by launch?** Show the fixed fact ("Groups of up to 8") or nothing.
- **Never:** restart a timer for each visitor, extend a "final" deadline, or change a count at random.
- **Example, Booking.com:** "Booked 17 times in the last 24 hours" and "32 more people are also watching" are messages it has used. In your app: "3 of 8 seats left" for Sunday 10 January, and a waitlist for the full date.
- **Evidence: moderate.** Across 131 studies, scarcity raised the *stated intention* to buy ([Barton et al. 2022](https://pure.bond.edu.au/ws/files/182976505/Scarcity_tactics_in_marketing.pdf)). Intention is not a purchase, and no type of scarcity was clearly better than another.
- **A warning, not a model:** Booking.com is often held up as the example to copy. Hungary's competition authority [fined it HUF 2.5 billion in 2020](https://gvh.hu/en/press_room/press_releases/press-releases-2020/gigantic-fine-imposed-on-booking.com-by-the-gvh) for practices that included pressure messages, and [fined it again in 2024](https://gvh.hu/en/press_room/press_releases/press-releases-2024/record-fine-the-gvh-fined-booking-almost-huf-400-million).
