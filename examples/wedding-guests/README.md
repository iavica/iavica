# Wedding Guests

An elegant wedding planner for your guest list: households, sides, RSVPs, meal choices, dietary notes and plus-ones, with live counts of who is coming. Plan the seating on a visual tables view and share the list with your partner or wedding planner.

**Live demo: [wedding-guests.iavica.app](https://wedding-guests.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/wedding-guests](https://iavica.com/apps/wedding-guests/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Wedding Guests on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Wedding Guests on a phone" width="200"> |

## The prompt

```text
We're getting married and I want a beautiful app to manage our guest list and RSVPs. I'd like to add
guests by household, mark whose side they're on, and track if they're invited, attending, declined or
haven't replied, with their meal choice, any dietary notes and plus-ones. I also need to plan the
seating: create tables with how many seats each has and assign guests to them. Please show live counts
of who's coming, who we're still waiting on and how many of each meal we need. I want to invite my
partner and our wedding planner so we all work on the same list.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Guests grouped by household, with bride/groom or partner A/B side
- RSVP status in one tap: invited, attending, declined, no reply
- Meal choice, dietary notes, children and plus-ones
- Visual seating plan with seats per table
- Live counts of attending, awaiting and meals for the caterer
- Dietary notes list ready to send to the caterer
- Invite your partner or wedding planner to edit together

## What to try

- Tap an RSVP badge and mark a guest as attending
- Open Tables and seat the Rivera family at Table 6
- Check the meal totals in Summary
- Filter by "Awaiting reply" to see who to chase
- Put your own names and date in Settings

**Share it:** Invite your partner and your wedding planner so all three of you update RSVPs and seating on the same list.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `parties`, `tables`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
