# SA/SD — Structured Analysis & Structured Design

This folder contains **Document 2** of the three-document deliverable: the structured-analysis and structured-design view of the Factory Machine Simulation Software. It takes the requirements from the SRS (Document 1) and decomposes the system into processes, data stores, and modules. See `../PROJECT_OVERVIEW.md` for the bigger picture.

```
SA_SD/
├── README.md                              ← you are here
├── SA_SD_FactorySimulation_v2.0.tex       ← the SA/SD document (LaTeX)
├── puml/                                  ← PlantUML source for the diagrams
│   ├── context.puml                         → images/context.png
│   ├── level1.puml                          → images/level1.png
│   ├── level2.puml                          → images/level2.png
│   └── structchart.puml                     → images/structchart.png
└── images/                                ← 4 rendered PNGs embedded by the LaTeX
```

---

## 1. What is Structured Analysis / Structured Design?

**Structured Analysis (SA)** and **Structured Design (SD)** are the classical, pre-OO way of modelling software. They were developed in the 1970s–80s (DeMarco, Yourdon, Constantine) and are still taught because they force you to think clearly about data flow and modular decomposition before you worry about classes and inheritance.

The two halves:

- **Structured Analysis** produces **Data-Flow Diagrams (DFDs)** — a picture of the data moving through the system, with processes that transform it and data stores that hold it.
- **Structured Design** produces a **Structure Chart** — a top-down tree of modules (functions) that shows who calls whom, and what data is passed between them.

Together they answer: *"What does the system do with its data, and how is the work split across modules?"*

The assignment explicitly asks for both. They're complementary: the DFDs tell us **what** processes need to exist; the structure chart tells us **how** those processes are organised as callable modules.

---

## 2. The four diagrams in this folder

| # | Diagram | What it shows | File |
|---|---|---|---|
| 1 | **Context Diagram** (Level-0 DFD) | The system as a single bubble, and what data crosses its boundary. | `images/context.png` |
| 2 | **Level-1 DFD** | The first decomposition — five major processes and five data stores. | `images/level1.png` |
| 3 | **Level-2 DFD** | A further decomposition of Process 2.0 (*Run Simulation*) — the heart of the system. | `images/level2.png` |
| 4 | **Structure Chart** | The module hierarchy, derived from the Level-1 DFD by transform analysis. | `images/structchart.png` |

### 2.1 Context Diagram (Level 0)

The simplest view. One bubble for the whole system, one rectangle for the only external entity (**Factory Manager**), and the labelled data flows crossing the boundary:

- **Inbound:** `Configuration`, `ControlCommand` (Start / Pause / Stop / Export)
- **Outbound:** `SimulationReport`, `ProgressUpdate`, `ConfigWarning`

Purpose: draws a line around "the system". Nothing outside that line is our problem. Nothing inside that line should need anything not pictured.

### 2.2 Level-1 DFD

The system bubble explodes into **five cooperating processes** and **five data stores** (D1–D5):

| Process | Role |
|---|---|
| **1.0 Validate & Store Config** | Reads the user's configuration from the GUI, validates it, writes it to **D1 Configuration**. Detects "stranded" machine categories (no qualified adjuster) and warns the user. |
| **2.0 Run Simulation** | The core DES engine — advances the simulated clock, fires events, updates machine and adjuster states. Exploded in the Level-2 DFD. |
| **3.0 Manage Service Queues** | The Service Manager. Decides whom to pair with whom when a machine fails or an adjuster is released. Updates **D4 Waiting Queues**. |
| **4.0 Collect Metrics** | Listens to state transitions and accumulates per-entity operational time and busy time in **D5 Metrics Log**. |
| **5.0 Generate Report** | At end of run, reads D5 and produces the on-screen report and CSV export. |

Each data flow arrow is labelled with the name of the data it carries; the names are defined precisely in the **Data Dictionary** (§2.4 of the LaTeX doc) using structured notation (`=`, `+`, `[|]`, `{}`, `()`).

### 2.3 Level-2 DFD

Process 2.0 ("Run Simulation") is itself a complex DES engine, so it gets its own diagram. The five sub-processes are:

| Sub-process | Role |
|---|---|
| **2.1 Initialize State** | At `t=0`, mark every machine operational, every adjuster idle, schedule first failure for every machine. |
| **2.2 Dispatch Next Event** | Main event loop — pop earliest event from the calendar, advance clock, route to 2.3 or 2.4. |
| **2.3 Handle Failure** | On a machine failure: mark the machine as failed-waiting, notify the Service Manager. |
| **2.4 Handle Repair Completion** | On repair done: mark the machine operational, sample its next failure time, release the adjuster. |
| **2.5 Sample Exp(μ)** | Utility that draws an exponentially-distributed time — used for both new failures (mean = MTTF) and new repair durations (mean = MTTR). |

Processes 3.0 (Service Manager) and 4.0 (Metrics Collector) appear in this diagram as upstream/downstream boxes (shaded yellow) — they're not exploded here because they're already atomic at Level 1.

### 2.4 Structure Chart

This is the **design** half of SA/SD. We take the Level-1 DFD and derive a module hierarchy using **transform analysis**: identify the afferent flow (input side), the central transform (the main computation), and the efferent flow (output side), then make each a child of a root coordinator.

Result:

```
                     SimulationController
                    /         |          \
        GetUserInput      RunSimulation    PresentResults
          /    \          /    |    \          /    \
    ReadCfg  Validate  Init  EventLoop  Metrics  Format  ExportCSV
                           /    |    \
                      PopEvent Dispatch Sample
                                /    \
                         HandleFail  HandleRepair
                               \      /
                             ServiceManager (shared utility)
```

