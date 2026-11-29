# Class Register

A mobile-first register for teachers: pick a class, everyone starts as present, and one tap marks who is late or absent. Each student's attendance rate and history, simple assignments with scores, class averages and a gradebook are always at hand, and you can share it with a co-teacher.

**Live demo: [class-register.iavica.app](https://class-register.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/class-register](https://iavica.com/apps/class-register/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="Class Register on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="Class Register on a phone" width="200"> |

## The prompt

```text
I'm a teacher and I want a simple app for attendance and grades that I can use on my phone while
standing in the classroom. I have several classes, each with its own list of students. Taking today's
attendance should take seconds: everyone starts as present and I just tap who is late or absent. I'd
like to see each student's attendance history and rate, add simple assignments with scores, and see
averages per assignment and per student. I also want to invite my co-teacher or teaching assistant so
they can use it with me.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Several classes, each with its own student list
- Today's attendance in seconds: present, late or absent with one tap
- Saves by itself, one register per class per day
- Attendance history and rate for every student
- Assignments with scores, class averages and a gradebook
- Paste a whole roster at once
- Invite a co-teacher or teaching assistant

## What to try

- Switch to Chemistry and mark two students late or absent
- Go back a day with the arrows to see a past register
- Open Students and tap a name to see their history and grades
- Add an assignment in Grades and type in a few scores
- Create your own class and paste your roster

**Share it:** Invite your co-teacher or teaching assistant so either of you can take the register and enter grades.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `classes`, `attendance`, `assignments`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
