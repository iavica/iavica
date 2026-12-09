# My Subscriptions

A subscription tracker for households: add Netflix, Spotify, the gym or any app you pay for, and see your real total per month and per year. It shows what renews in the next 30 days, which free trials are about to end and which subscriptions you barely use, so you know exactly what to cancel. Share it with your partner and keep all the household's subscriptions in one list.

**Live demo: [my-subscriptions.iavica.app](https://my-subscriptions.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-subscriptions](https://iavica.com/apps/my-subscriptions/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="My Subscriptions on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="My Subscriptions on a phone" width="200"> |

## The prompt

```text
I want an app to keep track of all our subscriptions, like Netflix, Spotify, the gym, iCloud and Amazon
Prime, so I can finally see how much we pay for them. For each one I'd enter the price, whether it bills
weekly, monthly, every 3 months or yearly, the first billing date, a category, which card pays it, who
in the family uses it, and a 1 to 5 "worth it?" score with a short note about when we last used it. The
main screen should show the total per month and per year, what renews in the next 30 days, free trials
that are about to end, a "consider cancelling" list with the ones we barely use, and a chart of spending
by category. The next renewal date should move forward by itself, and when I mark one as cancelled I
want to see how much money that saves per year. I'd like to share it with my partner so we both see all
the household subscriptions. Build my app using iavica. Follow https://iavica.com/ai to connect secure
storage and publish it online. When it's ready, explain the next steps to me with the messages from that
page.
```

## What it does

- Total per month and per year, with weekly, quarterly and yearly plans converted
- Next renewal worked out automatically and the next 30 days at a glance
- Free trials with their end date and Keep it / Cancel buttons
- “Consider cancelling” list from your worth-it score and how often you use it
- Spending by category chart and a 12-month forecast
- Cancelled subscriptions show the money saved per year
- Share with your partner to see all household subscriptions

## What to try

- Press Cancel next to Peloton App and watch the yearly savings grow
- Decide on the YouTube Premium free trial with Keep it or Cancel
- Add your own subscription and see the monthly and yearly cost before saving
- Open Subscriptions and filter by Cancelled or by the Streaming category
- Hover the 12-month chart to see which months have yearly renewals

**Share it:** Invite your partner so you both see every household subscription, who uses it and what renews next.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `subscriptions`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
