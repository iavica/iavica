# Pet Care

A friendly health record for your dogs, cats, rabbits and other pets: vaccines with next due dates, vet visits and costs, medications and flea or worm treatments with a one-tap “Give dose”, and a weight chart. It opens on what's overdue or coming up for every pet, and keeps food and care notes ready for the pet sitter. Made for families who share the care.

**Live demo: [my-pets.iavica.app](https://my-pets.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-pets](https://iavica.com/apps/my-pets/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Pet Care on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Pet Care on a phone" width="200"> |

## The prompt

```text
I have a dog, a cat and a rabbit, and I can never remember when their vaccines are due or when I last
gave the flea pill. I'd like an app where each pet has a profile with a cute picture, breed, birthday,
microchip number and our vet's phone. For each pet I want to log vaccines with the next due date, vet
visits with what they cost, medications and flea or worm treatments with a "give dose" button, and their
weight with a chart. When I open it, it should show me what's overdue or coming up for all my pets, plus
how much I've spent on each one this year. I also want a page with food and care notes for the pet
sitter, and I'd like to share everything with my family and our sitter.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- “What's due” home: overdue and upcoming vaccines, doses and vet appointments for all pets
- One-tap “Give dose” that never logs the same dose twice, even from two phones
- Vaccines with next due dates and a full shot history
- Vet visits, grooming and boarding with costs, per pet and per month
- Weight log with a chart
- Food, routine and vet contact for the pet sitter
- Drawn avatars for dogs, cats, rabbits, birds, fish, hamsters and more

## What to try

- Tap “Give dose” on Biscuit's overdue Heartgard Plus
- Mark Biscuit's Bordetella vaccine as given and see next year's date filled in
- Open Luna and check her weight chart
- Look at Costs to see what each pet cost this year
- Add your own pet and pick a species and color

**Share it:** Share with your family or pet sitter so whoever gives the pill taps “Give dose”, and everyone has the vet's number and the feeding notes.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `pets`, `vaccines`, `visits`, `meds`, `doses`, `weights`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
