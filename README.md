# Metaflow Jupyter Native POC

> A proof-of-concept repository exploring **Jupyter-native Metaflow authoring** with multi-cell step composition, inline DAG preview, and in-notebook execution.

This repository was created as a **technical feasibility prototype** for a Jupyter-first Metaflow workflow.
The focus is to preserve the **natural notebook experience for data scientists** while still compiling notebook cells into **deterministic Metaflow DAG semantics**.

The POC specifically validates the hardest workflow challenge:

> allowing users to define a single logical Metaflow step across multiple notebook cells without breaking flow structure, reproducibility, or artifact lineage.

---

##  Why this POC exists

Current notebook workflows force users into restrictive single-cell definitions or require moving too early into Python scripts.

This POC explores a better workflow where users can:

* define steps naturally in Jupyter
* continue the same step across multiple cells
* preview the DAG before execution
* run the compiled flow directly from the notebook
* preserve static graph semantics required by Metaflow

---

##  Features demonstrated

* **Notebook-native step magics**
* **Multi-cell step append semantics**
* **Deterministic step fragment ordering**
* **Inline DAG preview support**
* **Widget-based flow visualization**
* **Compiler-backed notebook → flow assembly**
* **End-to-end ML pipeline execution demo**

---

##  Core workflow

### Define a step

```python
%%step start
self.data = load_data()
self.next(self.preprocess)
```

### Extend the same step in another cell

```python
%%mf_step_append preprocess
self.cleaned = clean(self.data)
```

### Preview DAG

```python
%show_dag
```

### Run flow

```python
%run_flow
```

---

##  High-level architecture

The prototype follows a **compiler-backed design**.

```text
Notebook Cells
   ↓
Cell Fragment Registry
   ↓
Step Fragment Aggregation
   ↓
Dependency + DAG Extraction
   ↓
Flow Materialization
   ↓
Notebook Execution / Widget Preview
```

This architecture ensures notebook flexibility while keeping Metaflow’s static execution model intact.

---

##  What this validates

This repository validates the feasibility of:

* notebook-native flow authoring
* multi-cell step continuation
* deterministic DAG extraction
* safe flow compilation from notebook cells
* interactive DAG preview UX
* compiler-backed error surface design direction

---

##  Current scope

This is a **POC and not production-ready**.

Future work includes:

* partial cell re-execution semantics
* stale fragment invalidation
* artifact dependency validation
* foreach and branching support
* parameters and cards
* source-mapped compiler diagnostics
* upstream integration with existing DAG modules

---

##  Intended use

This repository is linked as **prototype work for the Metaflow Jupyter-native proposal**.
It demonstrates early exploration of the design space and validates the architectural direction before upstream implementation.

---
