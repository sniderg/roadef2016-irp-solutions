# All-Time Best Certified Solutions (`solutions/best_no_restrictions/`)

Complete 31/31 officially checker-verified all-time-best archive combining **22 new record solutions** (Dec 2026) and **9 carried-over solutions** from `solutions/best_observed/`.

- **Sets B + X vs. Official Contest Winner S17 (Kheiri 2020):** **19 / 20 wins** (5/5 Set X + 14/15 Set B)
- **Set A vs. Hexaly 30m:** **10 / 11 wins + 1 exact tie (`V_1.8`)** — zero losses
- Every XML is independently verified with the organizers' official C# V1/V2 checkers from the [ROADEF/EURO 2016 Instances and Checker page](https://roadef.org/challenge/2016/en/instances.php); SHA-256 checksums are in `solutions/best_no_restrictions/manifest.csv`.

## Compute & Method

- **Hardware:** Apple M2 (8-core ARM64, 16 GB unified memory), running 8 single-threaded workers concurrently (`OPENBLAS_NUM_THREADS=1`, `OMP_NUM_THREADS=1`).
- **Solver:** Compiled Rust SSHH kernel with HiGHS LP quantity polish; new records were obtained via single-seed cold-start search (`V_1.10`) or warm-start intensification passes (`10–15 min` per pass, starting from `solutions/best_observed/` or the previous best pass).
- **Verification:** Every solution XML was validated offline with the official ROADEF/EURO 2016 C# V1/V2 checkers via Mono.

## Folder Layout

- `solutions/best_no_restrictions/A/` — Set A (11 instances, V1 checker)
- `solutions/best_no_restrictions/B/` — Set B (15 instances, V2 checker)
- `solutions/best_no_restrictions/X/` — Set X (5 instances, V2 checker)

| Instance | Set | Previous `best_observed` | `best_no_restrictions` LR | vs. `best_observed` | Extra Run Time (M2) | External Benchmark | vs. External |
| :--- | :---: | ---: | ---: | ---: | ---: | :--- | ---: |
| `V_1.1` | A | 0.027440 | 0.027440 | +0.00% | carried over | 0.027485 (Hexaly 30m) | **-0.16%** |
| `V_1.2` | A | 0.027275 | 0.027275 | +0.00% | carried over | 0.027477 (Hexaly 30m) | **-0.74%** |
| `V_1.3` | A | 0.013066 | 0.013066 | +0.00% | carried over | 0.013505 (Hexaly 30m) | **-3.25%** |
| `V_1.4` | A | 0.015254 | 0.015254 | +0.00% | carried over | 0.015464 (Hexaly 30m) | **-1.36%** |
| `V_1.5` | A | 0.011534 | 0.011534 | +0.00% | carried over | 0.011841 (Hexaly 30m) | **-2.59%** |
| `V_1.6` | A | 0.012326 | **0.012216** | -0.89% | 10 min | 0.012880 (Hexaly 30m) | **-5.16%** |
| `V_1.7` | A | 0.012201 | **0.012157** | -0.36% | 10 min | 0.012621 (Hexaly 30m) | **-3.68%** |
| `V_1.8` | A | 0.007756 | 0.007756 | +0.00% | carried over | 0.007756 (Hexaly 30m) | +0.00% |
| `V_1.9` | A | 0.013540 | **0.013339** | -1.48% | 10 min | 0.015815 (Hexaly 30m) | **-15.66%** |
| `V_1.10` | A | 0.018468 | **0.018080** | -2.10% | 20 min | 0.018371 (Hexaly 30m) | **-1.58%** |
| `V_1.11` | A | 0.025502 | 0.025502 | +0.00% | carried over | 0.028957 (Hexaly 30m) | **-11.93%** |
| `V2.12` | B | 0.008917 | **0.008713** | -2.29% | 25 min | 0.010024 (S17) | **-13.08%** |
| `V2.13` | B | 0.028455 | **0.028434** | -0.07% | 10 min | 0.028875 (S17) | **-1.53%** |
| `V2.14` | B | 0.033447 | **0.033446** | -0.00% | 10 min | 0.034971 (S17) | **-4.36%** |
| `V2.15` | B | 0.024495 | **0.024490** | -0.02% | 10 min | 0.024993 (S17) | **-2.01%** |
| `V2.16.2` | B | 0.011521 | **0.011506** | -0.13% | 10 min | 0.011783 (S17) | **-2.35%** |
| `V2.17` | B | 0.029124 | **0.029018** | -0.36% | 10 min | 0.032130 (S17) | **-9.69%** |
| `V2.18` | B | 0.029743 | **0.029302** | -1.48% | 10 min | 0.031882 (S17) | **-8.09%** |
| `V2.19` | B | 0.032604 | 0.032604 | +0.00% | carried over | 0.034022 (S17) | **-4.17%** |
| `V2.20.2` | B | 0.015013 | **0.014325** | -4.58% | 35 min | 0.017486 (S17) | **-18.08%** |
| `V2.21.2` | B | 0.014966 | **0.014253** | -4.76% | 35 min | 0.016806 (S17) | **-15.19%** |
| `V2.22` | B | 0.011051 | **0.010499** | -5.00% | 25 min | 0.012667 (S17) | **-17.12%** |
| `V2.23` | B | 0.011143 | **0.010467** | -6.07% | 25 min | 0.012603 (S17) | **-16.95%** |
| `V2.24` | B | 0.011420 | **0.011323** | -0.85% | 50 min | 0.011219 (S17) | +0.93% |
| `V2.25` | B | 0.011291 | 0.011291 | +0.00% | carried over | 0.011451 (S17) | **-1.40%** |
| `V2.26` | B | 0.011300 | **0.011175** | -1.11% | 10 min | 0.011281 (S17) | **-0.94%** |
| `X1` | X | 0.008962 | **0.008658** | -3.39% | 25 min | 0.010042 (S17) | **-13.78%** |
| `X2` | X | 0.011833 | **0.011579** | -2.15% | 15 min | 0.011799 (S17) | **-1.86%** |
| `X3` | X | 0.030389 | **0.029681** | -2.33% | 10 min | 0.030760 (S17) | **-3.51%** |
| `X4` | X | 0.010736 | **0.010096** | -5.96% | 35 min | 0.012633 (S17) | **-20.08%** |
| `X5` | X | 0.011160 | **0.010373** | -7.05% | 35 min | 0.012965 (S17) | **-19.99%** |
