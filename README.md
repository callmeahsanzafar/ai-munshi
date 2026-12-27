# AI Munshi — Digital Khata for Small Shopkeepers

A simple, mobile-friendly digital khata (ledger) for small shopkeepers in Pakistan. Instead of writing every udhaar entry in a paper register, the shopkeeper types it the way they speak — in Roman Urdu — and the app understands the name, amount and type automatically.

Example entries:

- `Ahmed ko 500 udhaar` → Ahmed, Rs 500, udhaar diya
- `Ali ne 1000 wapas diye` → Ali, Rs 1,000, wapas mila
- `Fatima 250 udhaar` → Fatima, Rs 250, udhaar diya
- `Bilal se 1,500 wapas mile` → Bilal, Rs 1,500, wapas mila

> **Demo note:** All data is stored only in the browser's `localStorage` on the user's own device. Nothing is sent to any server. The app starts with a few clearly labelled sample entries that can be removed with the **Clear all** button.

## Problem

Small shops in Pakistan still run on paper khata registers. Entries get lost, balances are hard to calculate, and politely reminding a customer about pending udhaar is awkward. Existing accounting apps are mostly in English, need sign-ups, and assume the user is comfortable with forms and menus.

AI Munshi solves this with:

- Roman Urdu input — type like you speak
- Urdu + English labels throughout, so both literate and semi-literate users can follow
- One screen, no sign-up, works offline after first load

## Features

- **Roman Urdu quick entry** — rule-based parser detects name, amount (including `1,500` style) and type (udhaar diya / wapas mila) from free text
- **Parsed preview before saving** — the detected name, amount and type are shown first; if something is missing (no name, no amount, no udhaar/wapas keyword) the app explains it in simple Roman Urdu
- **Manual form** — name, amount, type, date and optional note for users who prefer a form
- **Ledger list** — all entries, newest first, with delete for wrong entries
- **Per-person balance summary** — total udhaar, total repaid, and net balance (lena hai / hisab barabar) for every person
- **Totals dashboard** — total udhaar diya, total wapas mila, net baqi, people/entry count
- **Search & filter** — search by name or note; filter by udhaar / wapas / sample entries
- **WhatsApp reminder generator** — one tap creates a polite Urdu reminder message with the pending amount, with a **Copy message** button and a `wa.me` link (number-less placeholder — the user picks the contact in WhatsApp, or pastes the copied message)
- **Persistence** — entries survive page reloads via `localStorage`
- **Sample data** — 5 seed entries labelled "Sample", plus a **Clear all** button to start fresh
- **Urdu/English labels** with correct right-to-left rendering for Urdu text
- **Mobile-responsive** — designed phone-first, works on desktop too

## How to Run

No build step, no server, no internet needed.

1. Download or clone this folder.
2. Open `index.html` in any modern browser (double-click the file, or open it via `file://`).
3. Start adding entries — try `Ahmed ko 500 udhaar`.

That's it. The whole app is a single self-contained HTML file with inline CSS and JavaScript and no external fonts, images or CDN links.

## Tech Stack

- **HTML5** — semantic, accessible markup
- **CSS3** — inline styles, CSS variables, responsive grid, RTL support for Urdu
- **Vanilla JavaScript** — no frameworks; regex/keyword rule-based Roman Urdu parser, `localStorage` persistence
- No dependencies, no build tools

## How the Parser Works

1. **Amount** — first number in the text (commas allowed, e.g. `1,500`).
2. **Type** — repayment keywords (`wapas`, `ada`, `jama`, `mile`, `wasool`…) win over udhaar keywords (`udhaar`, `qarz`, `baqi`…), so "wapas diye" is a repayment while "udhaar diye" is credit given. If neither appears, it defaults to udhaar diya and warns the user in the preview.
3. **Name** — whatever words remain after removing the amount, keywords and common stop-words (`ko`, `ne`, `se`, `rupay`, `diye`…), keeping up to two words (e.g. "Ahmed Raza").

## Screenshots

<!-- Add screenshots here, e.g.: -->
<!-- ![Quick entry with parsed preview](screenshots/quick-entry.png) -->
<!-- ![Per-person balances and WhatsApp reminder](screenshots/balances.png) -->
<!-- ![Ledger with search and filter](screenshots/ledger.png) -->

_Screenshots to be added._

## Future Scope

- Voice input (speak the entry in Urdu instead of typing)
- Customer phone numbers saved per person, so the WhatsApp reminder opens the right chat directly
- Monthly reports and PDF/print export of the khata
- Backup/restore and sync across devices (with user account)
- Multiple shops / multiple khata books
- Payment-date reminders and overdue highlighting
- Urdu-script input support alongside Roman Urdu

## Disclaimer

This is a demo. Data lives only in the browser on one device — clearing browser data deletes the khata. For important records, keep the paper khata as a backup until backup/sync features exist.
