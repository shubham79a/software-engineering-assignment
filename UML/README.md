# UML — Unified Modelling Language Diagrams

This folder contains **Document 3** of the three-document deliverable: the UML view of the Factory Machine Simulation Software. Where the SRS (Document 1) says *what* the system does and the SA/SD (Document 2) decomposes it into processes and modules, the UML document models it as **interacting objects**. See `../PROJECT_OVERVIEW.md` for the bigger picture.

```
UML/
├── README.md                              ← you are here
├── UML_FactorySimulation_v2.0.tex         ← the UML document (LaTeX)
├── puml/                                  ← 8 PlantUML sources (one per diagram)
│   ├── usecase.puml           → images/usecase.png
│   ├── class.puml             → images/class.png
│   ├── sequence_A.puml        → images/sequence_A.png
│   ├── sequence_B.puml        → images/sequence_B.png
│   ├── sequence_C.puml        → images/sequence_C.png
│   ├── state_machine.puml     → images/state_machine.png
│   ├── state_adjuster.puml    → images/state_adjuster.png
│   └── state_controller.puml  → images/state_controller.png
└── images/                                ← 8 rendered PNGs embedded by the LaTeX
```

---

## 1. What is UML and why do we need it?

**UML** (Unified Modelling Language) is the industry-standard way of drawing the design of an object-oriented system. It's not a single diagram — it's a family of about a dozen, each focusing on a different aspect of the system. The four we use (required by the assignment) are:

| Diagram kind | Aspect of the system it shows | What question it answers |
|---|---|---|
| **Use Case**  | User-observable behaviour | *"What can the user do with this software?"* |
| **Class**     | Static structure (objects, attributes, relationships) | *"What are the pieces, and how are they connected?"* |
| **Sequence**  | Dynamic behaviour (messages between objects over time) | *"Who calls what, and in what order, for a given scenario?"* |
| **State-chart**| Lifecycle of a single object | *"What states can an object be in, and what causes transitions?"* |

No single diagram captures the whole system. Together, they do.

Where SA/SD thinks in terms of "processes and data stores", UML thinks in terms of "objects and messages". Same system, different language.

---

## 2. The eight diagrams in this folder

### 2.1 Use Case Diagram (`usecase.png`)

Shows the **Factory Manager** as the only actor, with seven main use cases they can perform (Configure Simulation, Run Single Simulation, Run Parameter Sweep, Pause/Resume, Stop Simulation, View Report, Export CSV) and four supporting ones related via `«include»` (e.g., "Configure" includes "Validate Configuration") or `«extend»` (e.g., "Export CSV" optionally extends "View Report").

It's the answer to *"what can I do with this software?"* at a glance.

### 2.2 Class Diagram (`class.png`)

The static picture of the code. Twelve classes, organised into three logical layers:

| Layer | Classes |
|---|---|
| **UI / Controller** | `SimulationController` |
| **Simulation Core** | `Simulator`, `EventCalendar`, `Event` (abstract), `FailureEvent`, `RepairCompletionEvent`, `ExponentialSampler`, `ServiceManager` |
| **Domain** | `Configuration`, `MachineCategory`, `Machine`, `Adjuster`, `MetricsCollector`, `Reporter` |

Relationships are shown with:

