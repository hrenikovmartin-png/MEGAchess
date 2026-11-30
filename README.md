# MEGAchess

A polished, responsive chess game built as a lightweight static website.

## Run locally
Open `index.html` in a modern browser with an internet connection. The chess rules library is loaded from esm.sh.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for the Pages deployment. The site will be available at:
   https://hrenikovmartin-png.github.io/MEGAchess/

## Features
- Full legal chess move validation through chess.js (including castling, en passant, promotion, check, checkmate, stalemate and draw rules).
- Local two-player mode and a built-in computer opponent with three search depths.
- Move list, legal-move hints, board flip, undo, promotion selection and configurable clock.
- Responsive dark interface for desktop and mobile.

## Notes
The computer opponent is a lightweight built-in search engine, not a tournament-strength engine. The game is client-side; it does not require an account or backend.