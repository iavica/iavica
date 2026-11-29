# My Workouts

A fast gym log built for your phone: start a routine in one tap, log weight and reps with big buttons, and rest with a built-in timer. See your history, personal records and a strength chart for every exercise. For anyone who lifts and wants to see real progress.

**Live demo: [my-workouts.iavica.app](https://my-workouts.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-workouts](https://iavica.com/apps/my-workouts/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="My Workouts on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="My Workouts on a phone" width="200"> |

## The prompt

```text
I want a simple gym log on my phone to track my workouts between sets. I'd like to save routines like
Push, Pull and Legs so I can start a workout with one tap, then log each set's weight in pounds and reps
with big plus and minus buttons and a check mark, with a rest timer after each set. It should remind me
what I lifted last time for each exercise. I also want a history of all my workouts, my personal
records, and a chart for each exercise showing my estimated one-rep max going up over time. I'd like to
invite my training partner or coach so they can see and log the same workouts.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Routines to start a workout in one tap
- Big +/− steppers for weight (lb) and reps, check off each set
- Rest timer that starts when you finish a set
- "Last time" hint for every exercise
- History with duration, volume and PR badges
- Progress chart of estimated 1-rep max and heaviest set
- Invite a training partner or coach to the same log

## What to try

- Tap Start on the "Up next" routine and check off a few sets
- Bump the weight with + and watch the rest timer start
- Open Progress and switch between Bench Press and Back Squat
- Filter History by Legs and open a workout to edit it
- Create your own routine in More

**Share it:** Invite your training partner or coach so they can log sets with you and follow your progress.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `workouts`, `routines`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
