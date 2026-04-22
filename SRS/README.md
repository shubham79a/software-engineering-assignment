# SRS — Software Requirements Specification

This folder contains **Document 1** of the three-document deliverable: the formal requirements specification for the Factory Machine Simulation Software. See `../PROJECT_OVERVIEW.md` for the bigger picture.

```
SRS/
├── README.md                              ← you are here
└── SRS_FactorySimulation_v1.2.tex         ← the SRS itself (LaTeX)
```

---

## 1. What is an SRS and why do we need one?

An **SRS** (Software Requirements Specification) is a formal document that says, in unambiguous language, **what the software must do and how well it must do it** — *before* any code is written.

There are two kinds of requirements in an SRS:

| Kind | Also called | Example |
|---|---|---|
| **Functional** | *"what"* | *"The system shall sample failure times from an exponential distribution with mean MTTF."* |
| **Non-functional** | *"how well"* | *"A simulation run of 10,000 time units with 500 machines shall complete in under 30 seconds."* |

The SRS is the contract. Every later document (design, code, test plan) must trace back to at least one requirement in the SRS, and every requirement must show up somewhere in those later documents. If something isn't in the SRS, nobody should build it; if something is in the SRS, somebody must.

> The assignment explicitly restricts our SRS to **functional and non-functional requirements only** — we don't write use-case narratives or interface specs here. Those live in the UML document.

---

## 2. How did we derive the requirements?

We read Question 9 from the assignment PDF sentence-by-sentence and extracted every statement that had the form *"the system should/shall/must …"* or that implied a constraint. Each one became a numbered functional requirement (FR-1, FR-2, …). The non-obvious design decisions we made on top — detailed in Section 5 below — became additional FRs or NFRs.

### Mapping from problem statement to requirement categories

| Question-9 sentence (paraphrased) | Requirement category in our SRS |
|---|---|
| "Machines belong to different categories (lathe, drilling, …)" | FR-1.1 / FR-1.2 — machine category configuration |
| "Each category fails uniformly, failure profile given by MTTF" | FR-1.3 — exponential inter-failure times |
| "Adjusters repair machines; may be expert in multiple categories" | FR-2.1 / FR-2.2 / FR-2.3 — adjuster config & qualifications |
| "Service Manager maintains a single queue that contains either machines or adjusters — never both" | FR-6.1 — unified-queue invariant |
| "Goal: see how machine / adjuster utilisation depend on machine count, adjuster count, MTTF" | FR-3.3 / FR-3.4 — parameter-sweep feature; FR-8.1 / FR-8.2 — utilisation metrics |
| "Software will be used by different factories to find the optimum number of adjusters" | FR-9.4 — sweep summary charts |

---

## 3. Structure of our SRS (v1.2)

```
§1  Introduction                  (purpose, scope, glossary)
§2  Overall Description           (product perspective, users, constraints)
§3  Specific Functional Requirements
    ├── 3.1  Input / Configuration (FR-1, FR-2, FR-3)
    ├── 3.2  Simulation Engine     (FR-4, FR-5, FR-6, FR-7)
    ├── 3.3  Output / Reporting    (FR-8, FR-9)
    └── 3.4  User Interface        (FR-10)
§4  Non-Functional Requirements
    (Performance, Usability, Reliability, Maintainability, Portability, Security)
§5  Appendix
    ├── A  Worked verification scenario (for testing)
    ├── B  CSV export schema
    ├── C  Traceability matrix
    └── D  Revision history
```

The document is **22 pages** in the compiled PDF.

---

## 4. Load-bearing design decisions in the SRS

These are the decisions that don't come directly from the problem statement but are necessary to make the system buildable. Be ready to defend each one in the presentation.

### 4.1 Exponential distribution for failures and repairs

> *"The system shall use the MTTF value as the mean of an exponential distribution to sample inter-failure times."* — FR-1.3

The problem statement only says "failure profile is given by MTTF". We pinned this down to an **exponential distribution with mean MTTF**.

- Exponential is the standard distribution for memoryless failure processes in reliability engineering.
- It means a machine that has been running for 20 hours is no more "due to fail" than a freshly repaired one — consistent with most industrial machinery and with standard queueing theory.
- Using exponential for both failure and repair times lets us compare our simulation output against the **finite-source machine-repair queueing model** (Appendix A) as a correctness check.

### 4.2 The "unified queue" invariant