- Every leaf module has **functional cohesion** (one well-defined job).
- Every call carries **data couples** (simple parameters) — no global state passed implicitly.
- Only one **flag couple** (`StopFlag`) exists in the critical path.

The data/flag couples for every call are listed in **Table 3** (§3.2.1 of the LaTeX doc), not drawn on the chart itself, because PlantUML auto-layout doesn't support couple annotations cleanly — and putting them on the chart makes it unreadable. The table is just as precise.

---

## 3. How is this document structured? (LaTeX sections)

```
§1  Introduction              (purpose, notation legend, traceability statement)
§2  Structured Analysis
    ├── 2.1  Context Diagram
    ├── 2.2  Level-1 DFD         (+ process / data-store summary tables)
    ├── 2.3  Level-2 DFD         (+ sub-process summary table)
    └── 2.4  Data Dictionary     (formal notation)
§3  Structured Design
    ├── 3.1  Design Strategy     (transform analysis justification)
    ├── 3.2  Structure Chart     (+ data/flag couple table)
    └── 3.3  Module Specifications (In / Out / Processing for every module)
§4  Requirements Traceability    (SRS FR → DFD process → structure chart module)
§5  Revision History
```

The compiled PDF is ~18 pages.

---

## 4. Key decisions in this document

### 4.1 Why transform analysis (not transaction analysis)?

Transform analysis is used when the system has a clear input-process-output pipeline; transaction analysis is used when the system dispatches based on incoming request types. The Factory Simulation takes a **Configuration** in, transforms it via the simulation loop, and produces a **Report** out — a classic pipeline. That's why we picked transform analysis.

### 4.2 Why a *Level-2* explosion (rather than just Level 1)?

Process 2.0 on its own has a lot of internal complexity: an event loop, two kinds of events, a random-sampling utility, and interactions with two neighbours (3.0 and 4.0). Showing it all on the Level-1 DFD would overwhelm the reader. Exploding it into five sub-processes on a second page keeps each diagram under the "7 ± 2" readability threshold.

Processes 1.0, 3.0, 4.0, and 5.0 are already simple enough at Level 1 — no further explosion needed.

### 4.3 PlantUML instead of hand-drawn TikZ

Our first version (v1.0) used hand-drawn TikZ diagrams inside the LaTeX. They overlapped badly — DFDs have many crossing data flows and TikZ doesn't auto-route edges. We switched to PlantUML (v2.0), which auto-lays-out the diagrams and produces clean PNGs. The LaTeX now just `\includegraphics` the PNGs.

PlantUML doesn't ship classical DFD primitives (open-rectangle data stores), so we use a close approximation:

| DFD element     | PlantUML primitive | Colour  |
|-----------------|--------------------|---------|
| Process         | `usecase` (ellipse) | Blue   |
| Data store      | `database` (cylinder) | Green |
| External entity | `rectangle`        | Orange  |

The semantics are identical; only the glyph differs. This is called out to the reader in §1.2 of the LaTeX doc so there's no confusion.

---

## 5. How to present the SA/SD

A good presentation order:

1. **Show the Context Diagram** first — "here's the whole system in one bubble."
2. **Show the Level-1 DFD** — "now we open the bubble: five processes, five data stores, labelled flows."
3. **Walk through process 2.0 → Level-2 DFD** — "this is the heart of the system; here's what happens inside."
4. **Show the Data Dictionary** briefly — "every arrow label in the DFDs has a formal definition here."
5. **Show the Structure Chart** — "now we switch from analysis (what processes exist) to design (how we organise them as callable modules). This tree falls out of transform analysis applied to the Level-1 DFD."
6. **Walk through the Module Specifications table** — "each module gets a one-line Inputs / Outputs / Processing spec. This is enough detail for someone to start coding."
7. **Show the Traceability Matrix** — "every SRS requirement lands in at least one DFD process and one structure-chart module."

---

## 6. Rendering the diagrams

If you change a `.puml` file, you need to re-render it to a PNG before the LaTeX will pick up the change.

### Option 1 — online editor (simplest)

1. Open <https://www.plantuml.com/plantuml>
2. Paste the contents of one `.puml` file
3. Right-click the rendered image → **Save image as…** → save into `images/` with the filename shown in the tree at the top of this file
4. Repeat for the other three

Each file has exactly **one** `@startuml` block, so you'll only ever see one diagram per paste.

### Option 2 — local `plantuml.jar` (faster for batch)

```bash
# One-time setup (Java 8+)
curl -L -o plantuml.jar \
  https://github.com/plantuml/plantuml/releases/latest/download/plantuml.jar

# Render all four:
cd SA_SD
java -jar plantuml.jar -tpng -o ../images puml/*.puml
```

### Option 3 — VS Code PlantUML extension

`jebbs.plantuml`. Open a `.puml`, `Alt+D` previews, `Ctrl+Shift+P → PlantUML: Export Current Diagram` saves the PNG.

---

## 7. Compiling the LaTeX

After the 4 PNGs are in `images/`:

```bash
cd SA_SD
pdflatex SA_SD_FactorySimulation_v2.0.tex
pdflatex SA_SD_FactorySimulation_v2.0.tex   # second pass for ToC / refs
```

The `\graphicspath{{images/}}` line in the preamble means `\includegraphics{context.png}` resolves to `images/context.png` automatically.

On Overleaf: upload this folder (including `images/`), set this file as main document, click Recompile.

---

## 8. Version note

`SA_SD_FactorySimulation_v1.0.tex` is still in this folder for reference only — it's the first version with hand-drawn TikZ diagrams that we replaced. The **v2.0** file is the one to compile.
