# QUADRA ARCANA

A browser card battle game played on a 3×3 board. Each card has a number on all four sides — place a card next to an opponent's card and flip it by beating its facing number.

**Play:** https://shinkai-dev.github.io/quadra-arcana/

No account, no server. Everything runs in a single HTML file, and your progress is saved locally in your browser (IndexedDB).

## Features

- **184 card types** across seven levels, including five legendary cards with two A-rank (10) sides
- **16 opponents** to unlock and rematch, each with their own deck strength and play style
- **Rescue cards** — draw up to three extra cards during a match to turn a losing hand around
- **Optional rules** chosen before each match: card rotation, open/closed opponent hand, and one-card or winner-takes-all stakes
- **Collection view** to browse every card and track what you own
- Holographic foil effects on high-level cards that react to your mouse

## How to play

1. Build a hand of five cards from your collection.
2. Take turns placing one card on the 3×3 board. When your card's side number is higher than the adjacent opponent card's facing number, that card flips to your color. Equal numbers do not flip, and flips do not chain.
3. After nine placements, the second player's remaining card also counts. The player who owns more cards out of ten wins.
4. Win to take a card from your opponent's hand. Lose, and they take one of yours.

You start with 15 cards (Lv1 ×10, Lv2 ×3, Lv3 ×2). If your collection ever drops to five cards or fewer, you can draw a fresh set of 15. Rescue cards drawn during a match and bonus cards every ten matches have no level cap — even legendary cards can appear.

## Running locally

The game is a single self-contained `index.html` (all artwork is embedded). Just open it in a browser — no build step or web server required.

## Tech notes

- Single HTML file with embedded CSS, JavaScript, and base64-encoded artwork
- Progress (collection, unlocked opponents, record, settings) stored in IndexedDB
- No external requests, no tracking

## License

[MIT](LICENSE)
