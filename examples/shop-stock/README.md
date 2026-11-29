# Shop Stock

A simple inventory app for small shops: products with cost, price and stock, one-tap sell and receive buttons, and a full history of every movement. Low-stock alerts and a reorder list grouped by supplier tell you what to buy, and your stock value and margins are always up to date.

**Live demo: [shop-stock.iavica.app](https://shop-stock.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/shop-stock](https://iavica.com/apps/shop-stock/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Shop Stock on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Shop Stock on a phone" width="200"> |

## The prompt

```text
I run a small shop and I want a simple app to keep track of my stock. For each product I need the name,
a code (SKU), category, supplier, what I pay for it, what I sell it for, how many I have and the minimum
I want to keep. I want big buttons on my phone to sell one or receive a delivery, and every in and out
saved with the reason and date so I can see the history. Please warn me when something is running low,
give me a reorder list grouped by supplier, and show me what my stock is worth and my margins. I also
want to search, filter by category, and invite my staff so they can use it too.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Products with SKU, category, supplier, cost, price and minimum stock
- One-tap "−1 Sell" and "Receive" buttons made for a phone
- Every movement saved with reason, date and stock after
- Low-stock alerts and a reorder list grouped by supplier
- Stock value, retail value and margin totals
- Sales chart for the last 14 days
- Invite your staff to share the same stock

## What to try

- Tap "−1 Sell" on a product and watch the stock and totals update
- Open the Reorder tab and mark a supplier's item as received
- Filter by "Low stock" or search for "tea"
- Undo a movement from the Activity tab
- Add your own product with ＋ Product

**Share it:** Invite your staff so everyone sells and receives on the same stock from their own phone.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `products`, `movements`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
