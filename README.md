<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/logo-dark.svg">
    <img src="docs/media/logo.svg" width="300" alt="Suasio">
  </picture>
</h1>

<p align="center"><b>Product psychology for your app, from the first draft.</b></p>

<p>
  <img src="docs/media/pairs/invoice-landing-before.png" width="410" alt="An invoicing app, before. Two filled buttons compete for the first tap. Asks for an email before you can make an invoice. No reviews from other freelancers.">
  <img src="docs/media/pairs/invoice-landing-after.png" width="410" alt="An invoicing app, after. Hick&#x27;s law, from Google: One filled button. The rest are quiet; Reciprocity, from HubSpot: A free tool first. Ours needs no email; Social proof, from Airbnb: Rating, review count and a quote.">
</p>

<sub>A real result from one request: `/suasio Use the ideas from Google, Airbnb and HubSpot on this page.` The rating and the quote are samples, marked in the code and listed for you to replace. [Files](examples/invoice-landing)</sub>

Suasio is a skill for Claude Code, Codex and Google Antigravity. It finds where people get stuck in your product, picks one to three ideas from psychology that fit, and builds them.

**You see the finished screen first.** If there is no rating, quote or seat count yet, Suasio makes up a believable one for your product and carries on. At the end it gives you a list of what to replace, and swaps in the real details when you send them.

<p align="center">20 principles, each with an example from a product you know</p>

<p align="center">
  <a href="#hicks-law"><img src="docs/media/brands/google.svg" width="36" alt="Google: Hick's law" title="Google: Hick's law"></a>
  <a href="#von-restorff"><img src="docs/media/brands/linear.svg" width="36" alt="Linear: Von Restorff effect" title="Linear: Von Restorff effect"></a>
  <a href="#processing-fluency"><img src="docs/media/brands/applepay.svg" width="36" alt="Apple Pay: Processing fluency" title="Apple Pay: Processing fluency"></a>
  <a href="#social-proof"><img src="docs/media/brands/airbnb.svg" width="36" alt="Airbnb: Social proof" title="Airbnb: Social proof"></a>
  <a href="#reciprocity"><img src="docs/media/brands/hubspot.svg" width="36" alt="HubSpot: Reciprocity" title="HubSpot: Reciprocity"></a>
  <a href="#foot-in-the-door"><img src="docs/media/brands/openai.svg" width="36" alt="ChatGPT: Foot in the door" title="ChatGPT: Foot in the door"></a>
  <a href="#progressive-disclosure"><img src="docs/media/brands/stripe.svg" width="36" alt="Stripe: Progressive disclosure" title="Stripe: Progressive disclosure"></a>
  <a href="#default-effect"><img src="docs/media/brands/calendly.svg" width="36" alt="Calendly: Default effect" title="Calendly: Default effect"></a>
  <a href="#endowment-effect"><img src="docs/media/brands/notion.svg" width="36" alt="Notion: Endowment effect" title="Notion: Endowment effect"></a>
  <a href="#ikea-effect"><img src="docs/media/brands/figma.svg" width="36" alt="Figma: IKEA effect" title="Figma: IKEA effect"></a>
  <a href="#zeigarnik-effect"><img src="docs/media/brands/linkedin.svg" width="36" alt="LinkedIn: Zeigarnik effect" title="LinkedIn: Zeigarnik effect"></a>
  <a href="#goal-gradient"><img src="docs/media/brands/starbucks.svg" width="36" alt="Starbucks: Goal gradient" title="Starbucks: Goal gradient"></a>
  <a href="#choice-overload"><img src="docs/media/brands/spotify.svg" width="36" alt="Spotify: Choice overload" title="Spotify: Choice overload"></a>
  <a href="#anchoring"><img src="docs/media/brands/apple.svg" width="36" alt="Apple: Anchoring" title="Apple: Anchoring"></a>
  <a href="#decoy-effect"><img src="docs/media/brands/economist.svg" width="36" alt="The Economist: Decoy effect" title="The Economist: Decoy effect"></a>
  <a href="#framing"><img src="docs/media/brands/dropbox.svg" width="36" alt="Dropbox: Framing" title="Dropbox: Framing"></a>
  <a href="#scarcity"><img src="docs/media/brands/bookingdotcom.svg" width="36" alt="Booking.com: Scarcity and urgency" title="Booking.com: Scarcity and urgency"></a>
  <a href="#labor-illusion"><img src="docs/media/brands/kayak.svg" width="36" alt="Kayak: Labor illusion" title="Kayak: Labor illusion"></a>
  <a href="#peak-end"><img src="docs/media/brands/uber.svg" width="36" alt="Uber: Peak-end rule" title="Uber: Peak-end rule"></a>
  <a href="#loss-aversion"><img src="docs/media/brands/duolingo.svg" width="36" alt="Duolingo: Loss aversion" title="Duolingo: Loss aversion"></a>
