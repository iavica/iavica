# Time Tracker

A time tracker for freelancers and small teams: start a timer with one tap (it keeps running on your other devices), or add hours by hand. See today, this week and a weekly timesheet, with hourly rates per client or project, billable and non-billable time, and how much is ready to invoice for each client.

**Live demo: [my-time-tracker.iavica.app](https://my-time-tracker.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-time-tracker](https://iavica.com/apps/my-time-tracker/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Time Tracker on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Time Tracker on a phone" width="200"> |

## The prompt

```text
I'm a freelancer and I need a simple app to track my hours for each client and project. I want a big
start/stop timer that keeps running even if I close the page or switch to my phone, plus a way to add
time by hand when I forget. Each client and project should have its own hourly rate and color, and I
need to mark time as billable or not. Please show what I worked today and this week, a weekly timesheet
with days and projects, how much I earned, and for each client how much is ready to invoice, with a
button to mark it as invoiced. I'd also like simple reports with charts of hours per day and per
project, filtered by dates and client, and I want to invite my assistant to log time on the same
projects. Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish
it online. When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Big start/stop timer that survives reloads and shows on your other devices
- Add or edit time by hand with start, end or just the duration
- Hourly rate per client, with an optional rate per project
- Weekly timesheet grid of days and projects, with week navigation
- Billable vs non-billable time and what you earned this week
- Ready to invoice per client, with a Mark as invoiced button
- Reports with hours per day and per project, filtered by dates, client and person

## What to try

- Press Stop on the running timer and see the entry appear under Today
- Pick a project, type what you're doing and press Start
- Open Timesheet, go back a week and tap a cell to see its entries
- In Reports, choose Last week and filter by Northwind Coffee Co.
- In Clients, press Mark as invoiced for Harbor & Pine Architects

**Share it:** Invite a partner or assistant so they log their own time on the same clients and projects, and you see every hour in one timesheet.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `clients`, `projects`, `entries`, `timers`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
