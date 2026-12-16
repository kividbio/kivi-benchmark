# KiviDB 1.3.0 on AWS Graviton3 bare metal (15 December 2026)

KiviDB 1.3.0 against 1.2.2 on the same hardware and with the same scripts as the
[1.2.0 capture](../2026-11-04-c7gn.metal-1.2.0/REPORT.md), in two sessions on
2026-12-15, and a first session on 2026-12-14. Only the two KiviDB builds ran;
Garnet, Dragonfly and Redis were not run again (see "Not in this run").

## Setup

| | |
|---|---|
| Server | AWS c7gn.metal (64 vCPU, Graviton3), us-east-1f, Ubuntu 22.04, kernel 6.8.0-1069-aws; the engine confined to 32 cores with `taskset` (`CORES=32`) |
| Load generator | A second c7gn.metal in the same cluster placement group |
| Client | memtier_benchmark 2.5.2 through `scripts/run-matrix.sh`, 60 threads |
| Connections | 300 with pipeline 16 (5 a thread); 1,200 without pipelining (20 a thread) |
| Data | 10 million keys of 100 bytes, loaded before measuring, read uniformly at random; each round loads the data afresh |
| Duration | 30 seconds a scenario (`DURATION=30 SIZES=100 RATIOS="1:0 0:1"`), `GET` and `SET`, pipeline 16 and 1 |
| Persistence | Off. I/O model: io_uring on both builds (startup log) |

Launch commands, as `launch.log` recorded them:

| Variant | Version | Command |
|---|---|---|
| 1.3.0, 32 workers | 1.3.0 (GitHub release, `kividb-linux-aarch64.tar.gz`) | `taskset -c 0-31 kividb --port 6379 --bind 0.0.0.0 --threads 32` |
| 1.2.2, 32 workers | 1.2.2 (GitHub release) | `taskset -c 0-31 kividb --port 6379 --bind 0.0.0.0 --threads 32` |
| 1.3.0, default | 1.3.0 | `taskset -c 0-31 kividb --port 6379 --bind 0.0.0.0` |

Without `--threads`, 1.3.0 picks the available CPUs minus 2: 30 workers on these 32 cores. Its startup line reads
`Worker threads : 30 (auto: the available CPUs minus 2, all of them below 4)`.

Builds, default variant (no Lua, no TLS), arm64, release tarballs as published. `kividb --version` prints
`kividb 1.3.0 (default build: no Lua, no TLS)` and `kividb 1.2.2`.

