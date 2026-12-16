# ♟️ Online Multiplayer Chess

A real-time Human vs. Human online multiplayer chess web application built as a single-file HTML app powered by **Firebase Realtime Database** and **Firebase Authentication**, hosted on **GitHub Pages** and ready for **Google Sites** embedding.

🔗 **Live Demo:** [https://lungmoo.github.io/online-chess/](https://lungmoo.github.io/online-chess/)

---

## ✨ Features

- **Real-Time Human vs. Human Multiplayer**: Create a room with a 6-digit room code or join directly from the live lobby.
- **Live Public Matches Lobby**: View active public rooms in real time with player info, time controls, spectator counts, and one-click **Watch / Join**.
- **Ranked & Casual Modes**:
  - **Ranked Mode**: Elo-based rating system starting at **D-1 (700)** across 4 major tiers (**D, C, B, A** — 4 sub-ranks each). Matchmaking enforces same-tier battles (e.g., B-tier vs. B-tier).
  - **Casual / Friend Mode**: Play freely with friends across any rank without affecting ratings or stats.
- **Disconnect Loss Protection**: Automatically settles active matches if an opponent disconnects mid-game.
- **Google Sign-In & Player Profiles**:
  - Sign in with Google (or play as a Guest).
  - Custom display names, country flags, and automatic **128×128px** square avatar compression.
  - Track rating, peak rating, rank badge, W/L/D record, win rate, streaks, and recent ranked match history.
- **Full Chess Rules & Clocks**:
  - Complete legal move validation (castling, en passant, pawn promotion, check, checkmate, stalemate, draw).
  - Synchronized chess clocks with Fischer increment and timeout detection.
- **Spectator Mode & Social**: Watch live games, flip the board, review move history, and send in-game chat messages or reactions.
- **Bilingual UI**: Instant switching between **English (EN)** and **Japanese (日本語)**.

---

## 🚀 Setup & Deployment

1. **Clone or Download** this repository (`index.html`).
2. **Create a Firebase Project** in the [Firebase Console](https://console.firebase.google.com/):
   - Enable **Google** (and optionally **Anonymous**) sign-in under **Authentication → Sign-in method**.
   - Create a **Realtime Database** instance and note your `databaseURL`.
   - Register a Web App (`</>`) and copy your `firebaseConfig`.
3. **Configure `index.html`**:
   - Open `index.html` and replace the placeholder values in `FIREBASE_CONFIG` with your Firebase project credentials.
4. **Deploy**:
   - Push `index.html` to GitHub and enable **GitHub Pages** under **Settings → Pages** (`main` branch / `root`).
   - *(Optional)* Embed the GitHub Pages URL into **Google Sites** via **Insert → Embed → By URL**.

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, Tailwind CSS (CDN), Vanilla JavaScript
- **Backend / Sync**: Firebase Authentication & Firebase Realtime Database
- **Hosting**: GitHub Pages

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
