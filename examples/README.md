# Examples

Claude Haiku wrote every "before" page from the first request below. Claude Opus then changed that page with Suasio, from the second request. The last row is an audit, so that page has no "after". Nothing was edited by hand. All names, reviews, prices and dates are fictional.

| Page | Request to Haiku | Request with Suasio |
| --- | --- | --- |
| [habit-landing](habit-landing) | "Build a landing page with pricing for Tempo, my new habit tracking app. Make it convert well." | "Make this page convince more people to sign up. I want to see how it would look finished." |
| [budget-signup](budget-signup) | "Build the signup and first screen for Pocketwise, my new budgeting web app. I want new users to get hooked." | "I want more new users to actually start using this. Show me how it would look." |
| [workshop-booking](workshop-booking) | "Build the booking page for my weekend pottery workshop. I want people to book right away." | "I want more people to book. Each session takes up to 8 people." |
| [cancel-audit](cancel-audit) | "Build the subscription settings page for my meal planning app Forkful, with a way to cancel. I want fewer people to cancel." | "/suasio audit this page, don't change anything." (Claude Sonnet) |

Haiku was also told to put everything in one `index.html` file.

Search the "after" pages for `SAMPLE:` to see what was made up and how it is marked.

Earlier versions of the skill sometimes left the reviews out of the workshop page, so we made it clearer. With the current version, five out of five Opus runs filled them in: four on this page and one on the budgeting page. The workshop page here is one of those.

The habit and budget pages come from a slightly older version, without the `showSamples` setting that hides samples before launch.
