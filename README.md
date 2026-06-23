# Jack

Jack is a roguelite Blackjack web game built with vanilla HTML, CSS, and JavaScript. It adds a run-based Cash/Credits economy, combo multipliers, Jokers, shop upgrades, automation, extra players, live stats, and a dark modern casino UI.

## Play Locally

Open `Code/index.html` in a browser.

You can also open the root `index.html`, which redirects to the playable game.

## Features

- Standard Blackjack rules with Hit, Stand, dealer hit-to-16/stand-on-17 behavior, and dynamic Ace scoring.
- Run economy with Cash, Credits, Top Credit score, high score, and game over restart flow.
- Combo payouts for Exact 21, Charlie hands, and suited Blackjack.
- Joker support cards that count as 0, double winning income, and protect losing bets.
- Scaling shop system with random upgrades purchased using Credits.
- Automation upgrades for Auto-Deal and a programmable bot.
- Repeatable upgrades for extra players and increased Joker frequency.
- Expandable side panels for rules, statistics, and active powerups.

## Project Structure

```text
.
├── Code/
│   ├── index.html
│   ├── script.js
│   └── styles.css
├── Card Images/
│   └── playing card image assets
└── index.html
```

## Assets

The game expects card images in `Card Images/` using the current filenames, such as:

- `ace_of_spades.png`
- `king_of_hearts2.png`
- `black_joker.png`
- `red_joker.png`

## GitHub Pages

If publishing with GitHub Pages, deploy from the repository root. The root `index.html` redirects visitors to `Code/index.html`.
