# Baby Tracker

A calm newborn log for tired parents: one tap for a diaper, a feed timer for the left or right side, bottles in ounces, naps, pumping, medicine and notes. It shows how long ago the last feed was and which side is next, today's timeline and totals, and a 7-day sleep and feeding chart. Both parents, grandparents or the nanny log from their own phones and see the same timers running.

**Live demo: [my-baby-tracker.iavica.app](https://my-baby-tracker.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-baby-tracker](https://iavica.com/apps/my-baby-tracker/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Baby Tracker on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Baby Tracker on a phone" width="200"> |

## The prompt

```text
We just had a baby and my partner and I want to keep track of feeds, sleep and diapers from our own
phones. I'd like big one-tap buttons for breastfeeding (left or right side, with a timer), bottles in
ounces, solids, sleep with a start/stop timer, and wet or dirty diapers, plus pumping, medicine,
temperature and notes. If one of us starts a timer, the other should see it running on their phone. The
main screen should show how long ago the last feed was and which side, today's timeline and totals, and
a chart of the last 7 days, and I need to be able to fix or delete entries. It has to be easy to use
with one hand at 3 a.m., with a dim night mode, and I want to invite my partner and the grandparents.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Breastfeeding timer for left and right, with “next side” hint
- One-tap wet, dirty or both diapers, with undo
- Sleep timer that keeps running across reloads and phones
- Bottles in oz, solids, pumping, medicine, temperature and notes
- Today's timeline and totals, plus earlier days
- 7-day charts of sleep, feeds, bottle oz and diapers, and a daily rhythm view
- Dim night mode for 3 a.m. feeds

## What to try

- Tap “Woke up” to end Mia's nap and see the sleep added to today
- Start a feed on the right side, switch to left, then stop it
- Tap “Wet” and then “Undo” in the message
- Open Trends and switch the chart to Diapers
- Turn on night mode with the moon button

**Share it:** Invite your partner, the grandparents or the nanny so whoever does the 3 a.m. feed logs it, and everyone knows when the baby last ate.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `babies`, `entries`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
