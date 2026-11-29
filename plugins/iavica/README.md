# iavica plugin for Claude Code

Ask Claude Code for a small app and get a single HTML file whose data is **saved online** with
[iavica](https://iavica.com): on every device, shareable by email, and published at
`your-app.iavica.app` once you approve it from your email.

## Install

```bash
claude plugin marketplace add iavica/iavica
claude plugin install iavica@iavica
```

Or from inside a session: `/plugin install iavica --marketplace iavica/iavica`.

## Use

Just ask, for example:

- "Make me an app to track our family expenses, and put it online."
- "This HTML app loses its data when I change computer. Make it save it properly."
- "Build a guest list for our wedding that my partner can edit too."

The `iavica` skill loads by itself when the request fits. Claude reads https://iavica.com/ai, builds
the app, and, if you want it online, asks for an address and sends you one approval email.

## What it does not do

It never publishes without your approval by email, never puts keys or tokens in the app, and never
moves your data anywhere else. iavica is free for 3 published apps.

License: MIT.
