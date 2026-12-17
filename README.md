# DajeGeppetto — Ashton Tablut Engine

> **UNIBO Tablut Challenge (A.A. 2026/2027) — 3rd Place Overall**  
> *Fundamentals of Artificial Intelligence and Knowledge Representation*  
> **Authors:** Daniel Corral Durán, Luca Peratella

**DajeGeppetto** is an autonomous game-playing agent for **Ashton Tablut**, implemented in pure Java for CPU-only, offline tournament execution. It combines a lightweight board representation, multi-core alpha-beta search, a symmetry-aware opening book, and a parameterized linear evaluation function calibrated through offline self-play optimization and informed by parallel experiments with Luca's neural model.

---

## 1. The Game: Ashton Tablut

Ashton Tablut is an asymmetric $9 \times 9$ strategy game played between two unequal sides:

<p align="center">
  <img src="docs/assets/ashton_board.svg" alt="Ashton Tablut Official 9x9 Board Topology &amp; Starting Setup" width="100%"/>
</p>

* **White (Defenders — 1 King + 8 Soldiers):** Start in a central cross around the Throne (`e5`) and win by moving the King onto any of the 16 perimeter **Escape squares**.
* **Black (Attackers — 16 Soldiers):** Start inside 4 outer **Camps (Citadels)** and win by capturing the King.
* **Key Rules:**
  * Pieces slide orthogonally like chess rooks without jumping over pieces, the Throne, or forbidden camps.
  * Enemy soldiers are captured actively by flanking them on two opposite sides (against another friendly piece, the empty Throne, or a camp barrier).
  * White pieces may never enter camps; Black soldiers may move inside their starting camp, but cannot re-enter any camp after leaving it.
  * Only the King may start on the Throne (`e5`), and no piece may re-enter it once vacated. Capturing the King requires 4 surrounding Black pieces on the Throne, 3 when adjacent to it, or 2 in the open field.
  * Repeating an identical board state and turn ends the game in a draw; having no legal moves loses by stalemate.

---

## 2. System Overview & Decision Flow

On each turn, the engine receives the board state from the referee server over TCP and selects a move through a tiered pipeline:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart TD
    classDef io fill:#1e293b,stroke:#64748b,color:#f8fafc,stroke-width:1.5px
    classDef fast fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px
    classDef search fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef eval fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef decision fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px

    State["TCP Board State (JSON)"]:::io --> FastPath{"Immediate Win or\nBook Match?"}:::decision

    FastPath -- "Immediate Win / Threat" --> Cutoff["Tactical Cutoff"]:::fast
    FastPath -- "Opening Match" --> BookLookup["D4 Opening Book"]:::fast

    subgraph Core["Multi-Core Search (Lazy SMP)"]
        FastPath -- "Standard Search" --> IDS["Iterative Deepening\n(Time-Managed)"]:::search
        IDS --> SMP["Parallel Worker Pool"]:::search
        SMP <--> TT[("Shared Lock-Free\nTransposition Table")]:::search
        SMP --> MoveOrder["Move Ordering"]:::search
        MoveOrder --> PVS["Principal Variation Search\n+ Reductions & Extensions"]:::search
    end

    subgraph Leaf["Leaf Evaluation"]
        PVS --> LeafCheck{"Leaf Node?"}:::decision
        LeafCheck -- "Tactical" --> Quiescence["Quiescence Search"]:::eval
        LeafCheck -- "Quiet" --> Eval["Linear Heuristic\nEvaluation"]:::eval
        Quiescence --> Eval
    end

    Eval --> IDS
    IDS --> BestMove["Select Best Move"]:::search
    BestMove --> SendMove["Send JSON Move &\nWait Idle on Socket"]:::io
    Cutoff --> SendMove
    BookLookup --> SendMove
