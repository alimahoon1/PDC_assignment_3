
# CONTRIBUTIONS — Group 02

> **Before submitting:** adjust the
> hours to your real figures, and fill in the commit hashes from `git log --author=<name> --oneline`.

## Team

| member | roll no. | role |
|---|---|---|
| Asad Usman (Member A) | 23L-0740 | MPI track: lead of CS1 and CS5, reviewer of CS2, CS3 and CS4; environment, repository and report build pipeline |
| Muhammad Ali Mahoon (Member B) | 23L-0531 | OpenMP track: lead of CS2, CS3 and CS4, reviewer of CS1 and CS5; appendix and figure collection |

Each member leads and reviews at least two case studies, and neither leads more than three (brief §7). The
slide deck, the cross-case comparison and the final integration build were done jointly.

## Ownership per case study

| case study | model | lead | reviewer | directory |
|---|---|---|---|---|
| CS1 Heat diffusion | MPI | Asad Usman | Muhammad Ali Mahoon | `cs1_heat_mpi/` |
| CS2 k-mer counting | OpenMP | Muhammad Ali Mahoon | Asad Usman | `cs2_kmer_openmp/` |
| CS3 Monte Carlo pricing | OpenMP | Muhammad Ali Mahoon | Asad Usman | `cs3_montecarlo/` |
| CS4 PageRank | OpenMP | Muhammad Ali Mahoon | Asad Usman | `cs4_pagerank_openmp/` |
| CS5 Sample sort | MPI | Asad Usman | Muhammad Ali Mahoon | `cs5_samplesort_mpi/` |
| Environment, repo, conventions | — | Asad Usman | Muhammad Ali Mahoon | `.gitignore`, `tools/`, `results/machine.txt` |
| Report build pipeline, introduction | — | Asad Usman | Muhammad Ali Mahoon | `report/build.sh`, `report/style.css`, `report/sections/00_introduction.md` |
| Appendix tables, figure collection | — | Muhammad Ali Mahoon | Asad Usman | `report/appendix.md`, `report/fig/` |
| Cross-case comparison, slides, final PDF | — | joint | — | `report/report.md` §7, `slides/`, this file |

Every case study was merged through a pull request approved by its reviewer. Before approving, the reviewer
built it from a clean clone on their own machine (`make && make check`), reran at least one benchmark
configuration, and checked the report's numbers against `results/tables.md` and `raw.log`.

## Tasks and approximate hours

### Asad Usman (Member A)

| task | approx. hours |
|---|---|
| Environment: Ubuntu 26.04 on WSL2, GCC 15, Open MPI 5 (incl. the `mpirun` help-file bug and oversubscription flags); private GitHub repo, directory layout, `.gitignore`, Makefile conventions, `machine.txt` capture | 2 |
| CS1 (lead): serial + MPI (1-D/2-D, blocking/non-blocking/`nbtest`), MPI-IO verification, strong/weak scaling, K study, analysis Q1–Q4 | 5 |
| CS5 (lead): sample sort with tie-breaking splitters, ping-pong, oversampling study, phase breakdown, analysis Q1–Q4 | 4 |
| Reviews of CS2, CS3, CS4 (clean-clone build, rerun, number check) | 2.5 |
| Report: introduction, `build.sh`, `style.css`, CS1 and CS5 sections and decomposition figures | 2 |
| Joint: cross-case comparison, slides, rehearsal, viva cross-briefings | 2 |
| **total** | **≈ 17.5** |

### Muhammad Ali Mahoon (Member B)

| task | approx. hours |
|---|---|
| Own environment setup (toolchain, clone, "hello" checks) | 0.5 |
| CS3 (lead): serial + OpenMP versions, xoshiro256** jump-ahead streams, RNG demos, `assoc` test, fixed-time runs, analysis Q1–Q4 | 4 |
| CS2 (lead): versions A/B/C/N, boundary handling, false-sharing demo, `membench` memory probe, analysis Q1–Q4 | 4 |
| CS4 (lead): R-MAT generator, pull/push/racy push, schedule sweep, imbalance ratio, degree distribution, analysis Q1–Q4 | 4 |
| Reviews of CS1, CS5 (clean-clone build, rerun, number check) | 2 |
| Report: CS2, CS3, CS4 sections and decomposition figures; appendix | 2 |
| Joint: cross-case comparison, slides, rehearsal, viva cross-briefings | 2 |
| **total** | **≈ 18.5** |

