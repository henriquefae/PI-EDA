# PI-EDA: Estimation-of-Distribution Algorithms

Python implementation and experimental comparison of the **significance-based compact genetic algorithm (sig-cGA)**, the **compact genetic algorithm (cGA)**, and the **(1+1) evolutionary algorithm** on bit-string optimization problems.

Developed by **Henrique Galizzi Faé** and **Matheus Franco Siqueira** for the **CSC_42021_EP programming project** at École Polytechnique. The [project report](Report_project_PI_EDA.pdf) explains the implementation, data structures, and experiments. The assignment is titled *Estimation-of-Distribution Algorithms* (`pi_evolutionary-multi-objective-optimization-1.pdf`, supplied separately).

## Project overview

The project studies how learning parameters affect the number of fitness evaluations needed to optimize a function over binary strings. It covers individual representation, sampling, mutation, significance tests, history maintenance, optimization algorithms, and reproducible experiments.

The EDAs maintain a frequency vector `p`, where `p[i]` is the probability of sampling a `1` at position `i`. Frequencies start at `0.5` and updates respect the bounds `[1/n, 1 - 1/n]`.

| Algorithm | Main idea | Parameter |
| --- | --- | --- |
| sig-cGA | Sample two individuals, record the winner's bits, and update a frequency only after detecting statistical significance. | `eps`: significance threshold multiplier; larger values require stronger evidence. |
| cGA | Sample two individuals and move frequencies toward the winner by increments of `1/K`. | `k`: hypothetical population size `K`; larger values produce smaller updates. |
| (1+1) EA | Mutate a single parent and retain an offspring if its fitness is strictly higher in this implementation. | Each bit mutates with probability `1/n`. |

The sig-cGA stores one history per position as a linked list of condensed blocks. Each block records its length and its counts of zeros and ones. Consolidation merges older blocks, and significance testing scans cumulative summaries from the newest block to the oldest.

Standard bit mutation first copies the genome, samples `X ~ Binomial(n, 1/n)`, and flips `X` uniformly chosen distinct positions. The work after copying is proportional to the number of flips, with constant expected work since `E[X] = 1`.

## Benchmarks

All three benchmarks are maximized, with the all-ones string as the global optimum.

| CLI name | Fitness | Optimal fitness |
| --- | --- | --- |
| `OneMax` | Number of ones in the genome. | `n` |
| `LeadingOnes` | Number of consecutive ones before the first zero. | `n` |
| `Jump` | OneMax-like landscape with a fitness valley controlled by `--jump_k`. | `n + jump_k` |

The cGA parameter `--k` and the benchmark parameter `--jump_k` have different roles. See the implementation notes below for the current Jump boundary behavior.

## Installation

Use **Python 3.9 or newer**, with **NumPy** and **Matplotlib**. Run commands from the project directory. A virtual environment is recommended:

```sh
python -m venv .venv
```

Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell, or `source .venv/bin/activate` on macOS/Linux. Then install the dependencies and inspect the experiment runner:

```sh
python -m pip install numpy matplotlib
python test.py --help
```

`test.py` is the experiment driver. Despite its name, it is not an automated unit-test suite.

## Running experiments

Every command compares the selected EDA with a **(1+1) EA baseline**. The baseline is included automatically; it is not a value accepted by `--algo`.

### Sweep a learning parameter

Vary `eps` for sig-cGA at a fixed problem size:

```sh
python test.py --mode sweep_param --algo sigcGA --fitness OneMax --n 100 --budget 5000 --reps 2 --base_seed 42 --eps_grid "2,1,0.5,0.05" --out_csv sigcga_eps_onemax.csv --out_plot sigcga_eps_onemax.png
```

Vary the hypothetical population size `K` for cGA:

```sh
python test.py --mode sweep_param --algo cGA --fitness OneMax --n 100 --budget 5000 --reps 2 --base_seed 42 --k_grid "50,100,200,400" --out_csv cga_k_onemax.csv --out_plot cga_k_onemax.png
```

Each example writes 10 CSV rows: two baseline runs and two runs for each of four parameter values.

### Sweep the problem size

Keep `eps` fixed while varying `n`:

```sh
python test.py --mode sweep_n --algo sigcGA --fitness LeadingOnes --n_grid "100,200,400" --eps 0.5 --budget 5000 --reps 2 --base_seed 42 --out_csv sigcga_n_leadingones.csv --out_plot sigcga_n_leadingones.png
```

Keep `K` fixed while varying `n` on Jump with gap parameter 2:

```sh
python test.py --mode sweep_n --algo cGA --fitness Jump --jump_k 2 --n_grid "100,200,400" --k 200 --budget 5000 --reps 2 --base_seed 42 --out_csv cga_n_jump2.csv --out_plot cga_n_jump2.png
```

Each dimension sweep above writes 12 rows: two baseline runs and two EDA runs for each of three sizes. Use `--jump_k 3` and different output filenames to explore the other Jump setting requested in the assignment.

These examples use two repetitions for exploratory runs. The sig-cGA dimension sweep can take several minutes; reduce `--budget` and `--reps` for a faster smoke run. Increase `--reps` and choose a suitable budget for statistical comparisons, especially on LeadingOnes and Jump. The assignment asks for problem sizes of at least 100 and multiple independent repetitions.

### Command-line options

