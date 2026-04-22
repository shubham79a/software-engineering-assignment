# Factory Machine Simulation Software — Project Overview

> **Course:** Software Engineering (CS3004)
> **Institution:** Indian Institute of Information Technology Ranchi
> **Assignment source:** `SE.pdf`, Question 9
> **Team:** Kanhaiya Mandal (2023UG1037), Shubham Kumar (2023UG1001), Shivam Kumar (2023UG1062), Aditya Gautam (2023UG1019)

---

## 1. What is the assignment asking us to do?

The Software Engineering course asks each team to pick **one problem** from a list of twenty and go through the **full software-engineering lifecycle** for it — not just write code, but produce every artefact a real team would produce before and during development.

We picked **Question 9 — Factory Machine Simulation Software**.

For the problem we picked, the assignment (page 1 of `SE.pdf`) says we must submit:

1. **Software Requirements Specification (SRS)** — a formal document listing *what* the system must do (functional requirements) and *how well* it must do it (non-functional requirements).
2. **Structured Analysis / Structured Design (SA/SD)** — data-flow diagrams plus a structure chart that break the system down into processes, data stores, and modules. This is the traditional top-down design view.
3. **UML models** — use case, class, sequence, and state-chart diagrams. This is the object-oriented view of the same system.
4. **Java implementation** with a **Swing GUI**, plus a demonstration showing how the code traces back to the design, and the design traces back to the SRS.

> *"You are required to submit the documents for the single problem that has been assigned to you. However, you are expected to solve the entire problem set for your practice."* — assignment instructions

So every artefact must be **traceable** back to the original problem statement.

---

## 2. The Question-9 problem in plain English

> *(Paraphrased from page 6 of the assignment PDF.)*

A factory has many machines of different **categories** — lathe machines, drilling machines, turning machines, soldering machines, etc. A factory might, for example, own:

- 200 lathe machines,
- 50 turning machines,
- and so on.

Each category of machine has a **Mean Time to Failure (MTTF)**. This is the average amount of time a machine runs before it breaks down. In reliability modelling, each individual machine's "time until it breaks" is drawn randomly from an exponential distribution whose average is this MTTF value.

When a machine breaks down, it needs to be repaired by an **adjuster** (a technician). Each factory employs a certain number of adjusters. Crucially:

- Different adjusters are qualified to repair different categories of machines — some might only know how to fix lathes, others might be qualified on both drilling and soldering, and so on.
- A single **Service Manager** coordinates the repair jobs.

The Service Manager keeps a queue:

- If a machine breaks and there's an idle adjuster who can repair it, the adjuster starts working on the machine immediately.
- If a machine breaks and no qualified adjuster is free, the machine waits in the queue.
- If an adjuster finishes a repair and there's a machine they can fix waiting in the queue, they pick it up immediately.
- If an adjuster finishes a repair and no waiting machine matches their skill set, they go into an "idle adjusters" queue.

### What the factory wants to know

The factory is making a staffing decision. Specifically:

- **Machine utilisation** — what percentage of time is each machine actually operational (not broken, not waiting for repair)?
- **Adjuster utilisation** — what percentage of time is each adjuster busy doing repairs (as opposed to sitting idle)?

These numbers depend on how many machines there are, how many adjusters are employed, and the MTTF / MTTR values. The simulation software lets a factory manager experiment with different staffing levels and see how utilisation changes — so they can decide the optimum number of adjusters to employ.

### Why "simulation"?

This isn't something you solve with a formula. With many machine types and adjusters with overlapping qualifications, the queueing behaviour is too complicated for a closed-form answer. So instead we **simulate** the factory as time passes — using a virtual clock, virtual machines, virtual adjusters — and measure the utilisation percentages after a long simulated run. That's a **Discrete-Event Simulation (DES)**.

---

## 3. What did we actually build?

We went through the software-engineering lifecycle in the order the course teaches it:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Problem statement (SE.pdf Q9)                                 │
│            │                                                    │
│            ▼                                                    │
│   1.  SRS  →  formal requirements (what must be built)          │
│            │                                                    │
│            ▼                                                    │
│   2.  SA/SD  →  structured decomposition (DFDs, structure chart)│
│            │                                                    │
│            ▼                                                    │
│   3.  UML   →  object-oriented design (classes, interactions)   │
│            │                                                    │
│            ▼                                                    │
│   4.  Java + Swing implementation (not yet done)                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

Each later artefact is derived from the earlier ones, and each has a **traceability matrix** at the end that maps every element back to the SRS requirement it realises.