</p>

## Install

**The easy way: paste this to your agent**

```text
Install the Suasio skill from https://github.com/yanmcs/suasio
so you can use it in all my projects.

Copy the whole folder skills/suasio from that repo into your own
personal skills folder:
- Claude Code: ~/.claude/skills
- Codex: ~/.agents/skills
- Antigravity: ~/.gemini/config/skills

If a suasio folder is already there, ask me before replacing it.
Change nothing else. Then tell me where you put it and whether I
need to start a new session.
```

**Claude Code**, as a plugin:

```bash
claude plugin install suasio --marketplace yanmcs/suasio
```

**Codex**, typed in a session:

```text
$skill-installer install https://github.com/yanmcs/suasio/tree/main/skills/suasio
```

**Any agent**, with npm:

```bash
npx skills add yanmcs/suasio
```

<details>
<summary>By hand, for one project, older versions, and updates</summary>

**By hand.** Use the folder your agent reads:

| Agent | All projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |

```bash
git clone https://github.com/yanmcs/suasio
mkdir -p ~/.claude/skills && cp -r suasio/skills/suasio ~/.claude/skills/
```

**Older Claude Code**, without `--marketplace`:

```bash
claude plugin marketplace add yanmcs/suasio
claude plugin install suasio@suasio
```

**One project only:** add `--scope project` to the Claude Code command.

**Update the plugin:** `claude plugin update suasio@suasio`

</details>

Suasio is plain text, with nothing to run. Its results have been tested with Claude only.

## Use

Type `/suasio` with what you want (`$suasio` in Codex), or just ask in your own words. If you installed the plugin and `/suasio` doesn't appear, use `/suasio:suasio`.

```text
/suasio new users sign up but never finish setup, fix it
/suasio audit the pricing page, don't change anything
/suasio add urgency to this booking page
/suasio use the ideas from Duolingo and Starbucks on this screen
/suasio build a pricing page for this app, make up what's missing
/suasio here are the real numbers: 41 beta users, no rating yet
```

<details>
<summary>More things to ask</summary>

**Check what is there**

- `What on this page is still a sample?`
- `Is anything here misleading?`
- `How many steps does it take to cancel? Is it fair?`
- `What do we ask for before people see any value?`

**Fix one moment**

- `The dashboard is empty on first login. Give people a way in.`
- `People can't tell our three plans apart.`
- `This import takes 20 seconds. Make the wait less worrying.`
- `Add a streak to the practice screen without making people feel guilty.`

**Ask about the evidence**

- `Does the decoy effect really work?`
- `Is it true that losses hurt twice as much?`
- `Should we show the most expensive plan first?`

</details>

## Before and after

Claude Haiku wrote each "before" page from a plain request. Claude Opus then changed it with Suasio, from one request that names the companies. Each logo marks what changed, and the idea it comes from.

### A budgeting app, first screen

`/suasio Use the ideas from ChatGPT, Stripe and Calendly on this page.`

<p>
  <img src="docs/media/pairs/budget-signup-before.png" width="410" alt="A budgeting app, first screen, before. You must sign up before you can try it. Name, email and password come first. Every field on this screen is empty.">
  <img src="docs/media/pairs/budget-signup-after.png" width="410" alt="A budgeting app, first screen, after. Foot in the door, from ChatGPT: See your number first. Sign up later; Progressive disclosure, from Stripe: Only income now. Email and password wait; Default effect, from Calendly: Currency is set from your time zone.">
