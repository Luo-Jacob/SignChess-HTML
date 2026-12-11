# SignChess

> **Zero-backend, single-file HTML5 abstract strategy board game** with a Web Worker bitboard AI engine, live Eval Bar, replay AI diagnostics, and serverless multiplayer over public Nostr relays.

**Play Online (GitHub Pages)**: <https://luo-jacob.github.io/SignChess-HTML/>  
**Download Single-File Edition**: Grab [`SignChess.html`](SignChess.html) (or download from [Releases](https://github.com/Luo-Jacob/SignChess-HTML/releases)) and open it directly in any browser — works offline via `file://` as well!

---

## Core Rules

- **Board & Goal**: Default `7×7` board (customizable to `5×5` / `6×6` / `7×7`, `4` or `5` in a row to win, `0 / 2 / 4` symmetric obstacles).
- **Placement Restriction**: Every piece has geometric directional markers. After placing a piece at `(r, c)`, your opponent's next move **must** land on one of the valid empty cells pointed to by that piece.
- **Free Move**: If all pointed cells are out of bounds, occupied, or obstacles, the opponent gains a **Free Move** and may play on any empty cell on the board.
- **8 Piece Types**:
  - `o` (Ring): 8 surrounding Moore neighbors (no rotation)
  - `plus` (Cross / X): 45° × 8-way rotation alternating orthogonal `+` and diagonal `×`
  - `t` (T-Shape): 3 orthogonal neighbors, 90° × 4 rotation
  - `l` (L-Shape): 2 adjacent orthogonal neighbors, 90° × 4 rotation
  - `btree` (Fork): 2 same-side diagonal neighbors, 90° × 4 rotation
  - `line` (Line): 2 opposite-direction cells, 45° × 8-way rotation (`—`, `\`, `|`, `/`)
  - `tri` (Arrow): 1 cell straight ahead, 90° × 4 rotation
  - `belt` (`>>` Belt): shoots along its facing ray, jumping over intermediate cells to target the furthest empty cell, 90° × 4 rotation

---

## Key Features

- **4 Game Modes**:
  - **AI**: 4 difficulties (`Easy`, `Normal`, `Hard`, `Sure?`) with 1st / 2nd turn selection. Top difficulty runs depth-16 Iterative Deepening, Aspiration Windows, PVS, LMR, 262,144-slot `Uint32Array` dual-hash Transposition Table, Killer & History heuristics in a Web Worker.
  - **2P**: Local pass-and-play.
  - **Online**: Serverless P2P-style play via 18 public Nostr `wss://` relays with auto latency ping, pure-JS SHA-256 + BIP-340 secp256k1 Schnorr signing, host-controlled **Allow Undo** (request-confirm) & **Allow Hint** permissions.
  - **Watch (Spectate)**: AI vs AI with independent difficulty levels, pause/resume, and opening presets (including a custom board editor).
- **Live Eval Bar & Replay AI Check**: Real-time Sigmoid win-rate bar, lossless replay snapshots, `FC2|...` notation import/export, and move-by-move AI diagnostics (`!! Brilliant`, `✓ Solid`, `? Inaccuracy`, `?? Blunder`, `?? Missed Win`).
- **Tactile UX & Customization**: Dynamic laser/belt FX, victory confetti, Web Audio synthesized SFX, mobile haptics, full keyboard shortcuts (`1~8`, `R`/`E`/`Q`, Arrow keys, `Space`/`Enter`, `Z`, `H`), 6 built-in themes + full color/geometry sliders, bilingual `中文 / English`, and auto-resume snapshots.

---

## Credits

- **Author**: [github.com/Luo-Jacob](https://github.com/Luo-Jacob)
- **Idea by**: 张铭轩 (`QQ3227737116`)
- **License**: [MIT](LICENSE)
