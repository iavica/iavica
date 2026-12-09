# Gift Planner

A Christmas and birthday gift planner: keep gift ideas for everyone on your list, set a budget per person and per occasion, and move each gift from idea to bought, wrapped and given. A countdown, spent-vs-budget bars and “still need a gift for 3 people” keep you on track, and a gift history means you never give the same thing twice. For families, couples and anyone who plans presents all year.

**Live demo: [gift-planner.iavica.app](https://gift-planner.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/gift-planner](https://iavica.com/apps/gift-planner/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Gift Planner on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Gift Planner on a phone" width="200"> |

## The prompt

```text
I want an app to plan Christmas presents and birthday gifts for my family and friends. I'd like a list
of people with their birthday, what they like and their sizes, and for each occasion (Christmas,
birthdays, anniversaries) the gifts I'm planning for each person, with the price, the store, who in our
house is buying it, and whether it's just an idea, bought, wrapped or given. Please show a countdown to
the next occasion, a budget for each person and for the whole occasion with how much I've spent, and a
reminder like "still need a gift for 3 people". It would be great to see what I gave each person before,
so I never give the same thing twice, and to see upcoming birthdays. I want to invite my partner so we
plan the gifts together.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Occasions with a countdown: the next Christmas, birthdays, anniversaries
- Gift ideas per person, with price, store, notes and who is buying
- Idea → Bought → Wrapped → Given in one tap
- Budget per person and per occasion, with spent vs budget bars
- “Still need a gift for 3 people” so nobody is forgotten
- People with likes, sizes, birthdays and a gift history
- Invite your partner to plan together and never buy the same thing twice

## What to try

- Tap a gift's status to move it from Idea to Bought, then Wrapped
- Add a gift for Sam and watch “still need a gift” drop to 2 people
- Open Gifts and filter by “To buy” and by who is buying
- Plan Sam's birthday from “Coming up”
- Open last year's Christmas to see what everyone got

**Share it:** Invite your partner so you plan gifts together, see who is buying what, and never buy the same thing twice.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `occasions`, `people`, `gifts`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
