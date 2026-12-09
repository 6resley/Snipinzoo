# Snipinzoo

Team site for Snipinzoo, trickshotting and sniping since 2011. It's a single page (`index.html`) built as a game-style lobby menu:

- Title screen ("Snipin Zoo" lockup + Press Any Key); press **R** on the menu to replay it
- Main menu: Roster, Unleash the Beasts, Feed the Beasts, About, Branding Kit, Store, Socials
- Live lobby: visitors enter a gamertag and show up in the party list (works when hosted as a claude.ai artifact; elsewhere it needs a realtime backend)
- Branding kit download popup, gamertag profanity filter

## Editing

All text, names, links, episodes and options live in the `CONFIG` block near the bottom of `index.html`.
Colours are at the top under `:root`.

## Files

- `index.html` — the whole site
- `sz-lockup-logo.png` — gold SZ logo used in the title-screen lockup
- `fonts/` — licensed webfonts (Bank Gothic Medium, ITC Conduit Regular & Bold)

## Credits

The SZ logo is Snipinzoo's own. Fan-made team site; not affiliated with any game publisher.

## Live lobby on snipinzoo.com (Firebase)

The home screen's party list uses Firebase Realtime Database when the site runs on its own domain.

1. Create a Firebase project, add a **Web app**, and copy its `firebaseConfig` into `CONFIG.firebase` in `index.html`.
2. **Build → Authentication → Sign-in method:** enable **Anonymous**.
3. **Build → Realtime Database:** create a database, then paste `database.rules.json` into its **Rules** tab and publish.

Each visitor's tab signs in anonymously and can only write its own entry under `lobby/`; Firebase removes it when the tab closes.