- **Filled-diamond arrows** for *composition* (the part's lifetime is controlled by the whole — e.g., `SimulationController` composes `Simulator`).
- **Open-diamond arrows** for *aggregation* (weaker "has-a" — e.g., `EventCalendar` aggregates `Event` objects).
- **Open-triangle arrows** for *inheritance* (e.g., `FailureEvent` inherits from `Event`).
- **Plain arrows with labels** for *associations* (e.g., a `Machine` "is of" one `MachineCategory`).
- **Dashed arrows** for *dependencies* (e.g., `SimulationController` "uses" `Configuration`).

Multiplicities (`1`, `1..*`, `0..*`) on each end of an association say how many instances can participate.

This is the document a new developer joining the team would read first.

### 2.3 Sequence Diagrams — three scenarios

Instead of trying to draw a single sequence diagram covering every possible interaction (unreadable), we picked **three representative scenarios** that together exercise every state transition in the system.

| Scenario | What happens | Why it matters |
|---|---|---|
| **A — Failure + qualified idle adjuster available** | A machine fails; a qualified adjuster happens to be idle; immediate assignment, no queuing. | The "happy path". Proves FR-6.2 (immediate pairing) + FR-7.1 (repair scheduling). |
| **B — Failure + no qualified adjuster idle** | A machine fails; no free adjuster can repair it; the machine goes into the waiting queue. | Proves FR-6.3 (enqueue). Triggers the "null" return from the Service Manager. |
| **C — Repair completion chains into next waiting machine** | An adjuster finishes a repair; a waiting machine matches their skills; they pick it up immediately without going idle. | Proves FR-5.4, FR-6.4, FR-7.2, FR-7.3 together. The released adjuster is never observed in the idle queue. |

Each sequence diagram shows vertical **lifelines** (one per object), horizontal arrows between them for **messages** (method calls), dashed arrows for **returns**, and "activation boxes" showing when an object is executing.

### 2.4 State-chart Diagrams — three lifecycles

| State-chart | States | Transitions driven by |
|---|---|---|
| **Machine** (`state_machine.png`) | `operational` → `failed-waiting` → `under-repair` → `operational` | Failure events and assignment events |
| **Adjuster** (`state_adjuster.png`) | `idle` ↔ `busy` | Assignment (with `[canRepair(m)]` guard) and RepairComplete |
| **SimulationController** (`state_controller.png`) | `Idle` → `Configured` → `Running` ↔ `Paused` → `Done` → (back to `Idle` or `[*]`) | User actions: `configure`, `start`, `pause`, `resume`, `stop`, `reset` |

The state-charts are the object's **life story** — what stages it can be in, what triggers each transition, and what side-effects (actions) happen on a transition.

---

## 3. How the four diagram kinds fit together

Think of it as four different photos of the same elephant:

```
                     Factory Manager's perspective:
                          USE CASE DIAGRAM
                          (what CAN I do?)
                                 │
                                 ▼
    ┌────────────────────────────────────────────────────┐
    │          CLASS DIAGRAM (what objects exist?)       │
    │  SimulationController, Simulator, Machine, …       │
    └─────────┬──────────────────────────┬───────────────┘
              │                          │
              ▼                          ▼
    SEQUENCE DIAGRAMS            STATE-CHART DIAGRAMS
 (how do objects talk to       (how does each object
  each other in scenario X?)    change over its lifetime?)
```

- The **class diagram** is the "cast of characters".
- **Sequence diagrams** show those characters acting out a scene.
- **State-charts** show what each character's own life looks like independently.
- **Use cases** are the script outline — what scenes the user will see.

They're all consistent: every class in the class diagram appears as a lifeline in at least one sequence diagram, and the Machine / Adjuster / SimulationController states in the sequence diagrams match what the state-charts allow.

---

## 4. How is the document structured? (LaTeX sections)

```
§1  Introduction        (purpose, toolchain note)
§2  Use Case Diagram    (+ actor list, use-case summary table)
§3  Class Diagram       (+ key-relationships commentary)
§4  Sequence Diagrams   (Scenario A, Scenario B, Scenario C)
§5  State-Chart Diagrams (Machine, Adjuster, SimulationController)
§6  Traceability         (UML artefact → SRS FR)
§7  Revision History
```

The compiled PDF is ~15 pages (the diagrams make it visual).

---

## 5. Key decisions in this document

### 5.1 PlantUML, not hand-drawn TikZ (v1.0 → v1.1 → v2.0)

Our first and second attempts drew all the UML diagrams in raw TikZ inside the LaTeX source. The diagrams kept collapsing — classes overlapped, sequence messages tangled, use-case ellipses crowded each other. UML diagrams are genuinely hard to hand-lay-out as the class count grows.

We switched to **PlantUML** for v2.0. Advantages:

- **Automatic layout** — the tool places nodes and routes edges for you.
- **Plain-text source** — every diagram is 30–80 lines of easily-edited text.
- **Industry-standard** — PlantUML is widely used in real development teams.

The `.puml` sources are kept in `puml/` so the diagrams can be regenerated or tweaked without any LaTeX knowledge.

### 5.2 Three sequence diagrams, not one

A single "master" sequence diagram covering every possible flow is unreadable at this scale. We split by **scenario**, picking three representative cases that together exercise every state transition and every FR-6 assignment rule. This is the standard UML practice — you draw a sequence diagram per use-case scenario, not per system.

### 5.3 Three state-charts

Each state-chart covers *one* kind of object. The **Machine** chart is the most nuanced (three states, cyclic), the **Adjuster** chart is the simplest (two states), and the **SimulationController** chart is the most user-facing (it's the GUI's lifecycle).

### 5.4 The `«include»` / `«extend»` relationships in the use-case diagram

These are UML's way of saying "this use case uses another one" (`«include»`) or "this use case optionally extends another" (`«extend»`). Examples:

- *Run Single Simulation* `«include»` *Show Progress Indicator* — whenever you run a simulation, progress is always shown, so it's a dependency.
- *Export Report to CSV* `«extend»` *View Utilisation Report* — you don't have to export, but if you do, you must be viewing the report first.

---

## 6. How to present the UML

A good presentation order:

1. **Use Case Diagram** — "here's what the user can do with the software."
2. **Class Diagram** — "here are the objects we built. The three coloured layers show the separation of concerns."
3. **Walk through one sequence diagram** (Scenario C is the most illustrative — it involves six participants and covers both a repair completion and a chained new assignment). Explain how the sequence corresponds to a state transition on the Machine state-chart.
4. **Show the Machine state-chart** — "this is what a single Machine object's life looks like."
5. **Show the Adjuster and Controller state-charts briefly.**
6. **Show the traceability matrix** — "every UML artefact traces back to a specific SRS requirement."

---

## 7. Rendering the diagrams

### Option 1 — online editor

1. Open <https://www.plantuml.com/plantuml>
2. Paste the contents of one `.puml` file (each file has **exactly one** `@startuml` block, so no multi-page confusion)
3. Right-click the rendered image → **Save image as…** → save into `images/` with the exact filename shown in the tree at the top of this file
4. Repeat for the other seven

> **Watch out:** the online editor has URL-based autosave, so refreshing the page sometimes reloads the previous diagram. If a re-render seems stuck, **open a new incognito window** and paste fresh.

### Option 2 — local `plantuml.jar`

```bash
# One-time setup (Java 8+)
curl -L -o plantuml.jar \
  https://github.com/plantuml/plantuml/releases/latest/download/plantuml.jar

# Render all eight:
cd UML
java -jar plantuml.jar -tpng -o ../images puml/*.puml
```

Writes all 8 PNGs into `UML/images/` with correct filenames.

### Option 3 — VS Code extension

`jebbs.plantuml`. `Alt+D` previews, `Ctrl+Shift+P → PlantUML: Export Current Diagram` saves.

---

## 8. Compiling the LaTeX

After the 8 PNGs are in `images/`:

```bash
cd UML
pdflatex UML_FactorySimulation_v2.0.tex
pdflatex UML_FactorySimulation_v2.0.tex   # second pass for ToC / refs
```

The `\graphicspath{{images/}}` line in the preamble means `\includegraphics{usecase.png}` resolves to `images/usecase.png` automatically.

On Overleaf: upload this folder (including `images/`), set this file as main document, click Recompile.

---

## 9. Version note

`UML_FactorySimulation_v1.0.tex` and `UML_FactorySimulation_v1.1.tex` are kept for reference only — both were hand-drawn-TikZ attempts that we replaced. The **v2.0** file is the one to compile.
