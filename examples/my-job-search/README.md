# My Job Search

A job application tracker with a pipeline board from Saved to Offer, next steps with dates, contacts and notes for every application. A weekly follow-up list and simple stats show what is working. For anyone looking for a job who is tired of messy spreadsheets.

**Live demo: [my-job-search.iavica.app](https://my-job-search.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-job-search](https://iavica.com/apps/my-job-search/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="My Job Search on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="My Job Search on a phone" width="200"> |

## The prompt

```text
I'm looking for a new job and I need an app to keep my applications organized. For each one I want to
save the company, the role, the link to the posting, the salary range, the location and whether it's
remote, where I found it and the date I applied. Show them on a board with columns for Saved, Applied,
Interview, Offer and Rejected, with buttons to move them along that also work on my phone. Each
application should have a next step with a date, the people I talked to and my notes, plus a "this week"
list of follow-ups so I don't forget anyone, and simple stats like my response rate. I'd like to invite
my career coach so she can follow along and add notes.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Pipeline board: Saved, Applied, Interview, Offer, Rejected
- Move buttons that work on phones, drag and drop on desktop
- Salary range, location, remote/hybrid and source for each job
- Next step with a date, contacts and dated notes
- This week: overdue, today and upcoming follow-ups
- Response rate, stage breakdown, weekly goal and best sources
- Invite a mentor or career coach to follow along

## What to try

- Move “Product Designer II” from Interview to Offer
- Open This week and mark a follow-up as done
- Add an application with a salary range and a next step
- Open an application and add a recruiter as a contact
- Check Stats to see which job sources get you interviews

**Share it:** Invite your mentor or career coach so they can see your pipeline, add notes and keep you accountable.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `applications`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