```

---

## 3. Architecture at a Glance

Each subsystem handles a distinct part of the decision pipeline (see the **[Technical Wiki](docs/wiki/Home.md)** for full implementation details):

* **State & Move Generation (`FastState`, `MoveGenerator`):** Represents the $9 \times 9$ board as a flat `byte[81]` array with primitive `int`-packed moves, stack-based state restoration (`UndoInfo`), and incremental 64-bit Zobrist hashing, eliminating heap allocations during search.
* **Tree Search & Tactical Safeguards (`SearchEngine`, `QuiescenceSearch`, `TacticalCutoffs`):** Combines Iterative Deepening with Principal Variation Search (PVS), Aspiration Windows, Late Move Reductions, Singular Extensions, and analytical immediate-mate/escape cutoffs. Leaf nodes with tactical captures or imminent King escapes are stabilized via Quiescence Search. An adaptive time manager terminates search safely before the per-move timeout.
* **Multi-Core Execution & Shared Memory (`ParallelSearchEngine`, `TranspositionTable`):** Runs Lazy SMP worker threads across available CPU cores sharing a lock-free, 2-slot bucket Transposition Table with XOR integrity checks. During the opponent's turn, all worker threads remain idle while the client blocks on the TCP socket.
* **Symmetry-Aware Opening Book (`OpeningBook`):** Exploits the 8-fold dihedral symmetry ($D_4$) of the square board to look up canonical early-game responses across all rotations and reflections.
* **Heuristic Evaluation (`HeuristicEvaluation`, `HeuristicWeights`):** Evaluates leaf positions using a single-pass linear combination of 24 domain-specific features (King escape corridors, encirclement and Rhombus blockades, shield cohesion, material balance, camp integrity, and draw contempt), stored in [`checkpoint_weights.json`](checkpoint_weights.json).

---

## 4. Learning Pipeline & Comparison with Luca's Neural Model

A central design question in this project was whether to evaluate positions with a **classical linear heuristic tuned via SPSA** or with **neural network evaluators** under strict CPU-only tournament constraints (no GPU, multi-core CPU budget, fixed move clock). Both paradigms were developed and compared side by side, creating a shared feedback loop between DajeGeppetto's classical search engine and **Luca's neural model** family (MLP, Hybrid CNN, MCTS, and NNUE).

```mermaid
---
config:
  flowchart:
    wrappingWidth: 600
---
flowchart LR
    classDef spsa fill:#1e3a5f,stroke:#38bdf8,color:#e0f2fe,stroke-width:1.5px
    classDef neural fill:#3b0764,stroke:#a855f7,color:#f3e8ff,stroke-width:1.5px
    classDef audit fill:#451a03,stroke:#f59e0b,color:#fef3c7,stroke-width:1.5px
    classDef engine fill:#064e3b,stroke:#10b981,color:#ecfdf5,stroke-width:1.5px

    subgraph Luca["Luca's Neural Learning Pipeline"]
        L_Data["Game Logs &\nD4 Symmetry Augmentation"]:::neural --> L_MLP["MLP / Hybrid CNN\nSupervised Warm-Start"]:::neural
        L_MLP --> L_TD["TD-lambda Self-Play\n& MCTS Evaluation"]:::neural
        L_TD --> L_Distill["NNUE Distillation &\nSearch Relabeling"]:::neural
    end

    subgraph SPSA["DajeGeppetto's SPSA Learning Pipeline"]
        S_Sim["HeadlessTournament\nPaired CRN Self-Play"]:::spsa --> S_SVD["Feature Covariance &\nSVD Orthogonality Audit"]:::audit
        S_SVD --> S_Curr["Multi-Stage Curriculum\nBlock-Coordinate SPSA"]:::spsa
        S_Curr --> S_Gate["Black Non-Regression Gate\n& Atomic Checkpoint"]:::audit
    end

    L_Distill -. "Spatial patterns, score-bounded cutoffs,\nfeature rank & search insights" .-> Final["DajeGeppetto Engine\n24-Weight Linear Eval + Deep PVS/LMR"]:::engine
    S_Gate --> Final
