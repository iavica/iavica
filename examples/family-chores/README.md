# Family Chores

A colorful weekly chore chart for the whole family. Give everyone a name, color and emoji, set chores for every day or certain days with points, and tick them off as they get done. Points add up into a friendly leaderboard that makes helping out a game.

**Live demo: [family-chores.iavica.app](https://family-chores.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/family-chores](https://iavica.com/apps/family-chores/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Family Chores on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Family Chores on a phone" width="200"> |

## The prompt

```text
I want a fun chore chart for our family that the kids will actually enjoy using. Each family member
should have a name, a color and an emoji, and each chore has points and happens every day or on certain
days of the week. I'd like a weekly chart where we tick off what's done, plus points for each person
this week and a friendly leaderboard. It should be colorful and kid-friendly but still clean, and easy
to tap on a phone. I want to invite the rest of the family so everyone can tick their own chores. Build
my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online. When
it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Weekly chore chart with one tap to tick a chore
- Family members with their own color and emoji
- Chores every day or on chosen days, with points
- Points per person this week and a friendly leaderboard
- Team progress ring for the whole family
- Big, kid-friendly buttons on phones
- Invite the family so everyone ticks their own chores

## What to try

- Tick one of today's chores and watch the leaderboard move
- Tick "Feed Biscuit" and pick who did it
- Add yourself as a family member with your own emoji
- Create a chore for Saturdays worth 5 stars
- Go back a week to see last week's winner

**Share it:** Invite your partner and older kids so everyone can tick their own chores from their phone and watch the points add up.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `members`, `chores`, `completions`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
