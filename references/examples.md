# Examples

Three finished prompts at three sizes. Match their level of detail, not their wording: every idea gets its own sections, requirements, and non-goals.

## Contents

1. Small tool, no target named (about 250 words)
2. One feature in an existing codebase, for Cursor (about 200 words)
3. Large product, phased, for Claude Code (Phase 1 only)
4. A brainstorm: the first message and the brief

---

## 1. Small tool, no target named

**User:** "I want a habit tracker. Add habits, tick them off each day, see a streak. Just for me, keep it simple."

`````
````markdown
# Build a personal habit tracker

## Goal
A single-user web app for adding daily habits, checking them off each day, and seeing the current streak for each one.

## Assumptions (change if needed)
- One user, no accounts. Data stays in the browser (localStorage).
- Stack: React, TypeScript, Vite, Tailwind.
- A "day" follows the user's local time zone.

## Requirements
- [ ] I can add a habit by name, and rename or delete it. Deleting asks for confirmation.
- [ ] Each habit shows a checkbox for today. Ticking it marks today done; unticking undoes it.
- [ ] Each habit shows its current streak: consecutive days done, ending today or yesterday.
- [ ] Missing a day resets the streak to 0. Past days can't be edited.
- [ ] With no habits yet, the page shows a short empty state with the add form.
- [ ] Data survives a page reload.
- [ ] Works on a phone screen.

## Out of scope
Accounts, sync, reminders or notifications, charts, history editing, categories.

## Done when
- `npm install`, `npm run build`, and `npm test` pass.
- Unit tests cover the streak logic: a gap day, a habit done today, a habit last done yesterday, and a habit never done.
- Report what you built and anything you left out.

## How to work
Plan the data shape first, keep the streak logic in one pure function, and build in small steps.
````
`````

Written for a repo agent, since no tool was named. Check the local-time-zone assumption.

---

## 2. One feature in an existing codebase, for Cursor

**User:** "Prompt for Cursor: add CSV export to the reports page in my Django app. Only staff should be able to export."

`````
````markdown
# Add CSV export to the reports page

## Context
This is an existing Django app. Add a CSV export of the data the reports page already shows.

## First
Read the reports view, its URL route, its template, and how the app checks staff permissions today. Follow the existing patterns and naming. Don't add a new dependency; Python's `csv` module is enough.

## Requirements
- [ ] Staff users see an "Export CSV" button on the reports page. Non-staff users don't see it.
- [ ] The export holds exactly the rows and columns the page shows, with the page's current filters applied.
- [ ] Non-staff users who call the export URL directly get a 403.
- [ ] The file name includes the date, for example `report-2026-12-07.csv`.
- [ ] Large reports stream instead of loading everything into memory.

## Out of scope
Excel or PDF formats, scheduled exports, emailing reports, changes to the report page's layout.

## Done when
- Tests cover: staff download, non-staff 403, filters respected, empty report (header row only).
- The existing test suite still passes.
- Report the files you changed.
````
`````

No questions needed: Cursor can read the codebase, so the prompt tells it to look first.

---

## 3. Large product, phased, for Claude Code

**User:** "Restaurant ordering: customers scan a QR at the table, order from the menu, the kitchen sees orders live, the owner edits the menu. Payments later. Use Claude Code."

`````
````markdown
# Table ordering app, Phase 1: scan, order, kitchen screen

## Goal
A diner scans a table's QR code, orders from the menu, and the order appears live on a kitchen screen. This phase proves that end-to-end flow. Later phases are listed under Out of scope.

## Assumptions (change if needed)
- One restaurant. Next.js, TypeScript, Tailwind, PostgreSQL, a server-side ORM.
- Live updates through server-sent events or polling every few seconds, whichever is simpler here.
- The menu is seeded from a script in this phase; no menu editor yet.
- Diners don't sign in. Kitchen staff sign in with a single shared password from an environment variable.

## Requirements
- [ ] Each table has a URL like `/t/12`; a script prints one QR code per table.
- [ ] The diner sees the menu by category with names, prices, and photos when present.
- [ ] The diner builds a cart (add, remove, change quantity, add a note) and places the order.
- [ ] After placing, the diner sees an order status that updates: received, preparing, ready.
- [ ] The kitchen screen lists open orders oldest first, with table number, items, notes, and time since ordered.
- [ ] Kitchen staff move an order through received, preparing, ready, served.
- [ ] A new order shows on the kitchen screen within 5 seconds without a reload.
- [ ] An empty cart can't be submitted; a failed submit shows an error and keeps the cart.

## Data model
Table (id, number), Category (id, name, sort order), MenuItem (id, category, name, price, photo url, available), Order (id, table, status, created at), OrderItem (order, menu item, quantity, note).

## Out of scope (later phases)
- Phase 2: owner menu editor and item availability toggles.
- Phase 3: online payments (Stripe, test mode first).
- Phase 4: sales reports.
- Not planned: delivery, loyalty, multiple restaurants.

## Secrets and safety
Configuration in environment variables with a `.env.example`. No secrets in code.

## Done when
- `npm run build`, `npm run lint`, and the tests pass.
- An end-to-end test covers: open `/t/1`, add two items, place the order, see it on the kitchen screen, mark it ready, see "ready" on the diner's page.
- The README explains setup, seeding, and printing QR codes.
- Stop after Phase 1 and report what works, what is mocked, and anything you'd change before Phase 2.

## How to work
Plan the schema and routes first, then build the diner flow, then the kitchen screen. Check each step before moving on.
````
`````

Next phases, when ready: menu editor, payments, reports. Ask me for each prompt in turn.

---

## 4. A brainstorm: the first message and the brief

**User:** "My five-a-side group splits the pitch cost every week and it's always a mess. Maybe an app? Or something simpler, I'm not sure. I'd build it with v0."

The doubt is about the idea itself (what to build), so brainstorm. The first message says the idea back and asks one question:

> Here's what I have so far.
> **You said:** a weekly five-a-side game, the pitch cost is split between the players, keeping track is a mess, and you'd build it with v0.
> **I'm assuming:** 10 to 14 players, one organizer who pays for the pitch up front, and nobody wants to install an app.
>
> **First question: what's the messiest part?**
> - **A. Knowing who owes what** (my pick to start with: the running balance is usually the real pain, not the payment)
> - **B. Collecting the money**
> - **C. Knowing who's playing each week**

After a few answers, the brief:

> **Brief**
> - **What:** a shared web page where the organizer logs each game and who played; it shows who owes what.
> - **For:** one organizer who edits; players view it through a link, with no sign-up.
> - **Approach:** one web app built in v0. No payments inside it; people keep paying by bank transfer, and the page tracks balances.
> - **Must-haves:** add a game with its cost and players, split evenly, mark a debt as paid, a running balance per player.
> - **Out:** in-app payments, player accounts, chat, stats.
> - **Target:** v0.
>
> Write the prompt?

Only after a yes does the prompt get written, with these choices in its requirements rather than under Assumptions.
