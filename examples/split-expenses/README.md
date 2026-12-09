# Split Expenses

A free Splitwise-style app for trips, flatmates and couples. Add who paid for what, split it equally, by exact amounts or by shares, and see at a glance who owes whom. Settle up computes the fewest payments to get everyone even, and the cents always add up.

**Live demo: [split-expenses.iavica.app](https://split-expenses.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/split-expenses](https://iavica.com/apps/split-expenses/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Split Expenses on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Split Expenses on a phone" width="200"> |

## The prompt

```text
I need a simple app to split costs with friends on a trip and with my flatmates, like Splitwise. I want
separate groups (for example "Lake Tahoe trip" and "Apartment 4B"), each with the names of the people in
it. For every expense I'd enter what it was for, the amount in dollars, who paid, the date and a
category, and split it equally between the people I pick, by exact amounts, or by shares (like 2 shares
for the bigger room). Please show how much each person is owed or owes, and a "Settle up" screen with
the fewest payments to even everything out, where I can record a payment when someone pays someone back.
I'd also like totals by category and by person, and the cents must always add up exactly. I want to
invite my travel buddies so they can add expenses from their own phones.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Groups for each trip, flat or couple, with the people's names
- Split equally, by exact amounts or by shares
- Balances per person: who gets money back and who owes
- Settle up with the fewest payments, and record them in one tap
- Totals by category, paid vs. share per person, spending by day
- Money kept in exact cents, so every split adds up
- Invite your travel buddies or flatmates to add expenses too

## What to try

- Add an expense like “Sushi dinner $100” and leave one person out
- Open the kayak rental and switch the split to exact amounts
- Open Settle up and record Priya's payment to Alex
- Switch to “Apartment 4B” to see rent split by room size
- Filter the trip by Transport or by one person

**Share it:** Invite your travel buddies or flatmates so everyone adds what they paid from their own phone and sees the same balances.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `groups`, `expenses`, `payments`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
