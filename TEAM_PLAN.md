# Two-member work plan — Assignment 3 (Parallel Case Studies with OpenMP and MPI)

This plan shows how the work in this repository would be split between **two** members, following the
brief's rules for groups of two. It uses the code, results and report already in the repo as the
measure of how much work each part takes (see `GIT_HISTORY.md` and `CONTRIBUTIONS.md`: about 30 hours for
one person, against the brief's estimate of 12–16 hours per member).

Members are called **Member A** and **Member B** below. Replace these with names and roll numbers.

---

## 1. Constraints from the brief that shape the split

| rule (brief section) | how this plan meets it |
|---|---|
| Each case study has one **lead** (code and report section) and one **reviewer** (reads, builds, reruns) (§7) | every case study below has one of each |
| Each member leads **and** reviews at least two case studies; **no one leads more than three** (§7) | A leads 2 and reviews 3; B leads 3 and reviews 2 |
| At least 2 OpenMP and 2 MPI case studies (§2) | CS1, CS5 MPI; CS2, CS3, CS4 OpenMP |
| Slides, cross-case comparison and final integration build are **joint** (§7) | Phase 5 below; both members commit to `report/` and `slides/` |
| Git history must show commits **from both members across both weeks** (§7) | commit plan in §6; each member commits at least every 2–3 days |
| **Day-7 checkpoint** (4 marks) | milestone in §4 |
| Both members present, **splitting the five case studies** (§6) | presentation split in §7 |
| The viva is **pass/fail per person**: each must explain the *whole* group's code and numbers (§12) | cross-briefings in §8 |

## 2. Rationale for the split

The split follows the programming model:

- **Member A: the MPI track (CS1, CS5) plus environment and integration.** CS1 and CS5 share the
  same setup: `mpicc`/`mpirun` flags, `--bind-to core`, oversubscription on a 2-core machine,
  barrier-to-barrier `MPI_Wtime` timing, and slowest-rank reporting. CS5's ping-pong α–β measurement
  also helps explain CS1's halo costs. CS1 is the largest single case study (three halo modes, 1-D and 2-D
  decompositions, MPI-IO verification, and required weak scaling). So A leads only two case studies but also
  owns the environment setup and the report build pipeline.
- **Member B: the OpenMP track (CS2, CS3, CS4).** These three share thread binding
  (`OMP_PLACES`/`OMP_PROC_BIND`), padding against false sharing, reductions vs atomics, and the
  `membench` memory probe. CS3 is the smallest case study, so it is a good first deliverable for the
  Day-7 checkpoint.

Each member **reviews** the other's case studies. Each person therefore builds, runs and checks code in
both models, which also prepares them for the viva.

## 3. Ownership table

| case study | model | lead | reviewer | main files |
|---|---|---|---|---|
| CS1 Heat diffusion | MPI | **A** | B | `cs1_heat_mpi/` (`serial.c`, `parallel.c`, `heat_common.h`, `bench.sh`, `analyze.py`) |
| CS2 k-mer counting | OpenMP | **B** | A | `cs2_kmer_openmp/` (incl. `membench.c`) |
| CS3 Monte Carlo | OpenMP | **B** | A | `cs3_montecarlo/` (incl. `assoc.c`) |
| CS4 PageRank | OpenMP | **B** | A | `cs4_pagerank_openmp/` (incl. `gen.c`) |
| CS5 Sample sort | MPI | **A** | B | `cs5_samplesort_mpi/` (incl. `pingpong.c`) |
| Environment, repo, conventions | — | **A** | B | `.gitignore`, `tools/`, every `results/machine.txt` |
| Report build pipeline and introduction | — | **A** | B | `report/build.sh`, `report/style.css`, `report/sections/00_introduction.md` |
| Appendix tables, figure collection | — | **B** | A | `report/appendix.md`, `report/fig/` |
| Cross-case comparison, slides, final PDF and zip | — | **joint** | — | `report/report.md` §7, `slides/`, `CONTRIBUTIONS.md` |

### Tasks per member, in detail

**Member A**
- Environment: Ubuntu/WSL2, GCC, Open MPI; work around the Ubuntu 26.04 `mpirun` help-file bug; find the
  oversubscription flags (`--map-by :OVERSUBSCRIBE`); write the OpenMP "hello" and `mpicc --version` checks (§2 of the brief).
- Repo setup: private GitHub repo, directory layout, `.gitignore`, Makefile conventions (`-O3 -march=native -std=c11`
  everywhere), and the `machine.txt` capture script. Add B as a collaborator.
