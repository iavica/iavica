# My Watchlist

A movie and TV show tracker with colorful generated posters. Keep a list of what you want to watch, where to watch it and who recommended it, track the episode you're on with one tap, then rate and review what you watched. When you can't decide, “What should we watch tonight?” picks something by mood and time. For couples, families and friends who share recommendations.

**Live demo: [my-watchlist.iavica.app](https://my-watchlist.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-watchlist](https://iavica.com/apps/my-watchlist/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="My Watchlist on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="My Watchlist on a phone" width="200"> |

## The prompt

```text
I'd like an app to keep track of the movies and TV shows I want to watch. For each one I want to save
the title, year, genres, how long it is, where I can watch it (like Netflix or the cinema), who
recommended it, and whether I want to watch it, I'm watching it or I've watched it. For shows I'm
watching, I want to see the season and episode I'm on and add one more episode with a single tap, and
when I finish something I want to give it stars and write a short review. Please show everything as
colorful posters made from the title and genre, with search and filters, plus a "What should we watch
tonight?" button that picks something from my list by mood and how much time we have. I'd also like
simple stats like how many I watched each month, total hours and my favorite genres, and I want to share
the list with my partner.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Posters generated from title, year and genre
- Want to watch, watching and watched, for movies and TV shows
- Current season and episode with a one-tap “+1 episode”
- Where to watch, who recommended it, star rating and a short review
- “What should we watch tonight?” random picker by mood, time and type
- Search plus filters by status, type and genre
- Stats: watched per month, hours, top genres, services and best recommenders

## What to try

- Tap “+1 ep” on Severance in Continue watching
- Open Tonight, choose “Light & funny” and “Under 2 hours”, then pick
- Add a movie a friend recommended, with where to watch it
- Mark something as watched and give it stars and a review
- Open Stats to see your top genres and who recommends the best stuff

**Share it:** Share the list with your partner or friends so everyone adds recommendations and you always know what to watch together next.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `titles`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
