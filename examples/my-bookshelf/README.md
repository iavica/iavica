# My Bookshelf

A beautiful reading tracker with a bookshelf of colorful generated covers. Log what you want to read, what you're reading and what you finished, with ratings, notes and favorite quotes, and watch your yearly goal and monthly stats grow. For book lovers, book clubs and anyone who wants to read more.

**Live demo: [my-bookshelf.iavica.app](https://my-bookshelf.iavica.app/)**. It is a public app: every visitor confirms
their email and gets their own space with sample data. Nobody sees anyone else's data.
Gallery page: [iavica.com/apps/my-bookshelf](https://iavica.com/apps/my-bookshelf/).

| Desktop | Phone |
|---|---|
| <img src="screenshot-desktop.webp" alt="My Bookshelf on a desktop" width="520"> | <img src="screenshot-mobile.webp" alt="My Bookshelf on a phone" width="200"> |

## The prompt

```text
I'd love a simple app to keep track of my reading. I want to add books with the title, author, number of
pages, genre and whether I want to read it, I'm reading it or I've finished it, plus a star rating, the
dates I started and finished, my notes and my favorite quotes. Show my books as a pretty bookshelf with
colorful covers made from the title and author, and let me search and filter by status or genre. I also
want a yearly reading goal with a progress ring, and simple charts of how many books and pages I read
each month. I'd like to invite a friend from my book club so we can share the shelf.
Build my app using iavica. Follow https://iavica.com/ai to connect secure storage and publish it online.
When it's ready, explain the next steps to me with the messages from that page.
```

## What it does

- Bookshelf with colorful covers generated from title and author
- Want to read, reading and read, with page progress
- Star ratings, notes and favorite quotes for every book
- Search plus filters by status and genre
- Yearly reading goal with a progress ring and schedule check
- Books and pages per month, top genres and top-rated books
- Invite a friend or your book club to share the shelf

## What to try

- Open “The Body Keeps the Score” and update the current page
- Add a book you love with a favorite quote
- Mark a book as read and give it stars, then watch the goal ring move
- Filter by “Classics” or search for an author
- Open Stats to see your books and pages per month

**Share it:** Invite a friend or your book club so you can keep one shared shelf of what everyone is reading and recommending.

## How it uses iavica

- Loads `https://iavica.com/sdk/v1/iavica.js` and connects with a fixed `appId`.
- Collections: `books`, `settings`. Each record is a plain JSON object.
- Sample data is created with `idempotencyKey`s, so two devices opening the app at once never duplicate it.
- Every change sends the record `version`, so an edit made on another device is never overwritten.
- No external images, fonts or APIs: public iavica apps can only talk to iavica.

## Make your own from it

Give `index.html` to your AI and say what you want to change, and **ask for a new `appId`**
(see [examples/README.md](../README.md#use-an-example-as-the-starting-point-of-your-own-app)).

## License

`index.html`: MIT, © iavica.com. This README: CC BY 4.0.