</p>

### A website builder, right after signup

`/suasio Use the ideas from Notion, Figma and LinkedIn on this page.`

<p>
  <img src="docs/media/pairs/shop-setup-before.png" width="410" alt="A website builder, right after signup, before. An empty shop at &quot;yourshop.shopfront.site&quot;. Picking a theme is a chore on a list. Four equal steps, and no clear place to start.">
  <img src="docs/media/pairs/shop-setup-after.png" width="410" alt="A website builder, right after signup, after. Endowment effect, from Notion: Your shop name and 4 products are there; IKEA effect, from Figma: Tap a colour and your shop changes; Zeigarnik effect, from LinkedIn: A level, what is left, and the next step.">
</p>

### Pricing for a meeting notes app

`/suasio Use the ideas from Apple, Dropbox and The Economist on this page.`

<p>
  <img src="docs/media/pairs/notes-pricing-before.png" width="410" alt="Pricing for a meeting notes app, before. The $0 plan sets the first impression. &quot;Save up to 25%&quot;, but not how much money that is. Only one plan fits on the first screen.">
  <img src="docs/media/pairs/notes-pricing-after.png" width="410" alt="Pricing for a meeting notes app, after. Anchoring, from Apple: The $20 plan comes first; Framing, from Dropbox: &quot;3 months free&quot;, with the exact sum; Decoy effect, from The Economist: A new $10 plan makes Pro look better.">
</p>

### Booking a surf lesson

`/suasio Use the ideas from Booking.com, Linear and Apple Pay on this page.`

<p>
  <img src="docs/media/pairs/surf-booking-before.png" width="410" alt="Booking a surf lesson, before. &quot;Sunset session&quot;, but not how many spots are left. Nothing marks a time that is nearly full. Rebooking terms wait until the last step.">
  <img src="docs/media/pairs/surf-booking-after.png" width="410" alt="Booking a surf lesson, after. Scarcity, from Booking.com: Shows spots left. No pressure messages; Von Restorff effect, from Linear: The last spot is the one in red; Processing fluency, from Apple Pay: Terms now sit with the total and button.">
</p>

### A guitar practice app, the day after a missed day

`/suasio Use the ideas from Duolingo, Starbucks and Spotify on this page.`

<p>
  <img src="docs/media/pairs/guitar-practice-before.png" width="410" alt="A guitar practice app, the day after a missed day, before. One missed day resets a 14-day streak to 0. 62 of 100 minutes, but for what? One fixed session, or a list of 48 lessons below.">
  <img src="docs/media/pairs/guitar-practice-after.png" width="410" alt="A guitar practice app, the day after a missed day, after. Loss aversion, from Duolingo: A rest day keeps the 14-day streak; Goal gradient, from Starbucks: 38 minutes left to earn a reward; Choice overload, from Spotify: Three picks, each with a reason.">
</p>

These are real pages in a phone-sized browser. We added the outlines, logos and notes. The reviews, prices, spots left, rewards and the new $10 plan are samples. We haven't measured whether these pages convert better, and another run will give a different page. The full requests and files are in [examples](examples).

## All 20 principles

Select a principle for how to build it, when to skip it, and the research.