- **CS1:** serial solver; 1-D `MPI_Cart_create` row blocks; 2-D blocks; `blocking` (`MPI_Sendrecv` +
  `MPI_Type_vector` columns), `nonblocking` (Irecv/Isend, update interior, Waitall, update frame) and `nbtest`; `MPI_Allreduce`
  every K steps; MPI-IO dump plus a byte-for-byte `make check`; strong scaling (N = 1024, 4096), K = 1 vs 50, weak
  scaling; analyses Q1–Q4 including the bandwidth-aware model (uses B's `membench` numbers).
- **CS5:** per-rank key generation (uniform, Zipf); local qsort (and optional radix); regular sampling,
  `MPI_Gather`/`MPI_Bcast` splitters with (key, rank, position) tie-breaking; `MPI_Alltoall` + `MPI_Alltoallv`;
  p-way merge; global-order and fingerprint verification with `MPI_Exscan`; `pingpong.c`; oversampling sweep;
  stacked phase-time chart; analyses Q1–Q4.
- Report: `build.sh` (pandoc + headless Chrome), `style.css`, Introduction (machine, toolchain, timing method),
  CS1 and CS5 sections, decomposition figures for CS1/CS5.
- Review: CS2, CS3, CS4 (checklist in §5).

**Member B**
- **CS3** (first, for Day 7): xoshiro256** + splitmix64 seeding, Box–Muller, Black–Scholes reference; serial and
  OpenMP versions with `jump()` streams and an ordered, padded reduction; `shared`/`sameseed` demos;
  `assoc.c`; fixed-time runs; analyses Q1–Q4.
- **CS2:** sequence generator (uniform and skewed); 2-bit encoding and rolling window; versions A (race), B (atomic),
  C (private + merge), N (wrong boundaries); false-sharing demo (`fs`/`fspad`); `membench.c` (shared with A for CS1);
  analyses Q1–Q4.
- **CS4:** R-MAT generator (`gen.c`, scale 20, ≥ 10⁶ edges, CSR in both directions); serial with dangling nodes;
  pull, push (atomic) and push without atomics; `schedule(runtime)` sweep over static / dynamic,c / guided;
  per-thread imbalance ratio R; degree distribution plot; analyses Q1–Q4.
- Report: CS2, CS3 and CS4 sections, their decomposition figures, and `appendix.md` (full result tables of all five
  case studies, gathered from each `results/tables.md`).
- Review: CS1, CS5 (checklist in §5).

**Joint**
- Agree on the timing protocol on Day 1. Use the median of ≥ 3 runs, run configurations interleaved with a
  cool-down, and also report the minimum. Shade p > physical cores in every graph. Time only the parallel region.
- Cross-case comparison table and the "which scaled best and why" paragraph.
- Slide deck (exactly 6 slides), rehearsal, final PDF build, `CONTRIBUTIONS.md`, zip and submission.

## 4. Two-week schedule

The brief's own schedule (§8) is not included in the edited PDF, so this timeline is built around the Day-7
checkpoint and the "serial baseline and checker first" tip.

| days | Member A | Member B | joint / milestone |
|---|---|---|---|
| 1 | toolchain, repo, layout, `.gitignore`, `machine.txt` script | install toolchain on own machine, clone, run "hello" checks | **kick-off**: confirm split, timing protocol, benchmark machine, Makefile flags |
| 2–3 | CS1 serial + checker; CS1 1-D blocking | CS3 serial + parallel (`jump` mode) + `make check` | — |
| 4–5 | CS1 2-D, non-blocking, `nbtest`, MPI-IO `make check` | CS3 bench + analysis; CS2 serial + A/B/C + boundary handling | A reviews CS3 (first PR) |
| 6 | CS5 serial; CS5 parallel skeleton (sampling, Alltoallv) | CS2 false-sharing demo, `membench` | — |
| **7** | CS1 parallel verified (18/18 identical) | CS2 B/C exact vs serial; CS3 results in | **Day-7 checkpoint**: all serial baselines + checkers; CS1/CS2/CS3 parallel verified; CS3 numbers; reviewers built from a clean clone. Raise any participation issue now (§7). |
| 8–9 | CS5 tie-breaking splitters, verification, ping-pong | CS4 generator, serial, pull/push, `make check` | B reviews CS1 |
| 10 | CS1 + CS5 bench scripts, `analyze.py` | CS4 schedule sweep, CS2 bench | A reviews CS2 |
| 10–11 | **final benchmark runs** on the agreed machine (≈ 2.5 h unattended, idle, plugged in) | same | each lead fixes problems found in review |
| 11–12 | CS1, CS5 report sections; Introduction; `build.sh` | CS2, CS3, CS4 sections; appendix | B reviews CS5, A reviews CS4 (incl. report numbers vs `raw.log`) |
| 13 | — | — | **joint**: cross-case table, slides, rehearsal (10 min + mock questions), cross-briefing for the viva |
| 14 | — | — | **joint**: final PDF, `CONTRIBUTIONS.md`, clean-clone build test, zip `Group02_Assignment3.zip`, submit |

Bonus items, only after everything above is done on day 12:
A takes *hybrid MPI + OpenMP for CS1* (+4) and B takes *roofline for CS2/CS4* (+3), since `membench` already
measures bandwidth. Each bonus needs its own subsection in the report.

## 5. Review protocol (what the reviewer does)

Every case study goes to `main` through a pull request that the reviewer approves. The approvals are evidence of the
lead/reviewer roles. Before approving, the reviewer:

1. Clones the repo fresh on **their own** machine and runs `make` and `make check` (a code that does not build with the
   provided Makefile on clean Linux/WSL counts as non-working).
2. Reruns at least one benchmark configuration and checks that the result matches the lead's within noise.
3. Reads the parallel code for races, wrong boundaries, unprotected shared writes and timing that includes I/O or generation.
4. Checks every number in the report section against `results/tables.md` / `raw.log` (critical analysis that does not
   match the code's output gets zero).
5. Checks every graph for labelled axes, units, and the number of runs behind each point.
6. Leaves comments on the PR. Unresolved comments block the merge.

## 6. Commit plan

The current history has 11 commits by one author, from 9 to 25 November. With two members, the same work would
spread over about 25–30 smaller commits, with both authors committing every 2–3 days in both weeks:

| week | Member A commits | Member B commits |
|---|---|---|
| 1 | repo structure; toolchain notes; CS1 serial + checker; CS1 1-D blocking; CS1 2-D + non-blocking + nbtest; CS1 MPI-IO check | CS3 serial + RNG; CS3 OpenMP + check; CS3 bench + results; CS2 serial; CS2 A/B/C + boundaries; CS2 false sharing + membench |
| 2 | CS5 serial; CS5 sample sort + tie-break; CS5 ping-pong; CS1/CS5 bench + results; Introduction + build.sh; CS1/CS5 report sections; review fixes | CS4 generator; CS4 pull/push + check; CS4 schedule sweep + results; CS2/CS4 bench; CS2/3/4 report sections; appendix; review fixes |
| joint | cross-case comparison, slides, CONTRIBUTIONS.md, final PDF (both commit to these) | |

Avoid committing build outputs and `:Zone.Identifier` files (both happened in the solo history: `serial_omp` and the
Windows zone files in `ca154b8`/`e5976de`). Add them to `.gitignore` on Day 1.

## 7. Presentation split (10 min + 5 min questions)

| slide | presenter | ≈ time |
|---|---|---|
| 1. Introduction (title, group, members + roles, machine, model per case) | A | 1 min |
| 2. CS1 Heat diffusion (MPI) | A | 2 min |
| 3. CS5 Sample sort (MPI) | A | 2 min |
| 4. CS2 k-mer counting (OpenMP) | B | 1.7 min |
| 5. CS3 Monte Carlo (OpenMP) | B | 1.6 min |
| 6. CS4 PageRank (OpenMP) | B | 1.7 min |

Questions may go to either member about **any** case study (§6), so the cross-briefings below are required.

## 8. Viva preparation

Since the viva gates each person's marks (≤ 40/100 if they cannot explain the group's work):

- **Day 7** and **day 13**: each lead walks the partner through their code (decomposition, synchronization, the checker)
  for 20–30 min per case study.
- Each member writes down the three numbers and one "why" per case study they did not lead, for example
  "CS1 is bandwidth-bound: the compute phase barely shrinks with p", or "CS4 static R = 2.28, predicted 2.31 from the R-MAT bit skew".
- Mock questions in the day-13 rehearsal, asked by the member who did *not* lead that case.

## 9. Hour budget per member

Based on the solo hours in `CONTRIBUTIONS.md` (≈ 30 h total), plus the overhead that a second person adds (reviews,
briefings, coordination):

| Member A | h | Member B | h |
|---|---|---|---|
| environment, repo, conventions | 2 | own environment setup | 0.5 |
| CS1 lead | 5 | CS2 lead | 4 |
| CS5 lead | 4 | CS3 lead | 4 |
| reviews of CS2, CS3, CS4 | 2.5 | CS4 lead | 4 |
| Introduction, build pipeline, CS1/CS5 sections | 2 | reviews of CS1, CS5 | 2 |
| joint: comparison, slides, rehearsal, briefings | 2 | CS2/3/4 sections, appendix | 2 |
| | | joint: comparison, slides, rehearsal, briefings | 2 |
| **total** | **≈ 17.5** | **total** | **≈ 18.5** |

Both totals are within a few hours of each other and slightly above the brief's 12–16 h estimate. Benchmark
wall-clock time (≈ 2.5 h unattended) is not counted.

## 10. What changes in `CONTRIBUTIONS.md` and the report

- `CONTRIBUTIONS.md`: two rows in the team table; the ownership table from §3; one task/hours table **per member**;
  commits/files authored per member (taken from `git log --author=…`); the AI-use statement for both; a note that
  peer-evaluation forms were submitted privately.
- `report/report.md` §1 and §8: name both members, state who led and reviewed each case study, and remove the
  "single member" wording. Both members submit a peer-evaluation form (0–10 plus a one-line justification).
- Slide 1: both names and roll numbers with each member's main responsibility.
