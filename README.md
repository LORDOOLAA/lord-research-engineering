# lord-research-engineering

The full research lifecycle plus the skills a mechanical, electrical, civil, chemical or systems engineering project runs on: simulation governance, CAD, control and reliability.

For A project whose output is a designed or analysed system: a simulation study, a control design, a materials or structural analysis, a test-rig campaign, an engineering thesis.

This repository is self-contained: 12 field skills plus 128 lifecycle skills, all in `skills/`. It carries the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-engineering
cd lord-research-engineering
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Simulation governance: `femis` for finite-element and CAE claims across Ansys, Abaqus, Nastran, OpenFOAM and COMSOL, `comsol-multiphysics` for reviewable COMSOL workflows.
- Numerical credibility: `mesh-generation`, `convergence-study`, `simulation-validator`, `benchmark-and-mms-planner` from a materials-simulation skill set.
- Compute: `slurm-job-script-generator`, `hpc-runtime-doctor` for the cluster a simulation actually runs on.
- Hardware and CAD: `lab-hardware-cad`, `fictiv` for a part that has to be manufacturable.
- Analysis tooling: `matlab`, plus the core's `design-of-experiments`.

## Field skills in this repository (12)

| Skill | What it does |
|---|---|
| `benchmark-and-mms-planner` | Plan verification and validation campaigns for simulation codes using manufactured solutions, canonical benchmark problems, grid/time refinement,... |
| `comsol-multiphysics` | Prepare, review, run, and validate a COMSOL multiphysics simulation workflow from traceable engineering inputs, with human approval before solving.... |
| `convergence-study` | Perform spatial and temporal convergence analysis for solution verification — compute observed convergence orders from grid or timestep refinement... |
| `femis` | Practical finite element analysis (FEA / FEM) and CAE playbook for engineers and AI coding agents: material/BC alignment, defeaturing, solver field... |
| `fictiv` | Operates Fictiv (app.fictiv.com), the on-demand manufacturing platform, end to end in the user's browser. Covers uploading CAD parts, configuring... |
| `hpc-runtime-doctor` | Diagnose HPC runtime and scheduler problems for materials simulations, including MPI/OpenMP/GPU layout, modules, CUDA/Kokkos hints, scratch paths,... |
| `lab-hardware-cad` | Designs custom laboratory hardware as parametric build123d models and exports fabrication artifacts as STEP, STL, and DXF files - microfluidic chips... |
| `matlab` | Builds, reviews, migrates, and plans MATLAB or GNU Octave numerical workflows. Use for arrays, tabular/time data, tests, projects, graphics, MAT... |
| `mesh-generation` | Plan and evaluate mesh generation for numerical simulations — estimate grid resolution from physics scales (interface width, boundary layers,... |
| `network-engineering` | Use for computer network design, troubleshooting, configuration review, addressing plans, labs and topology diagrams, especially Cisco Packet Tracer,... |
| `simulation-validator` | Validate simulations across three stages — run pre-flight checks on configuration files (parameter ranges, required fields, disk space), monitor... |
| `slurm-job-script-generator` | Generate correct, copy-pasteable SLURM sbatch job scripts and sanity-check HPC resource requests — configure nodes, MPI tasks, OpenMP threads, memory... |

## What this repository does not cover

- No structural codes or standards compliance checking (Eurocode, ASME, IEC).
- No control-system design or tuning skill, and no discrete-event simulation skill.
- No reliability or fatigue-life analysis, and no test-rig instrumentation guide.

## How this pipeline changes for this field

Engineering changes the pipeline at the design and run stages. Verification and validation is a stage of its own: a mesh-independence study and a manufactured-solution check are what an experiment-audit is to an ML paper, and `femis` enforces the sign-off that a simulation claim needs before it reaches a report. The design stage fixes the idealisation (what is modelled and what is deliberately left out) rather than a metric, and the run stage is dominated by solver settings, convergence and compute budget, so `slurm-job-script-generator` and `hpc-runtime-doctor` matter more than experiment tracking. The field layer is thin: ten skills cover CAE governance, numerical credibility and CAD, but standards compliance, control design and reliability are not represented.

## Licence

MIT for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: 7 Apache-2.0, 5 MIT for the 12 field skills, and MIT or Apache-2.0 for the lifecycle skills, each recorded in `CREDITS.md` and `upstream.lock`, with `ORIGIN.md` and `LICENSE-UPSTREAM` in every vendored folder. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