| Option | Meaning / default |
| --- | --- |
| `--mode` | Required: `sweep_param` or `sweep_n`. |
| `--algo` | Required: `sigcGA` or `cGA`. |
| `--fitness` | Required: `OneMax`, `LeadingOnes`, or `Jump`. |
| `--budget` | Required: fitness evaluation budget for each run. |
| `--n` | Required in `sweep_param`: fixed bit-string length. |
| `--n_grid` | Required in `sweep_n`: list or range of problem sizes. |
| `--eps_grid` | sig-cGA parameter sweep; default `12,10,8,6,4,2`. |
| `--k_grid` | cGA parameter sweep; default `50,100,150,200`. |
| `--eps` / `--k` | Required fixed parameter for the selected algorithm in `sweep_n`. |
| `--jump_k` | Required when `--fitness Jump` is selected. |
| `--reps` | Repetitions per configuration; default `30`. |
| `--base_seed` | Starting seed; default `42`. |
| `--out_csv` | CSV destination; default `results.csv`. |
| `--out_plot` | Optional PNG destination; no plot is generated if omitted. |

Grids accept comma-separated values, such as `"100,200,400"`, or `"start:stop:step"`, such as `"100:400:100"`. A range includes its endpoint when reached by the step. Use positive sizes, positive budgets, positive `eps`, and integer `K >= 1`. Output directories must already exist; existing output files are overwritten.

## Outputs and reproducibility

The CSV contains one row per run, with this header:

```text
fitness_name,n,budget,algo_name,algo_params,iterations,evaluations
```

`algo_params` is JSON containing `eps`, `k`, or an empty object for the baseline. `evaluations` records the fitness function's actual `call_count`; `iterations` is the algorithm's internal loop counter. Use **evaluations** when comparing computational effort across algorithms.

Plots show mean evaluation counts for the selected EDA, a horizontal baseline, and the budget. In a parameter sweep, the baseline is the mean for the fixed size. In a dimension sweep, it is the **global mean across all baseline sizes**, rather than a baseline curve for each size. The CSV retains the individual baseline results for each `n`.

Each run gets fresh fitness and termination objects, a seeded `random.Random`, and a seeded NumPy generator. For configuration index `i` and repetition index `j` (both starting at zero), the seed is:

```text
base_seed + 10000 * i + j
```

Configuration order includes the automatically inserted baselines. Repeating the same command in the same software environment reproduces the seed schedule; changing the grid order also changes which seeds are assigned to a configuration. Seeds and `jump_k` are not stored in the CSV, so keep the full command and dependency versions alongside results. No generated CSV or standalone plot files are included in this repository.

## Report and interpretation

The [report](Report_project_PI_EDA.pdf), especially Section 6, discusses the balance between rapid adaptation and sensitivity to random fluctuations: `K` controls the cGA update size, while `eps` controls how much evidence sig-cGA needs before updating. It explores parameter sweeps at `n = 100` and dimension sweeps at `n = 100, 200, 400`, including Jump parameters 2 and 3.

The empirical analysis in Section 6.5 uses a budget of 5,000 evaluations. The report gives different repetition counts in Sections 6.2 and 6.5 (10 and 2, respectively), so it does not define a single unambiguous reproduction recipe. The commands above explicitly state their settings and follow the same experiment families.

Means include runs stopped by the evaluation budget. A mean near the cutoff therefore does not establish that the optimum was reached, and the CSV has no success indicator or final fitness. Treat the reported trends as exploratory; stronger comparisons need success rates, variability estimates, and explicit handling of runs that hit the cutoff.

## Implementation notes

The code currently differs from parts of the assignment in ways that affect interpretation:

- **History variants:** sig-cGA uses the original linked-list history. `HistoryNode` supplies condensed summaries, but there is no selectable simplified-history sig-cGA variant.
- **Jump boundary:** `Jump.evaluate()` uses `ones < n - jump_k` for the ascending branch. The assignment includes equality (`ones <= n - jump_k`). Consequently, strings with exactly `n - jump_k` ones receive `jump_k` in the current code, rather than `n` as in the assignment.
- **EA selection and accounting:** the (1+1) EA accepts only strict improvements and reevaluates both parent and offspring on each loop. The assignment accepts equal-fitness offspring and assumes one initial evaluation followed by one evaluation per offspring. Its theoretical evaluation accounting therefore differs from the CSV counts here.
- **Stopping and returned values:** stopping uses `call_count > budget`, so a run may exceed the budget by one evaluation in the EDAs or up to two in the EA. The EDAs check stopping after each sample and can return before updating their model. All three functions return `(FrequencyVector, iteration_count)`; they do not return the best genome or a success flag. The EA's returned frequency vector remains at its initial values.

## Repository layout

| File | Purpose |
| --- | --- |
| [test.py](test.py) | CLI, experiment configurations, seeded repetitions, CSV export, aggregation, and plotting. |
| [sigcGA.py](sigcGA.py) | Significance-based optimizer and cumulative history scanning. |
| [cGA.py](cGA.py) | Compact genetic algorithm. |
| [onePlusOneEA.py](onePlusOneEA.py) | Mutation-based baseline. |
| [Individual.py](Individual.py) | Bit-string representation, copying, mutation, and sampling factory. |
| [FrequencyVector.py](FrequencyVector.py) | Frequency initialization and bounded updates. |
| [HistoryNode.py](HistoryNode.py) | Condensed history block with zero/one counters. |
| [OriginalHistory.py](OriginalHistory.py) | Linked-list history insertion, consolidation, and reset. |
| [sigfunction.py](sigfunction.py) | Statistical threshold and `up` / `down` / `stay` decisions. |
| [FitnessFunctions.py](FitnessFunctions.py) | Benchmarks and evaluation counters. |
| [TerminationCriterion.py](TerminationCriterion.py) | Optimum detection and evaluation-budget stopping. |
| [test-old.py](test-old.py) | Legacy manual checks; reuses fitness counters across algorithms. Use `test.py` for experiments. |
| [Report_project_PI_EDA.pdf](Report_project_PI_EDA.pdf) | Project report, implementation explanations, and experimental discussion. |
