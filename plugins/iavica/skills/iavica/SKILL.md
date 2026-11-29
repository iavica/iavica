---
name: iavica
description: Use when the user wants a small app (tracker, budget, list, CRM, planner, inventory, form…) as an HTML file that keeps its data, works on phone and computer, can be shared with other people, or put online; when an HTML app loses its data (localStorage, artifact storage) and should save it for real; or when the user mentions iavica. Builds the app as a single HTML file connected to iavica and can publish it at <name>.iavica.app after the owner approves by email.
---

# iavica: HTML apps with real data, sharing and an address online

iavica is a hosted backend for single-file HTML apps written by AI: email sign-in with an approval
link, versioned JSON records, multi-device access, sharing by invitation, and hosting at
`https://<slug>.iavica.app/`. The app stays one HTML file; there is no server or database to set up.

## 1. Read the rules first (mandatory)

Fetch **https://iavica.com/ai** and read it completely before writing code. It is the source of truth
(SDK methods, data model, sharing, footer, errors, publishing) and it changes; this skill only
summarizes it. If you cannot fetch it, say so and ask the user to paste it. Never guess SDK method names.
Machine-readable extras: https://iavica.com/llms.txt and https://iavica.com/v1/agent/capabilities.

## 2. Build the app

- One self-contained HTML file. Load the SDK in `<head>`: `<script src="https://iavica.com/sdk/v1/iavica.js"></script>`.
- Generate a UUID v4 `appId` once, write it in the file and never change it. Keep the two-line iavica
  comment from /ai above `Iavica.connect({ appId, appName, locale })`, then `await db.ready()`.
- Store data only through collections (`db.collection(name)`, `add`, `listAll`, `get`,
  `update(id, data, { version })`, `remove(id, { version })`). No localStorage fallback, no
  export/import of the data.
- Handle 401, 409 (version conflict) and 429 as /ai explains; use `idempotencyKey` for records that
  could be created twice.
- Owner-only Invite control (`db.getRole() === 'owner'`, `db.invite(email)`) when sharing makes sense.
- Footer as /ai#footer says: "Persistent data with iavica" (lowercase, orange #e8421a) and Log out.
- Converting an existing app: keep its UI and behavior, replace the storage layer, and keep field names.
- Changing an app that already has data: same appId, never rename saved fields or collections without
  a migration (/ai#data-model).

Examples of complete apps with the prompts that built them: https://iavica.com/apps/ and
https://github.com/iavica/iavica/tree/main/examples.

## 3. Talk to the user like /ai says

The user is usually not technical. Short sentences, their language, at most 3 steps. Never say SDK,
API, token, appId, server, hosting, deploy, collection or JSON to them. Use the messages in
/ai#talk almost word for word (Spanish ones exactly), for example when delivering the app:

> Your app is ready. 1. Save this file as {file-name}.html and open it. 2. The first time, it will ask
> for your email. You will get an email from iavica: press Approve. From then on, your data saves by
> itself. 3. Want it on your phone? …

Fill in every placeholder with real values.

## 4. Publish it (you can make HTTP requests, so use Path A of /ai#publish)

1. Ask: which address (propose 3–5 two-word candidates, 6–30 chars) and private (only them and the
   people they invite) or public (anyone with the link, each with their own data). Recommend private for
   personal or family data.
2. `POST https://iavica.com/v1/publish/subdomains/check` with `{"slugs":[…]}`; let the user pick an
   available one. Ask for the owner's email; never guess it.
3. `POST https://iavica.com/v1/agent/authorizations` with
   `{"appId","email","slug","visibility","clientName":"Claude Code"}`. Tell the user: "I've sent you an
   email from iavica: press Approve."
4. Poll `POST /v1/agent/authorizations/<id>/token` with header `X-Iavica-Poll-Secret` every 5 s
   (202 = wait, 200 = token, 410 = stop and ask). Keep the token out of the HTML and out of git
   (e.g. an untracked `.env`).
5. `POST /v1/projects/<projectId>/publish/deployments` with the raw HTML
   (`Content-Type: text/html; charset=utf-8`, `Authorization: Bearer …`, a new `Idempotency-Key`).
   Read `warnings` and fix them.
6. Confirm with `GET /v1/projects/<projectId>/publish` (`state: "published"`), then give the link:
   "Ready: https://{name}.iavica.app (private | public)."

Later versions: step 5 again with the same token and a new Idempotency-Key. Public apps may only talk to
iavica (no external APIs or remote images). Limits and every error code: /ai#publish.