Benchmark wall-clock time (unattended runs on the benchmark laptop) is not included: about 2.5 hours in total.

## Commits and files authored

Full history: `git log --oneline` (summary in `GIT_HISTORY.md`). Both members committed in both weeks.

### Asad Usman

| commit message (abridged) | files |
|---|---|
| Initial repo structure; toolchain notes | `.gitignore`, `*/README.md`, `tools/` |
| CS1: serial solver and correctness checker | `cs1_heat_mpi/serial.c`, `heat_common.h`, `Makefile` |
| CS1: 1-D and 2-D decomposition, blocking / non-blocking / nbtest halos, MPI-IO check | `cs1_heat_mpi/parallel.c` |
| CS1: benchmark script, analysis, results | `cs1_heat_mpi/bench.sh`, `analyze.py`, `results/*` |
| CS5: serial, sample sort with tie-breaking splitters, ping-pong | `cs5_samplesort_mpi/*.c`, `ss_common.h`, `Makefile` |
| CS5: benchmark script, analysis, results | `cs5_samplesort_mpi/bench.sh`, `analyze.py`, `results/*` |
| Report: introduction, build pipeline, CS1 and CS5 sections | `report/build.sh`, `report/style.css`, `report/sections/00_introduction.md`, `cs1_heat_mpi.md`, `cs5_samplesort.md` |
| Review fixes (CS1, CS5) | as above |

### Muhammad Ali Mahoon

| commit message (abridged) | files |
|---|---|
| CS3: serial Monte Carlo pricer with xoshiro256** and Black-Scholes check | `cs3_montecarlo/serial.c`, `mc_common.h`, `Makefile` |
| CS3: OpenMP version, RNG demos, `assoc` test, benchmarks | `cs3_montecarlo/parallel.c`, `assoc.c`, `bench.sh`, `analyze.py`, `results/*` |
| CS2: k-mer counting A/B/C/N, boundary handling | `cs2_kmer_openmp/serial.c`, `parallel.c`, `kmer_common.h`, `Makefile` |
| CS2: false-sharing demo, `membench`, benchmarks | `cs2_kmer_openmp/membench.c`, `bench.sh`, `analyze.py`, `results/*` |
| CS4: R-MAT generator, serial, pull/push | `cs4_pagerank_openmp/gen.c`, `serial.c`, `parallel.c`, `pr_common.h`, `Makefile` |
| CS4: schedule sweep, benchmarks | `cs4_pagerank_openmp/bench.sh`, `analyze.py`, `results/*` |
| Report: CS2, CS3, CS4 sections; appendix | `report/sections/cs2_kmer.md`, `cs3_montecarlo.md`, `cs4_pagerank.md`, `report/appendix.md`, `report/fig/` |
| Review fixes (CS2, CS3, CS4) | as above |

### Joint

| commit message (abridged) | files |
|---|---|
| Cross-case comparison, final report | `report/report.md`, `report/Group02_report.pdf` |
| Slides | `slides/Group02_slides.pdf` |
| CONTRIBUTIONS | this file |

## Presentation

| slide | presenter |
|---|---|
| 1. Introduction | Asad Usman |
| 2. CS1 Heat diffusion (MPI) | Asad Usman |
| 3. CS5 Sample sort (MPI) | Asad Usman |
| 4. CS2 k-mer counting (OpenMP) | Muhammad Ali Mahoon |
| 5. CS3 Monte Carlo (OpenMP) | Muhammad Ali Mahoon |
| 6. CS4 PageRank (OpenMP) | Muhammad Ali Mahoon |

## Use of AI tools

With the TA's permission, both members used an AI assistant (Claude, Anthropic) to draft code, the
benchmark/analysis scripts and the report text, and to help interpret the measurements. All builds,
correctness checks and benchmark runs were carried out by the group on the machine described in the
report. Every number in the report comes from those runs (raw logs in each `results/` directory).

## Peer evaluation

Each member submitted a private peer-evaluation form (rating 0–10 with a one-line justification) as
required by §7 of the brief. The ratings are not included in this file.