> *"The Service Manager maintains two FIFO queues … The Service Manager shall, on every state change, assign every eligible (adjuster, machine) pair before returning control to the event loop; idle–idle pairings are forbidden."* — FR-6.1

The problem statement says "at any given time, one of the two queues will be empty". That's only true if every adjuster is qualified for every machine — the fully-interchangeable case. Once we add expertise constraints (adjusters qualified only on certain categories), both queues **can** be non-empty simultaneously (a lathe machine waiting, but only a drilling-qualified adjuster free).

We resolved this by:

- Keeping two named queues (machine-waiting and idle-adjuster),
- Strengthening the invariant to: *"no eligible pair is ever left idle"* (if adjuster A is qualified for category C, and a machine of category C is waiting, they must be matched immediately).

This is the single most important design decision in the SRS, because it's the rule the Service Manager follows.

### 4.3 Parameter-sweep support

> *"The system shall support parameter-sweep configuration … the user shall be able to designate one or more parameters as swept."* — FR-3.3

The problem statement's stated goal is: "different factories will use this software to determine the optimum number of adjusters". One run of the simulation doesn't answer that question — you need many runs with different adjuster counts. So we added a **batch parameter-sweep feature** that runs the Cartesian product of configured values automatically. Without it, the software doesn't actually solve the business problem.

### 4.4 Discrete-event simulation (DES) with deterministic tie-breaking

> *"The simulation engine shall implement a discrete-event simulation architecture with a continuous floating-point simulated clock. … When two or more events share an identical timestamp, they shall be processed in FIFO order of insertion into the event calendar, and within a single simulated instant all failure events are processed before any repair-completion events."* — FR-4.1 / FR-4.2

Why DES and not a fixed-time-step loop? Because machine failures happen at continuous random times — you'd either miss events (coarse time-step) or waste effort (fine time-step). DES advances the clock directly to each event's timestamp.

The tie-breaking rule (failures before repairs at the same instant) is there so that results are **deterministic for a given seed**. Without it, two legitimate but different orderings would produce different outputs and we couldn't reproduce a run from a seed.

### 4.5 Three machine states, not two

> *"The system shall track the state of each individual machine: operational, failed-waiting (failed and awaiting an adjuster), or under-repair …"* — FR-5.3

A simpler design would have two states ("up" and "down"). We split "down" into "waiting for repair" and "being repaired" because:

- Only the *operational* time counts as uptime in the utilisation formula (FR-8.1).
- The SA/SD and UML documents refer to these three states explicitly — having them in the SRS makes the traceability clean.

---

## 5. The revision history tells a story

The revision table at the end of the SRS shows how the document evolved:

- **v0.1** — first rough draft while reading the problem statement.
- **v1.0** — complete draft, internal review.
- **v1.1** — pinned distributions to exponential; fixed the queue-expertise contradiction; added Pause/Stop GUI requirements; specified DES clock; defined CSV schema; added verification scenario and glossary; improved traceability.
- **v1.2** — rewrote FR-6.1 invariant; added parameter-sweep (FR-3.3 / 3.4); split machine state into three (FR-5.3); added deterministic event tie-breaking (FR-4.2); clarified MTTR is a property of the category; corrected the analytical reference model to the finite-source machine-repair model with re-derived figures (89.3% / 26.8%).

If the professor asks *"what did you change and why"*, this section has the answer.

---

## 6. How to read / present the document

A good presentation order is:

1. **Cover page** — who did what.
2. **Section 1 (Introduction)** — briefly read the scope and glossary.
3. **Section 3.2 (Simulation Engine)** — the heart of the document. Walk through FR-4.2 (DES tie-breaking), FR-5.1 / 5.3 (initial state + three machine states), FR-6.1 (queue invariant), FR-7.1 (repair duration sampling).
4. **Appendix A (Worked verification scenario)** — shows we thought about correctness testing, not just behaviour. We predict 89.3% / 26.8% utilisation for the baseline scenario using a finite-source queueing model, and NFR-R5 requires the simulation to match within ±1.5%.
5. **Appendix C (Traceability matrix)** — confirms every requirement ID has a target module in the design.

---

## 7. Compiling this document

It's a pure LaTeX file with standard packages (no TikZ, no external images):

```bash
cd SRS
pdflatex SRS_FactorySimulation_v1.2.tex
pdflatex SRS_FactorySimulation_v1.2.tex     # second pass for ToC / refs
```

On Overleaf: upload this folder, set main document to `SRS_FactorySimulation_v1.2.tex`, click Recompile. No image uploads needed.
