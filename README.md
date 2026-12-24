# Casino Blackjack

A play-credit blackjack game for the browser, built with plain HTML, CSS and JavaScript. It is meant as a small, optional anti-boredom game that can later sit on a personal webpage.

**Virtual chips only. No real money.**

These notes describe goals and requests as last recorded on 23 December 2026. They do not confirm that each item is finished.

## Files

- `index.html`
- `style.css`
- `game.js`
- `README.md`

The source files still need to be added to this repository.

## Scope

- Build only the game, as an independent web app.
- Keep it modular so it can go in an iframe later.
- Website, invitation popups and iframe work are future plans.
- AI character opponents and difficulty modes. Keep the existing characters.

## Rules

- RDR2-style blackjack: split, even money, insurance, double down.
- Chips: the old 5-value chip is removed and the 1-value chip stays.

## Opening pages (welcome, book, name entry, mode choice)

- Cinematic layout with unusual spacing, on these pages only.
- The host comments to the player.
- Host and comment bubble both on the right, close together.
- Name-entry and mode boxes placed well beside them.
- The book must sit properly in the host's hand.

## Table and interface

- One gear icon replaces the right-side icons and opens the bank and chip vendor.
- Cash, chips and bank balance (money image in `casino_me`).
- One chip stack with a single top face.
- Opponents' cards the same size as the player's, with their bets visible.
- Dealer name highlighted blue on the dealer's turn.
- Shorter stack box and a full-height Table Talk panel.

## Premium evolution stages

1. Audit
2. Creative direction
3. Technology choices
4. Interface
5. Animation
6. Gameplay
7. Polish

Goal: a futuristic, premium feel. The stage 1 audit has been delivered.

## Priorities

- Fix gameplay bugs
- Improve the chip and betting system
- Premium visual identity, interface, animations and sound design
- Responsive layouts
- Cross-browser testing

Each new library (GSAP, Howler, Phaser, PixiJS, Lucide) is to be justified before it is added.

## Reported issues (21 December 2026)

- Dealer cards sometimes turn transparent.
- A "You have insufficient CR" message appears without a clear cause.
