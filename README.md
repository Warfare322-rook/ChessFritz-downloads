<div align="center">

# ♞ ChessFritz

### The offline chess workstation for Windows: review your games, train on your own mistakes, and play Stockfish, Maia or Lc0, all on your own computer.

[![Download](https://img.shields.io/badge/Download-Windows%20installer-2ea44f?style=for-the-badge&logo=windows)](https://github.com/Warfare322-rook/ChessFritz-downloads/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge)
![Offline](https://img.shields.io/badge/works-100%25%20offline-8957e5?style=for-the-badge)
![Engines](https://img.shields.io/badge/engines-Stockfish%2019%20%7C%20Maia%20%7C%20Lc0-f0883e?style=for-the-badge)

<img src="docs/screenshots/review.png" alt="ChessFritz Game Review with engine-verified explanations" width="100%">

</div>

---

## Why ChessFritz?

Most chess tools send your games to a website. **ChessFritz keeps everything on your PC.** Import your games, let a real engine check every move, and get plain-language explanations of *why* a move was good or bad, with arrows drawn straight on the board. Then turn your own mistakes into puzzles, drill your weak spots, and play against engines that fit your level.

- **Private and offline.** Your games, analysis and training never leave your computer. The only optional online feature is Lichess.
- **Engine-verified, never invented.** Puzzles, labels and tactics come from engine analysis of *your* games. Anything that could not be verified is labelled as such.
- **Everything in one place.** Review, analysis board, play (including Lichess and a real board with a camera), puzzles, a HIARCS opening book, repertoire training, endgames, databases, studies, engine matches and player statistics.
- **Easy install.** One installer with Stockfish, Maia and the runtime it needs bundled. No Python, no browser components to hunt down.

---

## Features

### 🔍 Game Review
<img src="docs/screenshots/review.png" alt="Game Review" width="100%">

- Import PGN files (or connect Lichess) and review any game at **Quick, Deep or Maximum** depth.
- Every move is graded by expected points: **Brilliant, Great, Best, Excellent, Good, Book, Inaccuracy, Mistake, Miss, Blunder**.
- **Evidence-verified Brilliant moves**: sacrifices are checked by the engine before they earn the label, and a brilliant move gets a celebration on the board.
- **Guided mode** explains each key moment in plain language; **Expert mode** shows the engine lines.
- Arrows and marks show the punishing reply, the better move, hanging pieces, pins, forks, skewers and mates. Hover the phrases in the explanation to see them drawn.
- An **evaluation graph** with every critical moment, per-player **accuracy**, opening names and ECO codes.
- **Coach explanations** with fact-checking, and **Read aloud**.
- **Highlights** (ChessBase-style auto annotate) and **Export annotated PGN** that Chess.com and Lichess can draw.
- Analysis runs in a native thread, is saved position by position and survives a restart.

### 🧪 Analysis Studio
<img src="docs/screenshots/studio.png" alt="Analysis Studio" width="100%">

- Play any move on the board and see it labelled **live** with the same rules as Game Review.
- Switch between lenses on one board: **Coach, Human, Plan, Heatmap and Tal**.
- **Maia human-move predictions** for ratings from 600 to 2600: see what players of your level would actually play.
- **Ask Coach**: type a question about the position ("Why not Nf3?") and get the idea first, with moves you can hover to see on the board.
- **Position Atlas**: a positional strategy map covering structures, plans, pawn breaks and routes.
- **Tal Lab**: a sacrifice system that grades attacks as *Sound*, *Tal* or *Unsound*.
- **Engine agreement votes** across several engines, and Fritz-style **Kibitzers**.
- **Load Position** from an image (screenshot), FEN, PGN or the setup dialog.

<img src="docs/screenshots/kibitzers.png" alt="Kibitzers" width="100%">

### ⚔️ Play and Practice
<img src="docs/screenshots/play.png" alt="Play and practice" width="100%">

- Play **Maia** (human-like at ratings you choose), **Stockfish** at typed Elo levels, or **Lc0** with bundled Maia nets.
- **Coach mode**: coaches chime in as you play, each with their own voice.
- **Practice mode** with takebacks, hints (idea, then piece, then move) and *Show threats*.
- **Hand and Brain** mode with a partner.
- Finished games are saved to your library and can be reviewed in one click.

### 📖 HIARCS Opening Book
- A bundled **HIARCS opening book** covers **2,839 named openings in 135 families**, each with the number of games, White/draw/Black results and average player rating.
- Search by name, ECO code or moves, and sort by popularity or ECO.
- Open any opening to see the book's moves, ranked by how often they were played and how well they scored.
- **Turn any book opening into a course** of main lines, trained with Learn, Practise and spaced repetition.
- **Drill against the book**: the opponent answers with book moves (weighted by how often they were played) or with real Lichess games at a rating you pick. Every move you make is graded: *Main move*, *Book alternative*, *Rare book move* or *Out of book*.
- The same book powers the **Book** label in Game Review and the opening explorer in the Analysis Studio.

### 🎯 Opening Training and Your Repertoire
- Press **"Add this line to my repertoire"** on the Analysis Board to save any line to a course of your own, for White or Black.
- **My opening courses** collects your repertoire next to the built-in courses and drills it with **Learn, Practise and spaced repetition**.
- The Home page shows **opening lines due today**, so a few minutes a day keeps your repertoire fresh.
- An **Opening library** explains every opening with its plans, typical ideas and key lines.
- Track **how each of your openings scores** in Players and statistics.

### 🌐 Play on Lichess
- Connect your Lichess account with one click and **play real, live games** inside ChessFritz: pick a time control and play casual or rated.
- Finished games are **saved and reviewed automatically**, with flip-clock timing and clock times in the move list.
- Built for fairness: while a live game is running, engine help (analysis, hints, coach, Maia, explorer, tablebases and book) is **locked**.

### 📷 Play on a Real Board (Camera Board Recognition)
- Play **Lichess games on your physical chess board**: a camera watches the board, recognises every move you make and plays it on Lichess for you.
- A built-in **neural network reads each square** on your computer, with no cloud service and no Python to install.
- **Finds the board automatically**, or you can click its four corners. Works with an **overhead or an angled camera**.
- Detected moves are sent at once and **spoken aloud**, so you never have to look at the screen. Promotions are auto-queened.
- You copy your opponent's reply onto the board, and ChessFritz warns you if the board and the game drift apart.

### 🖼️ Board Recognition From Images and Screenshots
- **Load Position** turns a **screenshot or a book diagram into a playable position**: paste, drag and drop, pick a file, or use the built-in screen **Snip** tool.
- Also loads from FEN, PGN or a Lichess-style **board editor** (piece trays, side to move, castling, en passant).
- Engines start switched off after loading, so you can step through and think first.

### 🧩 ChessFritz Vision (Browser Extension)
- A companion **Chromium extension** reads the board on any web page, video or book diagram, and shows the best moves as **arrows right on the page**.
- **Snapshot** mode for a single position, **Live** mode for videos and games in progress.
- Runs **Stockfish and Maia entirely in the browser**, with one-click **Open in Lichess / Chess.com**.
- Reads the board's orientation from its coordinates and understands many piece sets.
- Fair play built in: engine help is blocked on live games against humans.
- **Read aloud** mode for eyes-closed puzzles: it speaks the position and you answer by voice.

### 🗳️ Engine Votes
- Run **several engines at once** (Stockfish, Maia, Lc0, any UCI engine) and see where they **agree**: each candidate move gets one arrow with a **vote count**, so consensus moves stand out immediately.
- Hover any engine line to see it played out on a small board, with figurine notation.
- The evaluation bar can switch between views, and each engine keeps its own settings and profile.
- Works in the Analysis Studio and inside Studies.

### 📥 Import Games and Puzzles
- **Import games** from Chess.com, Lichess or any PGN file, then review them or turn them into puzzles.
- **Install the full Lichess puzzle database** (about 6 million puzzles) from inside the app, with no command line.
- Puzzles from your own games are verified by Stockfish and sorted by theme; a weakness profile picks the ones you need most.

### 📚 Studies
- Build **Studies** with chapters, comments, arrows, highlights and interactive lessons.
- A **study workspace** with rail tabs, **multi-engine votes**, tactic walk-throughs, autoplay, clocks and a database tab.
- **Notes float on the board** and each move can carry one mark badge from a custom icon set.
- **Export PGN** and import Lichess studies by link.

### 🏆 Engine Arena
<img src="docs/screenshots/arena-live.png" alt="Engine Arena" width="100%">

- Run **matches and tournaments** between any UCI engines on a real clock: round robin, knockout and more.
- Watch several boards at once, resume interrupted events, and save results as PGN.
- Built-in **test sets and benchmarks**, plus standings and rating tables.

<img src="docs/screenshots/arena-tournament.png" alt="Tournament standings" width="100%">

### 🧩 Puzzles From Your Own Games
- **Generate Puzzles** from the mistakes in your games or your opponents' games. Each puzzle is checked by Stockfish.
- Alternative winning moves are recognised ("Also winning").
- The **Lichess puzzle database** (millions of puzzles) can be installed inside the app.
- **For you**: puzzles picked from your own weakness profile, plus timed runs and a training streak.
- Themed puzzle sets using detectors aligned with Lichess.

### 📚 Learn
- **Opening courses** with spaced repetition.
- **Endgame drills**: 77 topics, with positions checked against tablebases.
- **Positional Trainer** with hundreds of strict, hand-checked exercises, and coaches that explain your misses.
- **Coordinates trainer**: find and name squares against the clock.

<img src="docs/screenshots/coordinates.png" alt="Coordinates trainer" width="100%">

### 📈 Players and Statistics
- Search a player by username and get a **full report** built from their analysed games.
- Skills, phases, openings, pieces, tactics and game shapes, with **performance-based part ratings**.
- **Prep workspace**: a per-player explorer and games list, with an engine evaluation column.

### 🗄️ Databases and Studies
<img src="docs/screenshots/databases.png" alt="Database Manager" width="100%">

- A ChessBase-style **Database Manager**: open, search, copy and export game collections, with `.cfdb` database files and a fast native importer.
- **Studies** with chapters, comments, arrows and interactive lessons, with multi-engine votes right in the study.
- Notes float on the board and each move can carry one mark badge.

<img src="docs/screenshots/studies.png" alt="Studies" width="100%">

<img src="docs/screenshots/ask-coach.png" alt="Ask Coach" width="100%">

### 🛠️ Engine Management
<img src="docs/screenshots/engine-management.png" alt="Engine Management" width="100%">

- Add any **UCI engine** and tune its parameters; make Active / Inactive / Delete choices from one dialog.
- Fritz-style engine profiles and a comparison dock for kibitzers.

### 💎 More Hidden Features
- **Learn from mistakes**: replay the exact positions you got wrong in a reviewed game.
- **Heatmap**: every legal move scored on the board, so traps and hidden gems stand out.
- **Human moves (Maia)**: see what players of any rating from 600 to 2600 would play.
- **Hand and Brain** with an engine partner.
- **Brilliant slam**: a brilliant move lifts the piece off the board with ripples and a thud. Wins and losses have their own game-end effects.
- **Old-style flip clock** with a wooden case, tick sound and lamp, plus real game clocks in reviews.
- **Position Atlas, Tal Lab and Prep**: strategy maps, a sacrifice lab and opponent preparation.
- **Command palette** (`Ctrl+K`) finds any page or action instantly.

### ✨ Workspace and Polish
<img src="docs/screenshots/home.png" alt="Home and tabs" width="100%">

- A **tabbed workspace**: keep several studies, databases and tools open at once.
- A command palette (`Ctrl+K`) to jump anywhere.
- Dark theme, 3D buttons, custom piece sets and sounds, motion that respects *Reduce motion*, and layouts tested from small windows up to 1920x1080 at 100 to 150 percent scaling.
- Colour-blind friendly marks and optional animations.

---

## Download

Grab the newest Windows installer from the **[Releases page](https://github.com/Warfare322-rook/ChessFritz-downloads/releases/latest)**.

1. Download and run the installer.
2. Open ChessFritz and import a PGN (or pick *Play Maia or Stockfish* to start straight away).
3. Press **Game Review** and choose Quick, Deep or Maximum.

**Requirements:** Windows 10 or 11 (64-bit). The installer is large (about 1.4 GB) because it bundles Stockfish, Maia and its own web runtime so nothing else needs to be installed.

---

## Privacy

ChessFritz works fully offline. There is no account, no telemetry and no upload of your games. The only optional network feature is Lichess (the opening explorer and importing your games), and it only runs when you connect it.

## Credits and licences

ChessFritz bundles [Stockfish](https://stockfishchess.org) (GPL v3, runs as a separate process), Maia and Lc0 networks, and several piece sets, sounds and fonts. Their licences are listed inside the app under **Settings, Credits and licences**. Opening names come from the CC0 [lichess-org/chess-openings](https://github.com/lichess-org/chess-openings) dataset. Some bundled assets are non-commercial upstream, so this build is intended for personal use.

---

<div align="center">

**If ChessFritz helps your chess, please ⭐ star this repository. It helps other players find it.**

</div>
