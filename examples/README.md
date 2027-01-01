# Examples

Claude Haiku wrote every "before" page. Claude Opus then changed it with Suasio, from one request. Nothing was edited by hand. All names, reviews, prices and dates are fictional.

| Page | Request to Haiku | Companies named in the request with Suasio |
| --- | --- | --- |
| [invoice-landing](invoice-landing) | "Build the landing page for Ledgerly, my invoicing app for freelancers. I want people to sign up." | Google, Airbnb and HubSpot |
| [budget-signup](budget-signup) | "Build the signup and first screen for Pocketwise, my new budgeting web app. I want new users to get hooked." | ChatGPT, Stripe and Calendly |
| [shop-setup](shop-setup) | "Build the home screen people see right after signing up for Shopfront, my website builder for small shops." | Notion, Figma and LinkedIn |
| [notes-pricing](notes-pricing) | "Build the pricing page for Clipnote, my app that writes meeting notes. Make up three plans." | Apple, Dropbox and The Economist |
| [surf-booking](surf-booking) | "Build the page where people pick a date and pay for a surf lesson at my surf school. Make up the dates and the price." | Booking.com, Linear and Apple Pay |
| [guitar-practice](guitar-practice) | "Build the daily home screen for Fretwise, my guitar practice app. This person has practised 14 days in a row, missed yesterday, and has 48 lessons to choose from." | Duolingo, Starbucks and Spotify |

The request with Suasio was the same each time, with the companies filled in:

```text
/suasio Use the ideas from Google, Airbnb and HubSpot on this page. Keep the design. I want to see them on the first phone screen.
```

Haiku was also told to put everything in one `index.html` file and, for every page except the budgeting one, to design it for a phone.

Search the "after" pages for `SAMPLE:` to see what was made up, and set `showSamples` to `false` to hide what can't go live.

We also tried a loading screen, for Kayak and Uber. Haiku's own version already named each step, so there was no clear change to show and we left it out.

## Audit

[cancel-audit](cancel-audit) is one page with no "after". Haiku's request was "Build the subscription settings page for my meal planning app Forkful, with a way to cancel. I want fewer people to cancel." Claude Sonnet then got "/suasio audit this page, don't change anything."