```

### 4.1 DajeGeppetto's Offline SPSA Learning Process
Hand-tuning 24 interdependent weights fails because changing one term (such as King distance or Throne shelter) shifts the equilibrium of every other positional rule. Instead, weights are learned jointly in RAM via **Simultaneous Perturbation Stochastic Approximation (SPSA)**:
* **Zero-Allocation In-RAM Simulation (`HeadlessTournament`):** Runs self-play matches directly in memory using `ThreadLocal` search contexts, avoiding socket and GUI overhead.
* **Common Random Numbers (CRN):** Evaluates every paired match from identical deterministic opening seeds with color alternation (White and Black), cancelling asymmetric opening noise and tracking White and Black outcomes separately.
* **SVD Collinearity Audit (`analyze_feature_covariance.py`):** Evaluates feature correlations and Singular Value Decomposition over self-play states, freezing 3 strictly collinear parameters (`blackCaptured`, `whiteCaptured`, `kingContainment`) so optimization acts cleanly on 21 orthogonal dimensions.
* **Block-Coordinate Curriculum SPSA (`train_spsa.py`, `overnight_60s_pipeline.py`):** Rather than perturbing one parameter at a time like finite differences, SPSA perturbs all active weights simultaneously in a random $\pm 1$ vector and estimates the gradient from two opposing evaluations. A multi-stage depth curriculum first tunes White tactical and positional terms (`white_focus`), then co-tunes all 21 active dimensions jointly under a Black non-regression gate before writing atomic checkpoints and injecting constants into `HeuristicWeights.java`.

### 4.2 How Luca's Neural Models Were Trained
Luca's neural model explored learned non-linear and incremental neural evaluators integrated with Negamax and experimental MCTS:
* **Supervised Pretraining (MLP & Hybrid CNN):** An MLP (`41 -> 24 -> 8 -> 1` with shared trunk and separate White/Black heads) and a Hybrid CNN (combining a `3x3` convolutional layer and learned positional bias maps with global domain features) were first trained via supervised learning on historical game states as a warm start, augmented across all 8 dihedral $D_4$ board symmetries.
* **TD($\lambda$) Reinforcement Self-Play:** Starting from supervised checkpoints, `CnnSelfPlayTrainer` refined the Hybrid CNN weights through temporal-difference self-play against baseline and evolving opponents, while also testing MCTS rollouts against Negamax.
* **NNUE Distillation & Search Relabeling:** To bridge convolutional expressiveness with fast incremental updates, the Hybrid CNN was distilled into a lightweight integer-quantized NNUE (`243 -> 64 -> 16 -> 1` over sparse `(piece, square)` inputs) updated incrementally along the search stack (`NnueSession`), and further trained via search-relabeling on server logs and fixed-depth self-play with a regression acceptance gate.

### 4.3 Architectural Differences, Final Selection & Shared Insights
Both paradigms represent distinct trade-offs under CPU-only tournament constraints (no GPU, multi-core CPU budget, fixed move clock):
* **DajeGeppetto (Selected Model — Linear Evaluation + SPSA):** Uses a single-pass 24-feature linear evaluator tuned jointly via offline SPSA, keeping per-node evaluation lightweight and dedicating the time budget to deeper alpha-beta search, pruning, and tactical quiescence.
* **Luca's Neural Model (MLP / Hybrid CNN / NNUE):** Focuses on learned non-linear and incremental representations—capturing spatial patterns via `3x3` convolutions, non-linear role heads, or quantized NNUE accumulators—trading higher evaluation complexity for learned positional generalization.

For the final competition build, **DajeGeppetto's classical SPSA-tuned engine was selected**, while directly integrating key structural and search insights gained from analyzing and testing alongside Luca's neural and MCTS models:
* **Translating Spatial Convolutions into $O(1)$ Features:** To capture local multi-piece interactions similar to CNN `3x3` filters within a linear evaluator, DajeGeppetto introduced King-defender shield cohesion, a quadratic pawn dispersion penalty (preventing isolated edge pawns from abandoning the King), camp-wall pinch traps, and empty-Throne capture anvils.
* **True 20-Exit Citadel Geometry:** Correcting naive border-distance checks so King escape rays terminate at perimeter camps (where White cannot enter), restricting escape targets strictly to the 20 valid win squares (16 escapes plus 4 corners).
* **Analytic Score-Bounded Cutoffs & Tactical Extensions:** Adopting immediate forced-win/loss detection (`TacticalCutoffs`), proactive 2-step escape forks (`SAFE_FORKS`), and singular tactical extensions in PVS to strengthen selective tactical resolution along forced lines.
* **Feature Orthogonality & Search Hygiene:** Applying rank/covariance auditing to eliminate linearly dependent features, alongside Graph History Interaction (GHI) repetition protection, on-demand lazy move selection, lockless XOR transposition verification, and root anti-hanging filtering.

---

## 5. Quickstart

### Prerequisites
* **Java 17+**
* **Python 3.10+** (for verification and offline tuning scripts)

### Build
Compile the Java sources into `bin/`:
```bash
# Linux / macOS
javac -encoding UTF-8 -cp "TablutCompetition-master/Tablut/Executables/Server.jar:TablutCompetition-master/Tablut/lib/*" -d bin src/tablut/engine/*.java

# Windows (PowerShell)
javac -encoding UTF-8 -cp "TablutCompetition-master\Tablut\Executables\Server.jar;TablutCompetition-master\Tablut\lib\*" -d bin src\tablut\engine\*.java
```

### Run in Competition Mode
```bash
# Syntax: ./runmyplayer.sh <ROLE> <TIMEOUT_SECONDS> <SERVER_IP>
./runmyplayer.sh WHITE 60 localhost
```

### Verification & Offline Tuning
```powershell
# Local verification (clean build, unit tests, protocol smoke test)
powershell -ExecutionPolicy Bypass -File scripts/verify_local.ps1
```
```bash
# Inside the Linux competition VM
./scripts/verify_vm.sh
```
```powershell
# Offline self-play SPSA weight optimization
python scripts/overnight_60s_pipeline.py --skip-server
```

For the full list of scripts, match runners, and parameters, see **[`SCRIPTS.md`](SCRIPTS.md)**.

---

## 6. Project Structure & Documentation Wiki

```
├── docs/
│   ├── assets/                   # Vector SVG diagrams
│   ├── references/               # Academic references and competition materials
│   └── wiki/                     # Full technical documentation
├── scripts/                      # Verification, match, and SPSA tuning scripts
├── src/tablut/engine/            # Core Java engine source code
├── checkpoint_weights.json       # Trained heuristic weights
├── CODEBASE_MAP.md               # Low-level symbol and architecture reference
├── SCRIPTS.md                    # Script execution runbook
└── runmyplayer.sh / .ps1         # Official competition entry points
```

### Wiki Index
1. [**Home**](docs/wiki/Home.md) — Ashton Tablut rules, tournament constraints, and system overview
2. [**State Representation & Bit Architecture**](docs/wiki/01-State-Representation-and-Bit-Architecture.md) — Board layout, move encoding, undo stack, and Zobrist hashing
3. [**Search & Pruning Algorithms**](docs/wiki/02-Search-and-Pruning-Algorithms.md) — PVS, LMR, Singular Extensions, Quiescence, and Tactical Cutoffs
4. [**Heuristics & Domain Knowledge**](docs/wiki/03-Heuristics-and-Domain-Knowledge.md) — Domain features, geometric blockades, and draw contempt
5. [**Opening Book & Dihedral Symmetry**](docs/wiki/04-Opening-Book-and-Dihedral-Symmetry.md) — $D_4$ group transformations and opening repertoire
6. [**Concurrency & Lazy SMP**](docs/wiki/05-Concurrency-and-Lazy-SMP.md) — Multi-core search and lock-free Transposition Table
7. [**Offline Tuning Pipeline (SPSA)**](docs/wiki/06-Offline-Tuning-Pipeline-SPSA.md) — Headless simulator and SPSA weight optimization
8. [**Protocol, CLI & Execution**](docs/wiki/07-Protocol-CLI-and-Execution.md) — TCP framing, time management, and CLI execution
9. [**VM Deployment & Verification Guide**](docs/wiki/08-VM-Deployment-and-Verification-Guide.md) — Competition VM setup and pre-submission checks
