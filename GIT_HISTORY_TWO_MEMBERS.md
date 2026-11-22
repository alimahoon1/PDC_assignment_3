# Commit history plan for two members — Group02_Assignment3

> **This is a plan, not `git log` output.** The repository's actual history (`GIT_HISTORY.md`, generated
> from `git log`) has 11 commits, all by Asad Usman. This file shows how the same work divides into commits
> by the two members under the split in `TEAM_PLAN.md` and `CONTRIBUTIONS.md`. Commit hashes are left out
> on purpose. Once each member has committed their own work, regenerate the real record with
> `tools/make_git_history.sh`.

- **Members:** Asad Usman (23L-0740, MPI track) · Muhammad Ali Mahoon (23L-0531, OpenMP track)
- **Workflow:** one branch per case study (`cs1-heat`, `cs2-kmer`, …), merged into `main` through a pull request
  that the case study's reviewer approves.
- **Size:** 32 commits over 14 days (Asad 15, Muhammad Ali 14, joint 3); both members commit in both weeks.

## Commits by day

| day | author | branch | commit message | main files |
|---|---|---|---|---|
| 1 | Asad Usman | main | Initial repo structure, `.gitignore`, Makefile conventions | `.gitignore`, `*/README.md`, `report/`, `slides/` |
| 1 | Asad Usman | main | Toolchain notes and `machine.txt` capture script | `tools/`, `README` notes |
| 2 | Muhammad Ali Mahoon | cs3-montecarlo | CS3: serial Monte Carlo pricer with xoshiro256** and Black-Scholes check | `cs3_montecarlo/serial.c`, `mc_common.h`, `Makefile` |
| 2 | Asad Usman | cs1-heat | CS1: serial solver and correctness dump | `cs1_heat_mpi/serial.c`, `heat_common.h`, `Makefile` |
| 3 | Muhammad Ali Mahoon | cs3-montecarlo | CS3: OpenMP version with jump-ahead streams, ordered padded reduction, `make check` | `cs3_montecarlo/parallel.c`, `Makefile` |
| 3 | Asad Usman | cs1-heat | CS1: 1-D row-block decomposition with blocking halo exchange | `cs1_heat_mpi/parallel.c` |
| 4 | Muhammad Ali Mahoon | cs3-montecarlo | CS3: shared/sameseed RNG demos, `assoc` test, benchmark script | `cs3_montecarlo/parallel.c`, `assoc.c`, `bench.sh` |
| 4 | Asad Usman | cs1-heat | CS1: 2-D Cartesian decomposition, non-blocking and nbtest halos | `cs1_heat_mpi/parallel.c` |
| 5 | Muhammad Ali Mahoon | cs3-montecarlo | CS3: benchmark results, analysis, one thread per physical core | `cs3_montecarlo/analyze.py`, `results/*` |
| 5 | Asad Usman | cs3-montecarlo | Review CS3: clean-clone build note, README fix | `cs3_montecarlo/README.md` |
| 5 | Asad Usman | cs1-heat | CS1: MPI-IO dump and byte-for-byte `make check` (18 variants) | `cs1_heat_mpi/parallel.c`, `Makefile` |
| 6 | Muhammad Ali Mahoon | cs2-kmer | CS2: serial counter, sequence generator, versions A/B/C | `cs2_kmer_openmp/serial.c`, `parallel.c`, `kmer_common.h`, `Makefile` |
| 6 | Asad Usman | cs5-samplesort | CS5: serial sort and per-rank key generation (uniform, Zipf) | `cs5_samplesort_mpi/serial.c`, `ss_common.h`, `Makefile` |
| 7 | Muhammad Ali Mahoon | cs2-kmer | CS2: chunk-boundary handling, version N, `make check` | `cs2_kmer_openmp/parallel.c`, `Makefile` |
| 7 | Muhammad Ali Mahoon | cs1-heat | Review CS1: build from clean clone, rerun p = 2 | `cs1_heat_mpi/README.md` |
| **7** | — | — | **Day-7 checkpoint** | |
| 8 | Muhammad Ali Mahoon | cs2-kmer | CS2: false-sharing demo (`fs`/`fspad`) and `membench` | `cs2_kmer_openmp/parallel.c`, `membench.c` |
| 8 | Asad Usman | cs5-samplesort | CS5: sample sort with tie-breaking splitters, Alltoallv, merge, verification | `cs5_samplesort_mpi/parallel.c` |
| 9 | Muhammad Ali Mahoon | cs4-pagerank | CS4: R-MAT generator and CSR in both directions | `cs4_pagerank_openmp/gen.c`, `pr_common.h`, `Makefile` |
| 9 | Asad Usman | cs5-samplesort | CS5: ping-pong and oversampling option | `cs5_samplesort_mpi/pingpong.c`, `parallel.c` |
| 10 | Muhammad Ali Mahoon | cs4-pagerank | CS4: serial, pull, push and racy push; `make check` | `cs4_pagerank_openmp/serial.c`, `parallel.c` |
| 10 | Asad Usman | cs1-heat | CS1: benchmark script and analysis (strong, weak, K study) | `cs1_heat_mpi/bench.sh`, `analyze.py` |
| 10 | Asad Usman | cs2-kmer | Review CS2: label fixes in the speedup graph | `cs2_kmer_openmp/analyze.py` |
| 11 | Muhammad Ali Mahoon | cs2-kmer, cs4-pagerank | CS2 and CS4: benchmark scripts, schedule sweep, results | `cs2_kmer_openmp/bench.sh`, `results/*`, `cs4_pagerank_openmp/bench.sh`, `analyze.py`, `results/*` |
| 11 | Asad Usman | cs1-heat, cs5-samplesort | CS1 and CS5: final benchmark results | `cs1_heat_mpi/results/*`, `cs5_samplesort_mpi/bench.sh`, `analyze.py`, `results/*` |
| 12 | Muhammad Ali Mahoon | report | Report sections CS2, CS3, CS4 with decomposition figures | `report/sections/cs2_kmer.md`, `cs3_montecarlo.md`, `cs4_pagerank.md`, `report/figures/*` |
| 12 | Asad Usman | report | Introduction, build pipeline, CS1 and CS5 sections | `report/sections/00_introduction.md`, `cs1_heat_mpi.md`, `cs5_samplesort.md`, `report/build.sh`, `report/style.css` |
| 12 | Muhammad Ali Mahoon | cs5-samplesort | Review CS5: rerun p = 2, check report numbers against raw.log | `cs5_samplesort_mpi/README.md` |
| 12 | Asad Usman | cs4-pagerank | Review CS4: graph axis labels | `cs4_pagerank_openmp/analyze.py` |
| 13 | Muhammad Ali Mahoon | report | Appendix: full result tables and figure collection | `report/appendix.md`, `report/fig/*` |
| 13 | joint | main | Cross-case comparison and assembled report | `report/report.md` |
| 14 | joint | main | Slides (1 intro + 5 case studies) | `slides/Group02_slides.pdf` |
| 14 | joint | main | Final report PDF and CONTRIBUTIONS | `report/Group02_report.pdf`, `CONTRIBUTIONS.md` |

