# My Plants

A friendly plant-care app: add your plants with a cute illustration, how often they need water and fertilizer, and the light they like. Every day it shows what's due or overdue, you tick it with one tap, and each plant keeps its own care history. Made for plant lovers who share a home and the watering.

**Live demo: [my-plants.iavica.app](https://my-plants.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-plants](https://iavica.com/apps/my-plants/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="My Plants on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="My Plants on a phone" width="200"> |

## The prompt

```text
I have a lot of houseplants and I keep forgetting which ones need water. I'd like a simple app where I
add each plant with its name, type, the room it's in and a cute picture, plus how often it needs water
and fertilizer and how much light it likes. Every day it should show me what's due or overdue, and let
me mark a plant as watered with one tap. I also want to see the care history of each plant and add notes
like "repotted" or "new leaf". My housemate waters them too, so I want to invite them and whoever waters
ticks it off for both of us.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Today view: overdue, due today and coming up this week
- One-tap “Watered” and “Fertilized”, with undo
- Watering every N days and fertilizing every N weeks per plant
- Hand-drawn plant illustrations or emoji, with pot colors
- Rooms, light needs and notes for every plant
- Care history per plant: water, fertilizer, misting, repotting, notes
- Invite your housemate: whoever waters ticks it for both

## What to try

- Tap “Watered” on Fernando and watch him move to Done today
- Filter the Plants view by Kitchen
- Add your own plant and pick an illustration and pot color
- Open Monty to see his care history and log a new leaf

**Share it:** Invite your housemate or partner so whoever waters a plant ticks it, and nobody drowns the fern twice.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `plants`, `care`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
