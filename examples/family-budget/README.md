# Family Budget

A shared household budget for couples and families. Log expenses in seconds, set a monthly budget per category and watch colored progress bars, charts and a 6-month trend tell you how you're doing. Rent and paychecks repeat by themselves, and your partner can join the same budget.

**Live demo: [family-budget.iavica.app](https://family-budget.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/family-budget](https://iavica.com/apps/family-budget/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Family Budget on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Family Budget on a phone" width="200"> |

## The prompt

```text
I want a simple family budget app that my partner and I can both use from our phones. Each month I'd
like to see our income, what we spent by category, and how much is left, with a monthly budget per
category and colored bars that turn amber and red when we get close or go over. Adding an expense should
be really quick: amount, category, who paid, date and a short note. Please include a chart of spending
by category, a 6-month trend, a way to switch months, and bills like rent or paychecks that repeat every
month automatically. I want to invite my partner so we share the same budget. Build my app using iavica.
Follow https://iavica.com/ai to connect secure storage and publish it online. When it's ready, explain
the next steps to me with the messages from that page.
```

## What it does

- Quick add expense or income on your phone
- Monthly budget per category with green, amber and red bars
- Spending-by-category chart and 6-month income vs. spending trend
- See who paid: each partner or shared
- Recurring bills and paychecks added automatically each month
- Month switcher, filters and search
- Invite your partner to share the same budget

## What to try

- Tap + Add expense and log a coffee in two taps
- Open Budgets and change the Dining out budget to see the bar turn green
- Go back a month with the arrow and compare the trend chart
- Filter Activity by Income or by who paid
- In Settings, pause the car payment or add a new recurring bill

**Share it:** Invite your partner so you both log expenses from your own phones and see the same budget in real time.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `categories`, `transactions`, `recurring`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