| Build | Tarball SHA-256 |
|---|---|
| 1.3.0 (commit `cb78c223`) | `e5347e6165919b09dc9ac8fecc59de7760b5d6650677ed8135682e8245f7d88a` |
| 1.2.2 | `03ad857dae7ea37fc220f699be862b4a292ad31b5b6391ee29df538fdf023fdd` (matches the release's `SHA256SUMS`) |

## Sessions

| Session | When (UTC) | Rounds | Contents |
|---|---|---|---|
| Session 1 | 2026-12-15, 12:20 to 12:47 | 4 | 1.2.2 (32 workers), 1.3.0 (32 workers), 1.3.0 (default, 30 workers); order 1.2.2, 1.3.0, default in round 1, reversed in rounds 2 and 3, forward in round 4 |
| Session 2 | 2026-12-15, 13:00 to 13:38 | 8 | 1.2.2 and 1.3.0, both with 32 workers; the order alternates each round (1.2.2 first on odd rounds, 1.3.0 first on even rounds). A sampler read the server's `total_commands_processed` once a second; in the `GET` pipeline 16 window it equals memtier's ops/s to within 0.1% in all 16 runs |
| First run | 2026-12-14, 08:32 to 08:58 | 4 | The same three variants on the first 1.3.0 build (commit `957b0f11`, tarball SHA-256 `3652a95b0bbaa049986bf52e8a65983b5e93b1c2fc32376c13363a4f54599855`); in [first-run/](first-run/) |

The tables below use sessions 1 and 2, the final 1.3.0 build, 12 rounds for each 32-worker build.

## Results

Operations a second, the median of 12 rounds (4 of session 1, 8 of session 2), both builds with 32 workers. Spread is (max - min) / median.

| | KiviDB 1.3.0 | KiviDB 1.2.2 | Difference | 1.3.0 range (spread) | 1.2.2 range (spread) |
|---|---:|---:|---:|---|---|
| GET, pipeline 16 | 21.51M | 21.72M | -1.0% | 20.88M-22.09M (5.6%) | 20.88M-22.36M (6.8%) |
| SET, pipeline 16 | 18.69M | 19.01M | -1.7% | 17.90M-18.88M (5.3%) | 18.78M-19.14M (1.9%) |
| GET, no pipelining | 3.23M | 3.23M | -0.0% | 2.94M-3.47M (16.4%) | 2.95M-3.42M (14.8%) |
| SET, no pipelining | 3.37M | 3.33M | +1.0% | 3.09M-3.59M (15.0%) | 3.10M-3.64M (16.3%) |
| p99 GET, pipeline 16 | 0.363 ms | 0.355 ms | +2.3% | 0.351-0.375 ms | 0.343-0.367 ms |
| p99 SET, pipeline 16 | 0.447 ms | 0.423 ms | +5.7% | 0.439-0.471 ms | 0.423-0.439 ms |
| Memory per key | 143.5 B | 143.5 B | | | |

Each session on its own, ops a second, median (range, spread):

| Scenario | 1.3.0 session 1 (4 rounds) | 1.2.2 session 1 | 1.3.0 session 2 (8 rounds) | 1.2.2 session 2 | 1.3.0 ahead in (session 2 rounds) |
|---|---:|---:|---:|---:|---:|
| GET, pipeline 16 | 20.95M (20.88M-21.82M, 4.5%) | 21.76M (20.93M-22.36M, 6.6%) | 21.73M (20.89M-22.09M, 5.5%) | 21.72M (20.88M-22.35M, 6.8%) | 4 of 8 |
| SET, pipeline 16 | 18.75M (18.63M-18.80M, 0.9%) | 18.99M (18.78M-19.12M, 1.8%) | 18.64M (17.90M-18.88M, 5.3%) | 19.01M (18.84M-19.14M, 1.5%) | 1 of 8 |
| GET, no pipelining | 3.22M (3.13M-3.40M, 8.3%) | 3.14M (3.00M-3.42M, 13.4%) | 3.30M (2.94M-3.47M, 16.1%) | 3.25M (2.95M-3.41M, 14.1%) | 5 of 8 |
| SET, no pipelining | 3.43M (3.17M-3.58M, 12.2%) | 3.28M (3.10M-3.47M, 11.4%) | 3.37M (3.09M-3.59M, 15.0%) | 3.38M (3.17M-3.64M, 13.8%) | 3 of 8 |

The default worker count, session 1 only (4 rounds, medians; the 32-worker columns are the same session's):

| Scenario | 1.3.0, default (30 workers) | 1.3.0, 32 workers | 1.2.2, 32 workers |
|---|---:|---:|---:|
| GET, pipeline 16 | 21.04M (20.36M-21.46M) | 20.95M | 21.76M |
| SET, pipeline 16 | 17.75M (17.46M-18.07M) | 18.75M | 18.99M |
| GET, no pipelining | 3.13M (2.90M-3.22M) | 3.22M | 3.14M |
| SET, no pipelining | 3.41M (3.12M-3.43M) | 3.43M | 3.28M |
| p99 GET, pipeline 16 | 0.363 ms | 0.375 ms | 0.355 ms |
| p99 SET, pipeline 16 | 0.459 ms | 0.451 ms | 0.427 ms |

Latency, medians of the rounds of each session, ms (p50 / p99 / p99.9):

| Scenario | Session | 1.3.0, 32 workers | 1.2.2, 32 workers |
|---|---|---:|---:|
| GET, pipeline 16 | 1 | 0.199 / 0.375 / 0.459 | 0.199 / 0.355 / 0.435 |
| GET, pipeline 16 | 2 | 0.199 / 0.359 / 0.443 | 0.199 / 0.355 / 0.431 |
| SET, pipeline 16 | 1 | 0.247 / 0.451 / 0.543 | 0.247 / 0.427 / 0.511 |
| SET, pipeline 16 | 2 | 0.251 / 0.447 / 0.543 | 0.247 / 0.423 / 0.507 |
| GET, no pipelining | 1 | 0.347 / 0.619 / 0.707 | 0.359 / 0.639 / 0.723 |
| GET, no pipelining | 2 | 0.339 / 0.611 / 0.699 | 0.343 / 0.619 / 0.707 |
| SET, no pipelining | 1 | 0.323 / 0.603 / 0.687 | 0.343 / 0.619 / 0.711 |
| SET, no pipelining | 2 | 0.335 / 0.611 / 0.695 | 0.331 / 0.603 / 0.683 |

Every round of every scenario is in `session1-all.csv` and `session2-all.csv`; `session1-tables.md` and `session2-tables.md` hold the tables as the scripts printed them.

## Against the 1.2.0 capture

The same scenarios were run for 1.2.0 on 2026-11-04 ([report](../2026-11-04-c7gn.metal-1.2.0/REPORT.md)). That capture is the mean of two rounds, taken in a different session; the 1.3.0 figures are medians of 12 rounds. The rounds of one build move by 5 to 7% at pipeline 16 and by 15 to 16% without pipelining within a session, and absolute numbers move from session to session (1.2.2 reads 21.46M, 21.76M and 21.72M on pipelined `GET` in the three 1.3.0-era sessions), so these differences are a reading of two captures, not a measured gain.

| | 1.2.0 (2026-11-04) | 1.3.0 (12-round median) | Difference |
|---|---:|---:|---:|
| GET, pipeline 16 | 21.24M | 21.51M | +1.3% |
| SET, pipeline 16 | 17.79M | 18.69M | +5.1% |
| GET, no pipelining | 2.99M | 3.23M | +8.0% |
| SET, no pipelining | 3.22M | 3.37M | +4.7% |
| p99 GET, pipeline 16 | 0.36 ms | 0.363 ms | +0.8% |
| p99 SET, pipeline 16 | 0.45 ms | 0.447 ms | -0.7% |
| Memory per key | 143.5 B | 143.5 B | 0.0% |

## What the run shows

- **GET, pipeline 16**: 21.51M for 1.3.0 against 21.72M for 1.2.2 over the 12 rounds (-1.0%). Session 1 reads 20.95M against 21.76M, session 2 reads 21.73M against 21.72M. The rounds of both builds lie between 20.9M and 22.4M, so a 1% difference is inside the round-to-round spread; 1.3.0 is ahead of 1.2.2 in 4 of the 8 alternating rounds. The first run read +2.0% over 4 rounds.
- **SET, pipeline 16**: 18.69M against 19.01M over the 12 rounds (-1.7%); session 2 alone 18.64M against 19.01M (-1.9%). 1.3.0 is ahead of 1.2.2 in 1 of the 8 alternating rounds (by 0.1%) and in none of the 4 rounds of session 1. Two rounds of session 2 read 18.19M and 17.90M for 1.3.0; the 1.2.2 rounds lie between 18.78M and 19.14M. The first run read -1.6%.
- **No pipelining**: `GET` 3.23M against 3.23M and `SET` 3.37M against 3.33M (+1.0%), with a round-to-round spread of 15 to 16% in both builds; the two builds are level.
- **p99 at pipeline 16**: session 1 reads 0.375 ms for 1.3.0 against 0.355 ms for 1.2.2 on `GET` and 0.451 against 0.427 on `SET`; session 2 reads 0.359 against 0.355 and 0.447 against 0.423.
- **Default worker count** (30 on these 32 cores, session 1): `GET` at pipeline 16 21.04M, `SET` 17.75M, against 21.76M and 18.99M for 1.2.2 with 32 workers in the same session. In the first run the default read 21.25M and 17.79M.
- **Memory**: 143.5 bytes per key after the load for both builds (143.6 in round 3 of session 1, for all three variants).
- **CPU**: the server mean of the 32-worker variants is 47.6 to 48.6% busy over the measurement windows of the 64-vCPU machine (50% is every pinned core busy), and the load generator's mean is 74 to 79% with a peak of 95%. At pipeline 16 both machines are near their own limit, and 1 to 3% differences are near what this setup resolves. `session1-cpu.csv` and `session2-cpu.csv` have it per round.
- Compare the two builds inside one session; absolute numbers differ from session to session.

## First run (commit `957b0f11`, 2026-12-14)

Median of 4 rounds, same method; the files are in [first-run/](first-run/).

| | 1.3.0 (32 workers) | 1.2.2 (32 workers) | Difference | 1.3.0, default (30 workers) |
|---|---:|---:|---:|---:|
| GET, pipeline 16 | 21.88M | 21.46M | +2.0% | 21.25M |
| SET, pipeline 16 | 18.71M | 19.01M | -1.6% | 17.79M |
| GET, no pipelining | 3.06M | 3.26M | -6.1% | 3.28M |
| SET, no pipelining | 3.36M | 3.24M | +3.7% | 3.21M |
| p99 GET, pipeline 16 | 0.359 ms | 0.359 ms | 0.0% | 0.363 ms |
| p99 SET, pipeline 16 | 0.439 ms | 0.427 ms | +2.8% | 0.459 ms |

## Not in this run

- **Garnet, Dragonfly, Redis and Redis Cluster** were not run again. Their numbers for this machine type are in the [1.2.0 capture](../2026-11-04-c7gn.metal-1.2.0/REPORT.md).
- 1 KB values, the 1:10 mix, core scaling and vector search were not run.
- The load generator reaches about 95% CPU at pipeline 16, so the pipelined numbers are bounded by the pair of machines as well as by the engine.

## Files

- `session1-all.csv`, `session2-all.csv`: one row per scenario per round per build. `session1-cpu.csv`, `session2-cpu.csv`: CPU per round. `session1-tables.md`, `session2-tables.md`: every table as the scripts printed it. `session1-env.txt`, `session2-env.txt`: the machines, the order and the labels (`kividb130` is 1.3.0 with `--threads 32`, `kividb130d` is 1.3.0 with its default workers, `kividb122` is 1.2.2 with `--threads 32`).
- `raw.tar.gz`: both sessions: memtier's text and JSON output per round, `vmstat` of both machines, the server's before and after snapshots, the one-second command counters of session 2, `launch.log` of each session, and the JSON summaries (`summary/session1-summary.json`, `summary/session2-summary.json`).
- `first-run/`: `all.csv`, `cpu.csv`, `tables.md` and `raw.tar.gz` of the first run.
- `../../scripts/metal-130-*`: the drivers and helpers of this run. `metal-130-run-session.sh` is session 1 (and the first run), `metal-130-run-session2.sh` is session 2. They call `start-server.sh`, `envsnap.sh` and `sampler.sh` by the names those have in the repository's `scripts/` and in the home directory of the machines, so `metal-130-start-server.sh` (the repository's `start-server.sh` with `DEFAULT_THREADS=1`, which leaves `--threads` off and records the worker count started), `metal-130-envsnap.sh` and `metal-130-sampler.sh` were installed there under those names. `metal-130-aggregate.py` and `metal-130-alternating-rounds.py` make the tables.
