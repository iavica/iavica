# Shared Grocery List

A shared shopping list for families, couples and roommates. Everyone adds items from their own phone, the list sorts itself by store aisle, and you tick things off as you shop. Separate lists for Groceries, Costco or the hardware store, and your usual items come back with one tap.

**Live demo: [shared-grocery-list.iavica.app](https://shared-grocery-list.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/shared-grocery-list](https://iavica.com/apps/shared-grocery-list/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Shared Grocery List on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Shared Grocery List on a phone" width="200"> |

## The prompt

```text
I want one shared grocery list for my household that we can all fill in from our phones. I'd like a few
separate lists, like Groceries, Costco and the hardware store, where each item can have a quantity, a
unit like "2 lb" or "1 dozen" and a short note. Please group the items by store aisle (produce, dairy,
meat, pantry, frozen and so on) and guess the aisle automatically when I type something like "milk" or
"chicken thighs". Adding should be super fast: type and press Enter, even with one hand in the store.
When I tap an item it should move to an "In the cart" section, and a "Clear checked" button should save
the trip so I can re-add my usual items with one tap next time. I want to invite my partner so we both
see and edit the same lists.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Fast add: type “2 lb chicken thighs” and press Enter
- Items sorted by store aisle automatically, with an emoji for each
- Tap to check off; checked items move to “In the cart”
- Several lists: Groceries, Costco, hardware store, party…
- “Buy again” chips bring back your usual items in one tap
- Past trips saved every time you clear the cart
- Share with your household so everyone adds to the same list

## What to try

- Type “3 avocados” or “milk x2” and press Enter
- Tap a few items to put them in the cart, then “Clear checked”
- Tap a “Buy again” chip to re-add a usual item
- Open an item's “⋯” to add a note or move it to the Costco list
- Create a new list for a party or a camping trip

**Share it:** Invite your partner, roommates or teens so whoever is at the store sees everything the household added, in aisle order.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `lists`, `items`, `trips`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