### Folder layout

```
Software Dev Lab/
│
├── PROJECT_OVERVIEW.md           ← you are here
│
├── SRS/                          ← Document 1: requirements
│   ├── README.md                     ↳ what's in this folder
│   └── SRS_FactorySimulation_v1.2.tex
│
├── SA_SD/                        ← Document 2: structured design
│   ├── README.md                     ↳ what's in this folder
│   ├── SA_SD_FactorySimulation_v2.0.tex
│   ├── puml/                         (PlantUML source)
│   └── images/                       (rendered PNG diagrams)
│
└── UML/                          ← Document 3: UML models
    ├── README.md                     ↳ what's in this folder
    ├── UML_FactorySimulation_v2.0.tex
    ├── puml/                         (PlantUML source)
    └── images/                       (rendered PNG diagrams)
```

Each folder has its own `README.md` that explains in detail what that particular document does, why we made the decisions we did, and how to present it to the professor.

---

## 4. Why three different documents for the same system?

The three documents say similar things in *different ways*, aimed at *different audiences*:

| Document | Perspective        | Question it answers                                     | Useful to         |
|----------|--------------------|---------------------------------------------------------|-------------------|
| **SRS**  | Behavioural        | *What must the system do?*                              | Everyone (customers, testers, developers) |
| **SA/SD**| Data-flow / modular | *How do data and control flow through the system?*      | Developers building structured/procedural code |
| **UML**  | Object-oriented    | *What are the objects, and how do they talk to each other?* | Developers building object-oriented code |

For the same system, all three must be **internally consistent** — the same machines, adjusters, and queues show up in every document, just drawn differently. The traceability matrices we include in each document prove this consistency.

---

## 5. Tooling decisions we made

| Choice | Why |
|---|---|
| **LaTeX** for the three documents | Looks professional; handles cross-references, tables, and bibliographies cleanly; Overleaf lets us collaborate online. |
| **PlantUML** for all diagrams | We initially drew diagrams by hand in TikZ (inside the LaTeX), but they came out cluttered and overlapping. PlantUML uses automatic layout algorithms and produces much cleaner diagrams with very simple text source files. We render them to PNG once, then `\includegraphics` them into the LaTeX. |
| **Java + Swing** for the GUI | Required by the assignment. Cross-platform, no install needed beyond the JRE, and the course teaches Swing. |

---

## 6. Current status of the project

| Deliverable                                  | Status |
|----------------------------------------------|--------|
| SRS                                          | ✅ Complete (v1.2 — includes all review patches) |
| SA/SD                                        | ✅ Complete (v2.0 — diagrams rendered) |
| UML                                          | ✅ Complete (v2.0 — diagrams rendered) |
| Java / Swing implementation                  | ⏳ Not yet started |
| Traceability (code → design → SRS)           | ⏳ Will be produced alongside the code |

---

## 7. How to present this to the professor

When walking the professor through the project:

1. **Start with the problem statement.** Read Question 9 from the assignment PDF aloud or paraphrase it. Point out the two quantities we need to report (machine utilisation, adjuster utilisation) and the practical decision the factory wants help with (how many adjusters to employ).
2. **Show the SRS** and point to a couple of load-bearing requirements — the exponential distribution for MTTF/MTTR, the "queue invariant" for the Service Manager, and the parameter-sweep feature.
3. **Show the SA/SD** and walk through the Level-1 DFD; show how process 2.0 ("Run Simulation") is exploded into the Level-2 DFD; show how the structure chart falls out of transform analysis.
4. **Show the UML** — the use-case diagram first, then the class diagram, then walk through one sequence diagram (Scenario A or C is most illustrative), then the state-charts. Point out how every class maps to a module in the structure chart.
5. **End with the traceability matrices** — each document's matrix proves it is internally consistent with the SRS, which in turn is derived from Question 9.

---

## 8. How to compile / open the documents

Every `.tex` file compiles on a standard LaTeX setup (pdfLaTeX + TeX Live 2023+). No special packages beyond what Overleaf ships by default. The PNG images are already rendered — LaTeX just embeds them.

On Overleaf:

1. Upload the entire `Software Dev Lab/` folder as a single project.
2. Use **Menu → Settings → Main document** to pick which of the three `.tex` files to compile, then **Recompile**.
3. The `\graphicspath{{images/}}` line in each `.tex` takes care of image paths automatically.

Detailed per-folder instructions live in each folder's `README.md`.
