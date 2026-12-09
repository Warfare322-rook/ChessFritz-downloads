<div align="center">

<img src="docs/logo.png" alt="ChessFritz logo" width="128" height="128">

# ChessFritz

**An offline-first chess analysis, training and play workstation for Windows.**
*Engine-verified game review, human-move modelling, repertoire training, camera-based board recognition and live Lichess play, in one local application.*

[![Download](https://img.shields.io/badge/Download-v0.1.0%20for%20Windows-2ea44f?style=for-the-badge&logo=windows)](https://github.com/Warfare322-rook/ChessFritz-downloads/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D6?style=for-the-badge)
![Offline](https://img.shields.io/badge/runtime-offline--first-8957e5?style=for-the-badge)
![Stack](https://img.shields.io/badge/stack-Tauri%20%C2%B7%20Rust%20%C2%B7%20React%20%C2%B7%20TypeScript-f0883e?style=for-the-badge)

<img src="docs/screenshots/review.png" alt="ChessFritz Game Review: engine-verified explanation with evidence lines" width="100%">

</div>

> This repository hosts the **release builds and documentation**. The sections below describe the system design, the methods behind each subsystem, how each one was checked, and its known limits.

## Contents

1. [Abstract](#abstract)
2. [Design goals](#design-goals)
3. [System architecture](#system-architecture)
4. [Subsystems](#subsystems)
   - [Game Review](#41-game-review)
   - [Analysis Studio](#42-analysis-studio)
   - [Engine votes and kibitzers](#43-engine-votes-and-kibitzers)
   - [Human-move modelling](#44-human-move-modelling)
   - [Play, sparring and coaching](#45-play-sparring-and-coaching)
   - [Opening book and repertoire training](#46-opening-book-and-repertoire-training)
   - [Puzzles and training](#47-puzzles-and-training)
   - [Board recognition (camera and images)](#48-board-recognition)
   - [Live Lichess play](#49-live-lichess-play)
   - [Browser extension](#410-chessfritz-vision-browser-extension)
   - [Engine Arena](#411-engine-arena)
   - [Players and statistics](#413-players-and-statistics)
   - [Databases and studies](#412-databases-and-studies)
5. [Evaluation](#evaluation)
6. [Reproducibility and testing](#reproducibility-and-testing)
7. [Privacy and fair play](#privacy-and-fair-play)
8. [Known limitations](#known-limitations)
9. [Installation](#installation)
10. [References and acknowledgements](#references-and-acknowledgements)

---

## Abstract

Most chess software either runs a single engine behind a web service or exposes raw evaluation numbers without explaining them. ChessFritz is a desktop system that combines **several independent sources of chess knowledge** (a classical alpha-beta engine, neural policy networks trained on human games, an opening book built from millions of master games, and tablebases) and uses them to **explain** positions, not only score them.

Every user-facing claim is tied to evidence. A move is labelled *Brilliant* only after the engine has verified the sacrifice. A puzzle exists only if Stockfish confirmed the tactic in a real game. A coach explanation is built from engine lines and checked against them before it is shown. Where a claim could not be verified, the interface says so.

The application is **offline-first**: analysis, training, vision models and engines all run on the local machine. The only network features are optional ones (Lichess play and the Lichess opening explorer).

## Design goals

| Goal | How it is met |
|---|---|
| **Evidence over assertion** | Labels, puzzles and explanations are generated from engine lines and re-checked against them. Unverifiable items are marked as such. |
| **Local-first and private** | Local SQLite storage, local engines, local neural inference. No account and no telemetry. |
| **Responsiveness** | Long analyses run on native threads, persist position by position and resume after a restart. |
| **Fair play by construction** | During a live game against a human, engine access is **refused in the native layer**, not hidden in the UI. |
| **Verifiability** | Each subsystem has automated tests and, where it matters, a benchmark harness with a written report. |

## System architecture

```mermaid
flowchart LR
  subgraph UI["Front end: React + TypeScript (WebView2)"]
    R[Review] --- S[Analysis Studio] --- P[Play and Practice]
    T[Training] --- A[Arena] --- D[Databases and Studies]
    V[Vision: camera and image reader]
  end
  subgraph Native["Back end: Rust (Tauri)"]
    Q[(SQLite store)]
    W[Analysis worker threads]
    L[Lichess Board API client]
    G[Fair-play lock]
  end
  subgraph Engines["Separate processes"]
    SF[Stockfish 19]
    LC[Lc0 + Maia networks]
    X[Any UCI engine]
  end
  subgraph Data["Local data"]
    B[HIARCS opening book]
    TB[Tablebases]
    PZ[Lichess puzzle DB]
  end
  UI -- IPC --> Native
  Native --> Engines
  Native --> Data
  G -. blocks engines in live games .-> Engines
  V -- ONNX Runtime Web --> M[(Square classifier)]
```

- **Front end:** React and TypeScript in a WebView2 shell. Vision runs in TypeScript with ONNX Runtime Web, so no Python or OpenCV is needed at runtime.
- **Back end:** Rust (Tauri 2). It owns persistence (SQLite), long-running analysis, engine process management, the Lichess client and the fair-play lock.
- **Engines:** Stockfish 19, Lc0 with Maia networks, and any UCI engine you add. They run as **separate processes**; they are never linked into the application.
- **Packaging:** an NSIS installer that bundles the engines, networks and a private WebView2 runtime, so the target machine needs nothing preinstalled.

---

## Subsystems

### 4.1 Game Review

<img src="docs/screenshots/review.png" alt="Game Review" width="100%">

Games are imported from PGN, Chess.com or Lichess and analysed at **Quick, Deep or Maximum** depth.

- **Move grading by expected points.** Each move is graded from win probability, not centipawns: *Brilliant, Great, Best, Excellent, Good, Book, Inaccuracy, Mistake, Miss, Blunder*.
- **Evidence-verified Brilliant moves.** A candidate sacrifice is re-searched before it earns the label, so the label is not a heuristic guess.
- **Accuracy** uses the published Lichess method, reported as *ChessFritz Accuracy*. It is not Chess.com's CAPS2 and is not a cheating verdict.
- **Explanations** (Guided mode) are built from the engine's own lines and fact-checked against them. Expert mode shows the raw lines. Hover any phrase to see the idea drawn on the board.
- **Board annotation:** punishing replies, better moves, hanging pieces, pins, forks, skewers, discovered attacks and mates are drawn as arrows and marks.
- **Evaluation graph** with critical moments, opening names and ECO codes, optional **Syzygy tablebase** support, **Read aloud**, and **annotated PGN export** (`[%cal]` / `[%csl]`) that Chess.com and Lichess render.
- Analysis runs in a **native thread** and is persisted per position, so it survives minimising the window and restarting the application.

No performance rating is shown, because no calibrated model exists for one.

### 4.2 Analysis Studio

<img src="docs/screenshots/studio.png" alt="Analysis Studio with coach, human, plan, heatmap and Tal lenses" width="100%">

A single board with five **lenses** that each answer a different question:

| Lens | Question it answers |
|---|---|
| **Coach** | What is happening, and why? Ask in plain text ("Why not Nf3?"); the answer leads with the idea and links to board demonstrations. |
| **Human** | What would players of a given rating actually play? (Maia) |
| **Plan** | What are the strategic ideas? (**Position Atlas**: structures, pawn breaks, routes) |
| **Heatmap** | Which legal moves are traps, and which are hidden gems? |
| **Tal** | Is this sacrifice *Sound*, *Tal-style* or *Unsound*? (**Tal Lab**) |

Any move played on the board is labelled **live** with the same rules as Game Review. Positions can be loaded from FEN, PGN, a board editor or an image (see [board recognition](#48-board-recognition)). After loading, all engines start switched off so the user can reason first.

<img src="docs/screenshots/ask-coach.png" alt="Ask Coach" width="100%">

### 4.3 Engine votes and kibitzers

<img src="docs/screenshots/kibitzers.png" alt="Kibitzers and engine comparison" width="100%">

<img src="docs/screenshots/engine-votes.png" alt="Study with three engines voting: one arrow per move with a vote count" width="100%">

Several engines run side by side as **kibitzers**. Their candidate moves are merged into a single board display: **one arrow per move, with a vote count** showing how many engines chose it. Consensus is visible at a glance, and disagreement is a signal worth investigating.

- Hover any principal variation to see it played out on a small board with figurine notation.
- Each engine has its own parameters and profile; an Active / Inactive / Delete dialog manages the roster.
- The same multi-engine votes are available inside **Studies**.

<img src="docs/screenshots/engine-management.png" alt="Engine management" width="100%">

### 4.4 Human-move modelling

The **Maia** networks (Maia-1 and Maia-3, including the 5M and 23M variants) predict the move a human of a given rating is likely to play, for ratings from 600 to 2600. This drives:

- *Human moves*: the probability distribution over moves at a chosen rating.
- *Traps*: positions where a large share of players at a rating would choose a losing move.
- *Sparring partners*: opponents whose mistakes look human.

Only Maia is presented as human-like. Stockfish opponents are weakened with typed `UCI_Elo` levels and are described as engine play.

### 4.5 Play, sparring and coaching

<img src="docs/screenshots/play.png" alt="Play and practice" width="100%">

- **Opponents:** Maia, Stockfish at typed Elo levels, or Lc0 with bundled Maia networks.
- **Practice mode:** takebacks, three-step hints (idea, then piece, then move) and *Show threats*, which draws a threat only when the engine confirms it wins material or mates.
- **Coach mode:** several coaches comment as you play, each with an on-device synthesised voice.
- **Hand and Brain:** you and a partner (any Maia rating or Stockfish level) share one side; one names the piece, the other chooses the move.
- Finished games are saved with clock data and can be reviewed in one click.

### 4.6 Opening book and repertoire training

**HIARCS opening book.** A bundled HIARCS book is indexed into a catalogue of **2,839 named openings in 135 families**, each with game counts, White/draw/Black results and average rating.

- Search by name, ECO code or move sequence.
- Any opening can be converted into a **course of main lines**, trained with Learn, Practise and spaced repetition.
- **Book drills:** the opponent replies with book moves weighted by how often they were played, or with real Lichess games at a chosen rating. Every move is graded *Main move*, *Book alternative*, *Rare book move* or *Out of book*.
- The same book supplies the *Book* label in Game Review and the opening explorer, which merges the book, your own databases, your games, masters and Lichess in one tree.

**Personal repertoire.** From the Analysis Board, "Add this line to my repertoire" stores a line in a course of your own, for either colour. Courses are drilled with spaced repetition, and **lines that are due appear on the Home page**. Opening results are tracked per opening in the player statistics.

### 4.7 Puzzles and training

<img src="docs/screenshots/puzzles-for-you.jpg" alt="Puzzles for you: weakness profile and daily mix" width="100%">

- **Verified puzzles.** Puzzles are generated from mistakes in imported games (yours or opponents'). Each is checked by Stockfish; alternative winning moves are accepted as "Also winning".
<img src="docs/screenshots/import-games.jpg" alt="Import games: PGN files, pasted text and Lichess" width="100%">

- **Import.** Drop PGN files or paste PGN text, import from Lichess or Chess.com, or open very large files (master databases, Lichess dumps) natively as a database without loading them into memory.
- **Lichess puzzle database.** The full database (about 6 million puzzles) can be installed from inside the application.
- **Weakness profile.** A "For you" queue prioritises the themes you miss, with timed runs and streaks. Tactic detectors are aligned with the Lichess theme definitions and scored against the Lichess puzzle database.
- **Endgame trainer:** 85 topics and 385 positions (pawn, rook, queen, bishop, knight, advanced endgames and checkmates). Every position is checked by a tablebase or Stockfish, and positions you miss come back for spaced practice.
<img src="docs/screenshots/endgames.jpg" alt="Endgame trainer" width="100%">

- **Positional Trainer:** hundreds of exercises produced by one strict rules module and hand-audited, with coaches that explain misses.
- **Coordinates trainer** for fast square recognition.
- **Learn from mistakes:** replay the exact positions you got wrong in a reviewed game.

<img src="docs/screenshots/coordinates.png" alt="Coordinates trainer" width="100%">

### 4.8 Board recognition

Two related capabilities share one vision pipeline.

**Camera play on a physical board.** A camera watches a real board and the system recognises each move.

- **Square classification** is performed by a small neural network (about 0.7 MB ONNX) running on-device with ONNX Runtime Web. The network was trained on the public *chesscog* dataset plus synthetic renders at low viewing angles.
- **Geometry:** the board is found automatically (corner detection with grid-fit validation) or calibrated by clicking four corners. Overhead and angled cameras are supported.
- **Move tracking** treats the board as a stream. Each frame is scored against a set of hypotheses (the known game line, the user's own legal moves, a stale position). Evidence is averaged over several frames, and a move is accepted only when it clearly beats every alternative.
- **Output:** the detected move is sent immediately and spoken aloud. A spoken warning is raised only when at least two squares persistently disagree with the game.

**Image reader.** *Load Position* converts a **screenshot or a book diagram** to a position: paste, drag and drop, file picker, or screen snip. Board orientation is determined from the coordinate labels where present.

### 4.9 Live Lichess play

<img src="docs/screenshots/lichess-play.jpg" alt="Play on Lichess" width="100%">

Connect a Lichess account once and play **real casual or rated games** from inside the application, with a choice of time controls. Games are saved with `[%clk]` data and reviewed automatically. The **fair-play lock** (see [Privacy and fair play](#privacy-and-fair-play)) is enforced in the Rust layer. The camera pipeline above can drive this mode so a physical board plays online.

### 4.10 ChessFritz Vision (browser extension)

A companion **Chromium (Manifest V3) extension** applies the same vision pipeline to the open web.

- **Snapshot** mode for a single position and **Live** mode for videos and games in progress; arrows are drawn directly on the page.
- **Stockfish 19 (WebAssembly) and Maia run entirely in the browser.** No desktop companion is required.
- One-click *Open in Lichess* and *Open in Chess.com*.
- **Read aloud** mode for eyes-closed puzzle practice, using an offline speech recogniser; the spoken answer is checked by Stockfish.
- Engine help is blocked on live human games.

### 4.11 Engine Arena

<img src="docs/screenshots/arena-live.png" alt="Engine Arena live match" width="100%">

Any UCI engines can play **matches and tournaments** on a real clock: round robin, knockout and fixed schedules, several boards at once, resume after interruption, PGN output and standings. A test-set and benchmark mode supports repeatable comparisons.

<img src="docs/screenshots/arena-tournament.png" alt="Tournament standings" width="100%">

### 4.12 Databases and studies

<img src="docs/screenshots/databases.png" alt="Database Manager" width="100%">

- **Database Manager:** open, search, copy and export collections; `.cfdb` files; a native importer built for large databases.
<img src="docs/screenshots/engine-votes.png" alt="Study workspace with engine votes" width="100%">

- **Studies:** chapters, comments, arrows, interactive lessons, multi-engine votes, tactic walk-throughs, autoplay, clocks and a database tab. Notes float on the board and each move can carry one mark badge. Lichess studies can be imported by link.

<img src="docs/screenshots/studies.png" alt="Studies" width="100%">

### 4.13 Players and statistics

Enter a Chess.com or Lichess username and ChessFritz downloads the public games, analyses them on your computer and builds a report. The screenshots below are from a real account analysed in the application.

<img src="docs/screenshots/stats-overview.jpg" alt="Players and statistics: ratings per time control, Brilliant moves, blunders, move quality counts, overview" width="100%">

- **Your Stats:** ratings per time control with their trend, **Brilliant moves** and **blunders** (each opens the list of positions), and move-quality counts per game (Great, Inaccuracy, Mistake, Blunder, Miss).
- **Overview:** games analysed, score, Game Review accuracy, rating change over the period, and a win/draw/loss bar.
- **Six part ratings** with a trend arrow: Openings, Tactics, Endgames, Advantage capitalisation, Resourcefulness and Time management. Each states how it was worked out. A **Strengths** and a **To work on** list follow from them.

<img src="docs/screenshots/stats-part-ratings.jpg" alt="Part ratings and strengths" width="100%">

- **Report sections:** Overview, Results, Openings, Tactics, Heatmap, Moves, Time, Calendar, Endgames, Advantage, Key positions, Train and Games.
- **Openings:** your best and weakest openings, how long you stay in book, your average win chance after move 12, and per-opening score, accuracy and first-error move, with the games behind each row.

<img src="docs/screenshots/stats-openings.jpg" alt="Openings report" width="100%">

- **Tactics:** how often you find mates (mate in 2, 3, 4, 5+, back-rank), forks by piece and other tactics, against how often you miss them.

<img src="docs/screenshots/stats-tactics.jpg" alt="Tactics report" width="100%">

- **Filters:** by time control (Bullet, Blitz, Rapid, Correspondence), colour, and period (all time, last year, 90 days, 30 days).
- **Compare** players side by side, **Puzzle practice** results, and an analysis speed setting (Turbo, Fast, Precise) with a choice of the newest 100, 250, 500 or all games.
- The **Prep** workspace combines a per-player explorer, games list and an engine evaluation column.

<img src="docs/screenshots/home.png" alt="Home and tabbed workspace" width="100%">

The workspace is **tabbed** (several studies, databases and tools open at once) and has a command palette (`Ctrl+K`). Layouts were verified from small windows up to 1920x1080 at 100 to 150 percent display scaling.

---

## Evaluation

Figures below come from the project's own benchmark harnesses. They are **development measurements, not independent benchmarks**, and several are on synthetic data, as noted.

| Subsystem | Measurement | Result |
|---|---|---|
| Board finding | 120 held-out *chesscog* test renders | Board found in **97.5%**; corners within 3 px in **94%** (median error **0.75 px**) |
| Camera calibration (synthetic sweep) | Angled and overhead synthetic views | **96.9%** found, **0** wrong, **0** false positives after corner refinement |
| Orientation from coordinate labels | Real board screenshots, held out | **76 / 76** orientations exact |
| Move-tracking latency | Benchmark against the earlier tracker | Reduced from about **990 ms** to about **500 ms**, with 0 false warnings in the benchmark |
| Live Brilliant check | Timing driver | Reduced from about **102 s** to about **37 s** |
| End-to-end camera play | Automated driver on the packaged app | **38 / 38** checks pass |
| Load Position | Automated driver on the packaged app | **25 / 25** checks pass |

Accuracy of the camera pipeline on real-world boards has so far been verified mainly on synthetic and public data. Treat camera play as **beta**.

**Agreement with Chess.com labels.** *Brilliant*, *Great* and *Miss* almost always match. *Inaccuracy*, *Mistake* and *Blunder* usually match, but Chess.com uses its own engine, so some moves are legitimately labelled differently.

## Reproducibility and testing

- Unit and integration tests cover review labelling, tactic detection, book courses, tracking, vision geometry and storage.
- Real-engine regression tests run against the bundled Stockfish.
- Packaged-application drivers exercise the installed executable end to end (navigation latency, camera, load position, arena, studies).
- Tactic detectors are scored against the Lichess puzzle database; label rules were tuned against labelled game samples with held-out games kept separate.
- Releases ship with a published **SHA-256** checksum so you can verify the download.

## Privacy and fair play

- **Offline-first.** No account, no telemetry and no upload of your games. Optional network use is limited to Lichess features you connect yourself.
- **Local data.** Everything is stored in a local SQLite database in the application's data folder.
- **Fair-play lock.** While a live game is in progress, the native layer **refuses** engine analysis, hints, coach, Maia, opening explorer, tablebase and book queries. This is enforced in Rust, not only hidden in the interface. The browser extension applies the same rule to live games against humans.

## Known limitations

- Accuracy is *ChessFritz Accuracy* (the Lichess formula), not Chess.com's CAPS2.
- No performance rating is shown, because no calibrated model exists.
- Camera play is **beta**; it needs a fixed camera and a clear view of the board. Broadcast video with camera cuts is out of scope.
- Image reading targets **2D boards and book diagrams**; 3D boards are handled only by the camera path.
- Some bundled assets are non-commercial or GPL upstream, so this build is intended for **personal use**.
- Windows 10 or 11 (64-bit) only.

## Installation

1. Download the installer from the **[latest release](https://github.com/Warfare322-rook/ChessFritz-downloads/releases/latest)**.
2. Optionally verify it against the SHA-256 value on the release page.
3. Run it. The installer is about **1.4 GB** because it bundles Stockfish, Maia and Lc0 networks and a private WebView2 runtime. Nothing else needs to be installed.
4. Import a PGN, or start a game against Maia or Stockfish, then open **Game Review**.

## References and acknowledgements

- **Stockfish** (GPL v3), used as a separate process. <https://stockfishchess.org>
- **Lc0** and the **Maia** project: McIlroy-Young, Sen, Kleinberg and Anderson, *Aligning Superhuman AI with Human Behavior: Chess as a Model System*, KDD 2020.
- **chesscog**: Wölflein and Arandjelović, *Determining Chess Game State From an Image*, Journal of Imaging, 2021 (dataset used for training the square classifier).
- **Lichess** open database and puzzle database (CC0), the Lichess accuracy method, and **lichess-org/chess-openings** (CC0) for opening names and ECO codes.
- **HIARCS** opening book, **Syzygy** tablebases (optional), and the piece sets, sounds and fonts credited in the application under **Settings, Credits and licences**.

<div align="center">

If ChessFritz is useful to you, please consider **starring the repository**. It helps other players find it.

</div>
