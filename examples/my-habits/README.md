# My Habits

A colorful habit tracker you use with one tap a day: daily or weekly goals, a week grid, streaks and a monthly calendar for every habit. Made for anyone building better routines, alone or with an accountability partner who sees the same progress.

**Live demo: [my-habits.iavica.app](https://my-habits.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-habits](https://iavica.com/apps/my-habits/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="My Habits on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="My Habits on a phone" width="200"> |

## The prompt

```text
I want a simple habit tracker for my phone. I'd like to add habits like "drink water" or "go for a run",
each with its own emoji and color, and say whether it's every day or a few times a week. Every day I
want to open it and tap big buttons to tick off what I did, and see a week view and my streaks so I stay
motivated. A monthly calendar for each habit, colored on the days I did it, would be great. I'd also
like to invite a friend as my accountability partner so they can see how I'm doing.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Big tap-to-check cards for today
- Daily habits or N times per week
- Week grid to fill in past days
- Current and best streaks per habit
- Monthly calendar heatmap for every habit
- Your own emoji and color for each habit
- Invite an accountability partner to share the same habits

## What to try

- Tap “Read 20 pages” to tick it and watch the ring fill up
- Open Week and fill in a day you forgot
- Check Progress to see each habit's streaks and monthly calendar
- Create a habit you do 3 times a week with your own emoji and color

**Share it:** Invite a friend or partner as your accountability buddy so they can see your streaks and tick habits with you.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `habits`, `checkins`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