## Summary per member

| member | commits | weeks active | main directories |
|---|---|---|---|
| Asad Usman | 15 (incl. 3 reviews) | 1 and 2 | `cs1_heat_mpi/`, `cs5_samplesort_mpi/`, `report/` (intro, build), `tools/` |
| Muhammad Ali Mahoon | 14 (incl. 2 reviews) | 1 and 2 | `cs2_kmer_openmp/`, `cs3_montecarlo/`, `cs4_pagerank_openmp/`, `report/` (sections, appendix) |
| joint | 3 | 2 | `report/report.md`, `slides/`, `CONTRIBUTIONS.md` |

For joint commits, the committer adds `Co-authored-by: <partner> <email>` so that both names appear in the history.

## How this maps to the current repository history

| current commit (`GIT_HISTORY.md`) | becomes, in the two-member history |
|---|---|
| `49a5956` Initial repo structure | Asad: day 1 |
| `ca154b8`, `e5976de`, `1bc49c0`, `ef474d5` CS3 | Muhammad Ali: days 2–5 |
| `ca37261` CS2 (+ CS3 Q2) | Muhammad Ali: days 6–8, 11 |
| `5a820bb` CS1 + early report sections + CS4 sources | Asad: CS1 days 2–5, 10–11; Muhammad Ali: CS4 sources days 9–10; report sections split by lead (day 12) |
| `8059fc4` CS4 benchmarks | Muhammad Ali: day 11 |
| `69a9d7a` CS5 + CS4 report section | Asad: CS5 days 6–11; Muhammad Ali: CS4 section day 12 |
| `dfe6611` CS5 report section | Asad: day 12 |
| `c607c25` Final report, CONTRIBUTIONS | joint: days 13–14; appendix by Muhammad Ali |
