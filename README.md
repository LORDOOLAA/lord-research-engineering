# lord-research-engineering

Twelve agent skills for a mechanical, electrical, civil, chemical or systems engineering project, on top of the 128-skill research pipeline: simulation governance, mesh and convergence studies, CAD, the HPC the job actually runs on, and the MATLAB around it.

It is for work whose output is a designed or analysed system: a simulation study, a control design, a materials or structural analysis, a test-rig campaign, an engineering thesis. In this field a result is only as good as its verification, so the field layer is weighted towards solution verification, benchmark comparison and provenance rather than towards more solvers.

The twelve field skills are vendored from public repositories, unchanged, with their upstream commits in `CREDITS.md`; five of them are MIT and seven Apache-2.0. The 128 lifecycle skills are the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-engineering
cd lord-research-engineering
python3 skills/capability-profile/scripts/profile.py --init        # writes capabilities.yaml
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Simulation governance: `femis` for finite-element and CAE claims across Ansys, Abaqus, Nastran, OpenFOAM and COMSOL, `comsol-multiphysics` for reviewable COMSOL workflows.
- Numerical credibility: `mesh-generation`, `convergence-study`, `simulation-validator` and `benchmark-and-mms-planner` from a materials-simulation skill set.
- Compute: `slurm-job-script-generator` and `hpc-runtime-doctor` for the cluster a simulation actually runs on.
- Hardware and CAD: `lab-hardware-cad` for parametric laboratory hardware, `fictiv` for a part that has to be manufacturable.
- Analysis tooling: `matlab`, plus the core's `design-of-experiments`.
- Networks: `network-engineering` for addressing plans, configuration review and topology diagrams.

## Field skills in this repository (12)

| Skill | What it does |
|---|---|
| `benchmark-and-mms-planner` | Plan verification and validation campaigns for simulation codes using manufactured solutions, canonical benchmark problems, grid/time refinement, uncertainty propagation, and pass/fail acceptance criteria. |
| `comsol-multiphysics` | Prepare, review, run, and validate a COMSOL multiphysics simulation workflow from traceable engineering inputs, with human approval before solving. |
| `convergence-study` | Runs a grid or timestep refinement study and reports the observed order of convergence, the Richardson error estimate and the grid convergence index. |
| `femis` | A finite-element and CAE playbook that keeps a simulation claim tied to its material data, boundary conditions, mesh convergence and verification evidence, across Ansys, Abaqus, Nastran, OpenFOAM and COMSOL. |
| `fictiv` | Operates Fictiv (app.fictiv.com), the on-demand manufacturing platform, end to end in the user's browser. |
| `hpc-runtime-doctor` | Diagnoses why an HPC job failed or crawled: MPI and OpenMP layout, module and CUDA conflicts, scratch and walltime limits, job arrays and restarts. |
| `lab-hardware-cad` | Designs laboratory hardware as parametric build123d models and exports STEP, STL and DXF files ready to fabricate. |
| `matlab` | Builds, reviews, migrates, and plans MATLAB or GNU Octave numerical workflows. |
| `mesh-generation` | Plans and evaluates a mesh for a numerical simulation, setting resolution from the physics scales and checking aspect ratio, skewness and quality thresholds. |
| `network-engineering` | Use for computer network design, troubleshooting, configuration review, addressing plans, labs and topology diagrams, especially Cisco Packet Tracer, IOS/IOS XE and ASA. |
| `simulation-validator` | Validates a simulation in three stages: a pre-flight check of the configuration, runtime monitoring for residual growth or divergence, and post-flight checks on the results. |
| `slurm-job-script-generator` | Writes a correct SLURM batch script for a job, sizing nodes, MPI tasks, threads, memory, GPUs and walltime, and sanity-checks the resource request. |

## What this repository does not cover

- No structural codes or certification workflow (Eurocode, ASME, ISO 9001 audit trails).
- No CFD-specific skill beyond the OpenFOAM mention inside `femis`; no turbulence-model guidance.
- No electrical or RF design tooling (SPICE, ADS, Altium).
- No systems-engineering or requirements-management tooling (DOORS, SysML).

## How this pipeline changes for this field

Engineering changes the pipeline at the design and run stages. The artefact under test is a model, so the design stage has to fix the verification plan before the first run: which benchmark, which manufactured solution, what mesh refinement, what tolerance counts as agreement. `benchmark-and-mms-planner`, `convergence-study` and `simulation-validator` are the checkers that matter, and `simulation-validator`'s pre-flight pass on configuration files catches the class of mistake that otherwise surfaces as a plausible but wrong contour plot a week later. Figures and tables both carry the claim, so `figure-check` and `number-audit` are load-bearing rather than cosmetic.

The field layer is moderate: twelve skills, seven of them Apache-2.0 and five MIT, covering finite-element work, meshing, convergence, HPC and CAD. Structural codes, CFD turbulence modelling and electrical design are not represented.

## Licence and credits

MIT for the 21 skills written for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: five MIT and seven Apache-2.0 for the field skills here, and MIT or Apache-2.0 across the lifecycle layer. Each is recorded with its upstream commit in `CREDITS.md` and `upstream.lock`, and every vendored folder carries `ORIGIN.md` and `LICENSE-UPSTREAM`. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