| | Principle | How they do it | In your app |
| --- | --- | --- | --- |
| <a name="hicks-law" href="skills/suasio/references/first-visit.md#one-clear-next-step-hicks-law"><img src="docs/media/brands/google.svg" width="36" alt="Google"></a> | **[Hick's law](skills/suasio/references/first-visit.md#one-clear-next-step-hicks-law)**<br>Google | One search box and two buttons. | One filled button. Everything else is quieter. |
| <a name="von-restorff" href="skills/suasio/references/first-visit.md#make-one-thing-different-von-restorff-effect"><img src="docs/media/brands/linear.svg" width="36" alt="Linear"></a> | **[Von Restorff effect](skills/suasio/references/first-visit.md#make-one-thing-different-von-restorff-effect)**<br>Linear | Calm grey, so the one coloured item stands out. | Only the late invoice gets colour, and a label. |
| <a name="processing-fluency" href="skills/suasio/references/first-visit.md#easy-to-read-processing-fluency"><img src="docs/media/brands/applepay.svg" width="36" alt="Apple Pay"></a> | **[Processing fluency](skills/suasio/references/first-visit.md#easy-to-read-processing-fluency)**<br>Apple Pay | Card, total and one action on a single sheet. | The terms in words anyone can read. |
| <a name="social-proof" href="skills/suasio/references/first-visit.md#show-that-others-chose-it-social-proof"><img src="docs/media/brands/airbnb.svg" width="36" alt="Airbnb"></a> | **[Social proof](skills/suasio/references/first-visit.md#show-that-others-chose-it-social-proof)**<br>Airbnb | Badge, rating and review count, right on the listing. | A rating and one specific quote, by the button. |
| <a name="reciprocity" href="skills/suasio/references/first-visit.md#give-something-useful-first-reciprocity"><img src="docs/media/brands/hubspot.svg" width="36" alt="HubSpot"></a> | **[Reciprocity](skills/suasio/references/first-visit.md#give-something-useful-first-reciprocity)**<br>HubSpot | A free website report. It asks for an email first. | Show the result first, then offer to send it. |
| <a name="foot-in-the-door" href="skills/suasio/references/first-run.md#try-before-you-sign-up-foot-in-the-door"><img src="docs/media/brands/openai.svg" width="36" alt="ChatGPT"></a> | **[Foot in the door](skills/suasio/references/first-run.md#try-before-you-sign-up-foot-in-the-door)**<br>ChatGPT | You can ask a question before you make an account. | Let people do the job, then offer to save it. |
| <a name="progressive-disclosure" href="skills/suasio/references/first-run.md#show-less-keep-the-rest-close-progressive-disclosure"><img src="docs/media/brands/stripe.svg" width="36" alt="Stripe"></a> | **[Progressive disclosure](skills/suasio/references/first-run.md#show-less-keep-the-rest-close-progressive-disclosure)**<br>Stripe | Checkout asks for a billing address only if needed. | Two fields, with the rest one click away. |
| <a name="default-effect" href="skills/suasio/references/first-run.md#choose-good-defaults-default-effect"><img src="docs/media/brands/calendly.svg" width="36" alt="Calendly"></a> | **[Default effect](skills/suasio/references/first-run.md#choose-good-defaults-default-effect)**<br>Calendly | It detects your time zone, and your guest's. | Good guesses filled in. Marketing left unticked. |
| <a name="endowment-effect" href="skills/suasio/references/first-run.md#make-it-theirs-endowment-effect"><img src="docs/media/brands/notion.svg" width="36" alt="Notion"></a> | **[Endowment effect](skills/suasio/references/first-run.md#make-it-theirs-endowment-effect)**<br>Notion | Starter pages, picked from your answers. | Their name, colour and first client from minute one. |
| <a name="ikea-effect" href="skills/suasio/references/first-run.md#let-them-build-a-small-part-ikea-effect"><img src="docs/media/brands/figma.svg" width="36" alt="Figma"></a> | **[IKEA effect](skills/suasio/references/first-run.md#let-them-build-a-small-part-ikea-effect)**<br>Figma | Copy a community file, then make it yours. | One choice that changes the result as they watch. |
| <a name="zeigarnik-effect" href="skills/suasio/references/first-run.md#make-it-easy-to-pick-up-again-zeigarnik-effect"><img src="docs/media/brands/linkedin.svg" width="36" alt="LinkedIn"></a> | **[Zeigarnik effect](skills/suasio/references/first-run.md#make-it-easy-to-pick-up-again-zeigarnik-effect)**<br>LinkedIn | A profile meter that names the next level. | Say what is left, and open on the next step. |
| <a name="goal-gradient" href="skills/suasio/references/first-run.md#show-how-close-they-are-goal-gradient-endowed-progress"><img src="docs/media/brands/starbucks.svg" width="36" alt="Starbucks"></a> | **[Goal gradient](skills/suasio/references/first-run.md#show-how-close-they-are-goal-gradient-endowed-progress)**<br>Starbucks | Every Star shows how close the next reward is. | Count real steps, and say how many are left. |
| <a name="choice-overload" href="skills/suasio/references/pricing.md#help-people-choose-choice-overload"><img src="docs/media/brands/spotify.svg" width="36" alt="Spotify"></a> | **[Choice overload](skills/suasio/references/pricing.md#help-people-choose-choice-overload)**<br>Spotify | Thirty songs, picked for you every Monday. | Three good picks, with the full list behind them. |
| <a name="anchoring" href="skills/suasio/references/pricing.md#give-the-price-a-fair-comparison-anchoring"><img src="docs/media/brands/apple.svg" width="36" alt="Apple"></a> | **[Anchoring](skills/suasio/references/pricing.md#give-the-price-a-fair-comparison-anchoring)**<br>Apple | The iPhone page opens with the $1,999 model. | Put the top plan first, and see if it helps. |
| <a name="decoy-effect" href="skills/suasio/references/pricing.md#make-the-better-deal-obvious-decoy-effect"><img src="docs/media/brands/economist.svg" width="36" alt="The Economist"></a> | **[Decoy effect](skills/suasio/references/pricing.md#make-the-better-deal-obvious-decoy-effect)**<br>The Economist | Print cost the same as print and web together. | A $3 step makes the bigger plan easy to choose. |
| <a name="framing" href="skills/suasio/references/pricing.md#say-the-same-fact-more-clearly-framing"><img src="docs/media/brands/dropbox.svg" width="36" alt="Dropbox"></a> | **[Framing](skills/suasio/references/pricing.md#say-the-same-fact-more-clearly-framing)**<br>Dropbox | It says &quot;3 free months&quot;, not a percentage. | The easy version first, the exact sum beside it. |
| <a name="scarcity" href="skills/suasio/references/pricing.md#tell-people-about-real-limits-scarcity-and-urgency"><img src="docs/media/brands/bookingdotcom.svg" width="36" alt="Booking.com"></a> | **[Scarcity and urgency](skills/suasio/references/pricing.md#tell-people-about-real-limits-scarcity-and-urgency)**<br>Booking.com | Pressure messages. Hungary fined it for them. | The seats left, for that date, beside the button. |
| <a name="labor-illusion" href="skills/suasio/references/using-and-leaving.md#show-the-real-work-labor-illusion"><img src="docs/media/brands/kayak.svg" width="36" alt="Kayak"></a> | **[Labor illusion](skills/suasio/references/using-and-leaving.md#show-the-real-work-labor-illusion)**<br>Kayak | It tells you it searches hundreds of sites at once. | Name each step while it really happens. |
| <a name="peak-end" href="skills/suasio/references/using-and-leaving.md#fix-the-worst-moment-and-finish-well-peak-end-rule"><img src="docs/media/brands/uber.svg" width="36" alt="Uber"></a> | **[Peak-end rule](skills/suasio/references/using-and-leaving.md#fix-the-worst-moment-and-finish-well-peak-end-rule)**<br>Uber | The ride ends with the payment already done. | Finish with what happened and what comes next. |
| <a name="loss-aversion" href="skills/suasio/references/using-and-leaving.md#protect-what-they-built-loss-aversion-streaks"><img src="docs/media/brands/duolingo.svg" width="36" alt="Duolingo"></a> | **[Loss aversion](skills/suasio/references/using-and-leaving.md#protect-what-they-built-loss-aversion-streaks)**<br>Duolingo | A streak, and a freeze for the day you miss. | Show what they keep, even after a missed day. |

<sub>A company appears because its product shows the idea. We don't know that it was designed that way, or that it raised sales. Facts checked on 1 January 2027, with a source for each company in the linked guides.</sub>

## Build first, confirm later

| While you build | When you have the details | Before you launch |
| --- | --- | --- |
| Fills gaps with sample reviews, numbers, names, offers and dates that suit your product | You send the real ones, in any order. It replaces them everywhere | Lists every sample still there |
| Uses your real prices and features wherever they exist | Hides what you say doesn't exist | Carries on with the rest of the launch |
| Marks every sample `SAMPLE:` in the code, never on the screen | Tells you what is still open | Hides invented reviews, user counts, stock, deadlines and old prices with one setting, such as `showSamples: false` |

Invented reviews, customers, stock and deadlines are fine in a prototype. Showing them to real customers is illegal in the US, UK and EU, which is why the last column exists.

## What it fixes

| The mistake | What Suasio does |
| --- | --- |
| Asks for an account before showing anything | Lets people try first, and asks when an account is useful to them |
| Leaves the first screen blank | Starts people with something of their own and one next step |
| Shows every option and setting at once | Leads with one, keeps the rest close |
| Says "loved by teams everywhere" | Puts a specific rating and quote by the button |
| Leaves prices with nothing to compare | Says who each plan is for and does the sums |
| Shows a spinner for 20 seconds | Names each step as it happens |
| Preselects the option that suits the company | Preselects what the person would choose, and never consent or paid extras |
| Makes "Keep my plan" loud and "Cancel" quiet | Keeps leaving as easy as joining |

It does not write ad campaigns, choose colours or fix spacing. For hierarchy and layout, use its sister skill, [Mensura](https://github.com/yanmcs/mensura).

## A real audit

Ask for an audit and it reports without changing anything.

<details>
<summary>See the report</summary>

From a run on [a subscription settings page](examples/cancel-audit), shortened. The request was `/suasio audit this page, don't change anything.`

> **The cancel path is mostly fair, but one offer states the wrong price.**
>
> **False or possibly unlawful**
> - **The 50% offer shows the wrong price.** "$5.00 a month" is typed into the text, so it's right only for Plus. A Family customer is told $5.00, and $7.50 is applied. Fix: calculate the price from the current plan, and name the regular price and the date it returns.
>
> **Blocks people**
> - **"Update" card does nothing** beyond showing a message. Someone with a failing card is stuck.
>
> **Unclear**
> - **Downgrading hides what's lost.** Basic lists 5 saved recipes a week and no meal plans, while this account has 128 recipes and 46 plans.
>
> **What already works**
> - A visible cancel button that states the end date first, plainly worded decline buttons, nothing preselected, and no countdowns.

</details>

## What you may have heard

This project started from [a popular post](https://x.com/Abdraza33602160/status/2138402020180582413) that lists 20 principles with examples from famous products. Before turning it into a skill, we looked for the source of each claim.

| The claim | What we found |
| --- | --- |
| The Economist's third option pushed 84% of its readers to the bundle | They were [100 MIT students](https://arxiv.org/html/1904.11532v2) making a hypothetical choice. A similar subscription offer tested with 515 people [showed no benefit](https://marketing.wharton.upenn.edu/wp-content/uploads/2016/10/The-Limits-of-Attraction-1.pdf) |
| Losing something hurts twice as much as gaining it | The figure comes from [25 students](https://psych.fullerton.edu/mbirnbaum/teaching/psych466/articles/Tversky_Kahneman_JRU_92.pdf) choosing between lotteries. Later estimates run from about 2 down to almost no difference |
| Too much choice freezes people | Across 50 experiments, the average effect was [virtually zero](https://doi.org/10.1086/651235). It appears when options are complex or preferences are unclear |
| We remember unfinished tasks better | [We don't](https://www.nature.com/articles/s41599-025-05000-w). We do tend to go back and finish them |
| Only the peak and the end matter | The plain average predicts memory [about as well](https://ideas.repec.org/a/eee/jobhdp/v170y2022ics0749597822000334.html) |
| HubSpot's Website Grader gives value before asking for anything | It [asks for your email](https://website.grader.com/) before it shows the score |
| Booking.com shows how to do urgency | Hungary [fined it HUF 2.5 billion](https://gvh.hu/en/press_room/press_releases/press-releases-2020/gigantic-fine-imposed-on-booking.com-by-the-gvh) for practices that included its pressure messages |

The ideas can still be useful. They are reasons to try something, not promises.

## How strong is the evidence?

How well research supports using each idea on a screen. We rated none of them strong, so treat each one as a reason to try something, then measure.

<details>
<summary>See all 20 ratings</summary>

| Moment | Principle | Evidence |
| --- | --- | --- |
| **[First visit](skills/suasio/references/first-visit.md)** | Hick's law | Mixed |
| | Von Restorff effect | Moderate, for memory |
| | Processing fluency | Mixed |
| | Social proof | Mixed |
| | Reciprocity | Mixed |
| **[First run](skills/suasio/references/first-run.md)** | Foot in the door | Mixed |
| | Progressive disclosure | Design pattern |
| | Default effect | Moderate |
| | Endowment effect | Mixed |
| | IKEA effect | Moderate |
| | Zeigarnik effect | Mixed |
| | Goal gradient | Moderate |
| **[Pricing](skills/suasio/references/pricing.md)** | Choice overload | Mixed |
| | Anchoring | Moderate |
| | Decoy effect | Mixed |
| | Framing | Moderate |
| | Scarcity | Moderate, for intention |
| **[Using and leaving](skills/suasio/references/using-and-leaving.md)** | Labor illusion | Moderate |
| | Peak-end rule | Mixed |
| | Loss aversion | Mixed |

</details>

## How it works

1. **Reads your project** for what is already there.
2. **Names the moment and the obstacle.** Without your data, it calls this a guess.
3. **Picks one to three principles** that remove that obstacle, and drops the rest.
4. **Builds the finished screen**, with samples where facts are missing, and handles the awkward states: no data, zero left, expired, already paid.
5. **Walks through it as a customer**, including reloading and trying to say no.
6. **Reports** what changed, what to confirm, and what to measure.

A separate file maps the [US, UK and EU rules](skills/suasio/references/rules.md) on reviews, urgency, defaults and cancelling, as checked on 1 January 2027. It is not legal advice.

## Limits

- Samples look real on purpose. Search your code for `SAMPLE:` before you launch.
- It can't tell whether a detail you send is true. It takes your word for it.
- Some studies were read as abstracts only, and most were not done on software. Each entry says where the evidence stops.
- It is a written guide, so an agent can still miss something. Read the report before you ship.

If a source or a company example looks wrong or out of date, please open an issue with a link.

## Licence

[MIT](LICENSE). The licence covers the text, example pages and images here, not the company logos. This is an independent project, not affiliated with or endorsed by any company named here. Names, logos and trademarks belong to their owners and are shown only to say whose product an example comes from.

## References

| Principle | Main sources |
| --- | --- |
| Hick's law | [Liu et al. 2020](https://hal.science/hal-02867301v1/document) · [Iftikhar et al. 2021](https://humanfactors.jmir.org/2021/2/e25787) · [GOV.UK Service Manual](https://www.gov.uk/service-manual/design/form-structure) |
| Von Restorff effect | [Hunt 1995](https://link.springer.com/content/pdf/10.3758/BF03214414.pdf) · [WCAG 1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) |
| Processing fluency | [Reber & Schwarz 1999](https://pubmed.ncbi.nlm.nih.gov/10487787) · [Dagogo-Jack & Samples 2025](https://www.journals.uchicago.edu/doi/abs/10.1086/735026) |
| Social proof | [Spiegel Research Center](https://spiegel.medill.northwestern.edu/how-online-reviews-influence-sales/) · [Bohner & Schlüter 2014](https://pmc.ncbi.nlm.nih.gov/articles/PMC4118982) |
| Reciprocity | [Falk 2007](https://doi.org/10.1111/j.1468-0262.2007.00800.x) · [Burger et al. 1997](http://communicationcache.com/uploads/1/0/8/8/10887248/effects_of_time_on_the_norm_of_reciprocity.pdf) · [Website Grader](https://website.grader.com/) |
| Foot in the door | [Dillard et al. 1984](https://pure.psu.edu/en/publications/sequentialrequest-persuasive-strategies-metaanalysis-of-footinthe/) · [Gamian-Wilk & Dolinski 2020](https://doi.org/10.1177/0033294119872208) · [Baymard 2026](https://baymard.com/blog/cart-abandonment-rate) |
| Progressive disclosure | [Nielsen Norman Group](https://www.nngroup.com/articles/progressive-disclosure/) · [NN/g on hidden menus](https://www.nngroup.com/articles/hamburger-menus/) |
| Default effect | [Jachimowicz et al. 2019](https://doi.org/10.1017/bpp.2018.43) · [Maier et al. 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9351501) |
| Endowment effect | [Kahneman et al. 1990](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Behavioral_Decision_Theory/Kahneman_et_al_1990_Experimental_tests.pdf) · [Plott & Zeiler 2005](https://authors.library.caltech.edu/records/61zef-vpy88) |
| IKEA effect | [Norton et al. 2011](https://www.hbs.edu/ris/Publication%20Files/11-091.pdf) |
| Zeigarnik effect | [Ghibellini & Meier 2025](https://www.nature.com/articles/s41599-025-05000-w) |
| Goal gradient, endowed progress | [Nunes & Drèze 2006](https://www.psicologo-milano.it/wp-content/uploads/2013/08/images_immagini_file_endowedloyalty.pdf) · [Kivetz et al. 2006](https://home.uchicago.edu/ourminsky/Goal-Gradient_Illusionary_Goal_Progress.pdf) |
| Choice overload | [Iyengar & Lepper 2000](https://doi.org/10.1037/0022-3514.79.6.995) · [Scheibehenne et al. 2010](https://doi.org/10.1086/651235) · [Chernev et al. 2015](https://doi.org/10.1016/j.jcps.2014.08.002) |
| Anchoring | [Li et al. 2021](https://eprints.soton.ac.uk/444828) · [Maniadis et al. 2014](https://voices.uchicago.edu/jlist/files/2018/09/11-anchoringeffects-13ihkwj.pdf) |
| Decoy effect | [Frederick et al. 2014](https://marketing.wharton.upenn.edu/wp-content/uploads/2016/10/The-Limits-of-Attraction-1.pdf) · [Yang & Lynn 2014](https://ecommons.cornell.edu/entities/publication/0c5b506a-f8d3-4a4c-8825-b2c715e9f956) · [Wu & Cosguner 2020](https://doi.org/10.1287/mksc.2020.1231) |
| Framing | [Klein et al. 2014](https://stanford.edu/~knutson/jdm/klein14.pdf) |
| Scarcity and urgency | [Barton et al. 2022](https://pure.bond.edu.au/ws/files/182976505/Scarcity_tactics_in_marketing.pdf) · [GVH 2020](https://gvh.hu/en/press_room/press_releases/press-releases-2020/gigantic-fine-imposed-on-booking.com-by-the-gvh) · [GVH 2024](https://gvh.hu/en/press_room/press_releases/press-releases-2024/record-fine-the-gvh-fined-booking-almost-huf-400-million) |
| Labor illusion | [Buell & Norton 2011](https://www.hbs.edu/ris/Publication%20Files/Norton_Michael_The%20labor%20illusion%20How%20operational_f4269b70-3732-4fc4-8113-72d0c47533e0.pdf) · [NN/g response times](https://www.nngroup.com/articles/response-times-3-important-limits/) |
| Peak-end rule | [Alaybek et al. 2022](https://ideas.repec.org/a/eee/jobhdp/v170y2022ics0749597822000334.html) · [Miron-Shatz 2009](https://pubmed.ncbi.nlm.nih.gov/19348533) |
| Loss aversion, streaks | [Brown et al. 2024](https://www.aeaweb.org/doi/10.1257/jel.20221698) · [Walasek et al. 2024](https://ideas.repec.org/a/eee/joepsy/v103y2024ics0167487024000485.html) · [Yechiam & Zeif 2025](https://ideas.repec.org/a/eee/joepsy/v107y2025ics0167487025000133.html) · [Silverman & Barasch 2023](https://udspace.udel.edu/items/42ce576b-8e1f-429a-8541-e29e48dbcfbb) · [Duolingo](https://blog.duolingo.com/how-duolingo-streak-builds-habit) |
| Legal rules | See [rules.md](skills/suasio/references/rules.md) |

The skill follows the open [Agent Skills](https://agentskills.io) format. The idea came from [a post by Abdrazak](https://x.com/Abdraza33602160/status/2138402020180582413) on X. The text here is our own, written from the sources above.
