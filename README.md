# מעגלי השפעה · Influence Circles

An interactive p5.js map of 11,998 top Instagram accounts. Each dot is an account. The more followers it has, the closer it sits to the center. The circle is split into wedges by category, and dashed rings mark the influence tiers (100M, 10M, 1M, 100K, 10K followers).

מפה אינטראקטיבית ב־p5.js של 11,998 חשבונות אינסטגרם מובילים. ככל שלחשבון יש יותר עוקבים, הוא קרוב יותר למרכז. העיגול מחולק לגזרות לפי קטגוריה, והטבעות מסמנות את מעגלי ההשפעה.

## Features

- Highlight any country's accounts (Israel by default) against the rest of the world
- Show the world's top 20, 100, 1,000, 5,000 or all accounts
- Search any account by name or @username
- Account counts on every influence ring
- Click a dot for a card with a link to the Instagram profile
- Category focus, ripples, a center pulse and a slowly turning lens ring (the motion button turns them off)

## Run it

Open `index.html` in a browser. No build step and no server needed.
It loads p5.js 1.9.4 from cdnjs and the Heebo and Rubik fonts from Google Fonts.

To publish it, turn on **GitHub Pages** for this repository (Settings → Pages → Deploy from branch → `main` / root).

## Files

| File | What it holds |
|---|---|
| `index.html` | The page, styles and the p5.js sketch |
| `data.js` | The accounts as `window.IG_DATA`: `[username, name, followers, rank, categoryIndex, country, type]` |

## Data

Built from `latest.csv`, a snapshot of each account's latest follower count (late September to October 31, 2026). An account's country is the main country listed for it in the file. Distance from the center uses a log scale. Accounts under 1,000 followers sit on the outer edge.
