# Weekly Meals

A family meal planner with your own recipe book. Drop recipes into breakfast, lunch and dinner for each day, and the app builds the week's shopping list grouped by aisle, with quantities added up and check-off at the store. Perfect for busy families who want fewer "what's for dinner?" moments.

**Live demo: [weekly-meals.iavica.app](https://weekly-meals.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/weekly-meals](https://iavica.com/apps/weekly-meals/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Weekly Meals on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Weekly Meals on a phone" width="200"> |

## The prompt

```text
I'd like a weekly meal planner for my family. I want to save our recipes with their ingredients (amount,
unit and which aisle of the store) and the steps. Then I want a week view with breakfast, lunch and
dinner for each day where I can pick a recipe or just write "leftovers". The app should build the
shopping list for the week by itself, grouped by aisle, where I can tick things off at the store and add
extra items like coffee or paper towels. I want to invite my family so we all see the same plan and
list. Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it
online. When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Week grid with breakfast, lunch and dinner for every day
- Recipe book with ingredients (quantity, unit, aisle) and steps
- Automatic shopping list grouped by aisle, with quantities added up
- Tick items off at the store; checks are saved for everyone
- Extra items like coffee or paper towels
- Copy last week's plan in one tap
- Invite your family to plan and shop together

## What to try

- Tap an empty slot and plan a recipe for Friday lunch
- Open the Shopping tab and tick a few items off
- Add an extra item like dish soap to the Household aisle
- Create a recipe with a few ingredients and watch the list update
- Go to next week and copy last week's plan

**Share it:** Invite your partner or teens so whoever goes to the store sees the same list and ticks items off as they shop.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `recipes`, `meals`, `shopping_checks`, `shopping_extras`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
