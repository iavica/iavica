# My Clients

Keep every client, deal and conversation in one place. Move deals through your pipeline, log calls and meetings, and never miss a follow-up with a Today screen that shows what is due. Built for freelancers, consultants and small studios who find big CRMs overkill.

**Live demo: [my-clients.iavica.app](https://my-clients.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-clients](https://iavica.com/apps/my-clients/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="My Clients on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="My Clients on a phone" width="200"> |

## The prompt

```text
I'm a freelancer and I need a simple way to keep track of my clients and the work I'm trying to win. I
want a list of clients with the company, the contact person, their email and phone, and tags like
"retainer" or "referral". Each client can have deals with a dollar value that move through stages (Lead,
Proposal, Negotiation, Won, Lost) on a pipeline, and I want to write dated notes about calls, emails and
meetings. I also need follow-up reminders, with a Today screen that shows what's due or overdue, plus
totals like my open pipeline and how much I've won this month. I'd like to invite my business partner so
we can both keep it up to date.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Clients with contact details, tags and notes
- Deal pipeline: Lead, Proposal, Negotiation, Won, Lost
- Move buttons on every deal card, made for phones
- Dated activity log of calls, emails, meetings and notes
- Follow-up reminders with overdue, today and this week
- Totals: open pipeline, won this month and a monthly goal
- Invite a business partner or assistant

## What to try

- Mark an overdue follow-up as done on the Today screen
- Move “Agent landing pages” to Won and watch this month's total grow
- Open Acme Robotics and log a call
- Filter clients by the “Referral” tag
- Add a reminder to follow up with a client next week

**Share it:** Invite your business partner or assistant so you both see the same clients, deals and follow-ups.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `clients`, `deals`, `activities`, `reminders`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
