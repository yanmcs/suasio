<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/logo-dark.svg">
    <img src="docs/media/logo.svg" width="300" alt="Suasio">
  </picture>
</h1>

<p align="center"><b>Product psychology for your app, with nothing faked.</b></p>

![A landing page for a new app, before and after Suasio. Before: a box claims 12,000+ people, a 4.8 rating and a quote from Maya R., all invented. After: the box is gone and a line says the app is free for up to 5 habits, needs no card and is new](docs/media/before-after.png)

<sub>A real result. We asked Claude Haiku to add social proof to a page for a new app. It made up the users, the rating and the customer, and said so in its reply, but they were live on the page. Suasio's line repeats the free plan's terms from further down that page. [Files](examples/habit-landing)</sub>

Ask an AI to make your product convert and you can end up with invented reviews, made-up urgency and a signup wall. Suasio is a skill for Claude Code, Codex and Google Antigravity that does it properly. It finds where people get stuck, picks one to three principles that fit, and builds them with your real data. If the data doesn't exist, it says so and leaves the claim out.

It covers 20 well-known principles, from anchoring to streaks. We checked each one against the research, and [many popular claims about them are wrong](#what-you-may-have-heard).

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
```

<details>
<summary>More things to ask</summary>

**Check what is there**

- `Is anything on this page fake or misleading?`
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

## What it fixes

| The mistake | What Suasio does |
| --- | --- |
| Invents reviews, ratings, customers and user counts | Uses real ones with a source, or says something true instead |
| Types "Only 2 left" into the code | Connects it to live data, or states the real limit |
| Makes up a deadline | Uses a real cutoff that ends the offer |
| Asks for an account before showing anything | Lets people try first, and asks when an account is useful to them |
| Shows every option and setting at once | Leads with one, keeps the rest close |
| Labels a plan "Most popular" with no sales data | Says who the plan is for |
| Preselects the option that suits the company | Preselects what the person would choose, and never consent or paid extras |
| Makes "Keep my plan" loud and "Cancel" quiet | Keeps leaving as easy as joining |

It does not write ad campaigns, choose colours or fix spacing. For hierarchy and layout, use its sister skill, [Mensura](https://github.com/yanmcs/mensura).

## More pages an AI made

Each page came from one short request to Claude Haiku. Then Claude Opus got one request with Suasio.

| What the AI made | After Suasio |
| --- | --- |
| ![Signup page asking for a name, email and password](docs/media/budget-before.png) | ![The same page asking only for monthly income](docs/media/budget-after.png) |
| **Budgeting app.** Name, email and password first, for an account that wasn't connected to anything | One field, then the answer the app promises. The sliders are folded away and there is no signup wall. [Files](examples/budget-signup) |
| ![Booking page with 6 spots left, Only 2 left and Sold out labels](docs/media/workshop-before.png) | ![The same dates without invented seat counts](docs/media/workshop-after.png) |
| **Pottery workshop.** "Only 2 left" and "spots go fast" were typed into the code. Nobody had asked for them | The made-up counts are gone and the limit the owner gave us stays: up to 8 people. The date marked sold out stays closed until the owner confirms it. [Files](examples/workshop-booking) |

Not everything Haiku made was bad. Its [cancel page](examples/cancel-audit) already had a clear way out and no guilt trips. Results vary from run to run, and we have not measured conversion on any of these pages.

<details>
<summary>See a real audit</summary>

From a run on that cancel page, shortened. The request was `/suasio audit this page, don't change anything.`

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

## The 20 principles

"Evidence" says how well research supports using the idea on a screen. We rated none of them strong.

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

## How it works

1. **Reads your project**, including which data really exists.
2. **Names the moment and the obstacle.** Without your data, it calls this a guess.
3. **Picks one to three principles** that remove that obstacle, and drops the rest.
4. **Builds with real values** and handles the awkward states: no data, zero left, expired, already paid.
5. **Walks through it as a customer**: traces each claim, reloads to see if a timer restarts, and tries to say no.
6. **Reports** what changed, what it refused to invent, and what to measure.

A separate file maps the [US, UK and EU rules](skills/suasio/references/rules.md) on reviews, urgency, defaults and cancelling, as checked on 1 January 2027. It is not legal advice.

## Limits

- It can't tell whether a number you give it is true. It takes your word for it.
- Some studies were read as abstracts only, and most were not done on software. Each entry says where the evidence stops.
- It is a written guide, so an agent can still miss something. Read the report before you ship.

If a source looks wrong or out of date, please open an issue with a link.

## Licence

[MIT](LICENSE). An independent project, not affiliated with or endorsed by any company named here.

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
