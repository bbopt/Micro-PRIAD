## Black-Box Parameters (ARGS.txt)

The different arguments given to Micro-PRIAD are listed here. To initialize a parameter, use the command-line option `-param value` to set `param` to `value`. The complete documentation of the arguments is provided in the appendix of the Micro-PRIAD GERAD paper (User Guide section). Lines in examples [(i)](/Micro-PRIAD/Documentation/ex_ARGS.txt) and [(ii)](/Micro-PRIAD/Tests/PG=r/ex_ARGS.txt) can be used as command-line options by adding a `-` before the line.

The different arguments that Micro-PRIAD can take as input can also be provided through an `ARGS.txt` parameter file (where lines starting with `#` are treated as comments). A simple example of an `ARGS.txt` file is available in this directory [(i)](/Micro-PRIAD/Documentation/ex_ARGS.txt), and a fully documented `ARGS.txt` is available in the tests directory [(ii)](/Micro-PRIAD/Tests/PG=r/ex_ARGS.txt).

---

### Parameters List

- **`PG`**: A character that can take the values `["s", "r", "u", "t"]` to select a specific Power Grid (`PG`) to simulate:
  - `"s"`: Suburban city power grid
  - `"r"`: Rural town power grid
  - `"u"`: Dense urban city power grid
  - `"t"`: Simplified fast-benchmarking instance (single transformation substation, unconstrained with $m = 0$, input vector length $n = 4$, and fixed $\eta = 1$)
  For `["s", "r", "u"]`, each combination of power grid and input vector length $n \in \{13, 15, 28\}$ defines a distinct optimization problem instance with $m = 9$ inequality constraints.
  - *Default value:* `s`

- **`N`**: A positive integer controlling the total number of Monte Carlo (MC) trials performed during a black-box call ($N = \eta \times s$). Modifying `N` while using the `fidelity` feature affects the fidelity step calculation (e.g., `fidelity = 0.0001` will no longer necessarily correspond to exactly 1 MC sample). Setting `-N 0` returns only the deterministic constraints $c_1 \dots c_5$, fixing $c_6 \dots c_9$ and $f$ to $\infty$.
  - *Default value:* `10000`

- **`s`**: A strictly positive integer ($0 < s \le N$) controlling the size of the group evaluated between each subsample of the MC draws and each intermediate output to the energy interrupter.
  - *Default value:* `1000`

- **`eta`**: A strictly positive integer ($0 < eta \le N$) controlling the number of groups of size `s` evaluated to complete an evaluation (i.e., the number of iterations of the main MC loop).
  - *Default value:* `10`

- **`seed`**: A non-negative integer or `-1` representing the random seed controlling Monte Carlo sampling within the black-box. Changing the seed yields different stochastic realizations, whereas keeping the default (`0`) ensures deterministic reproducibility across runs. Setting `-seed -1` automatically generates a seed from the operating system's entropy source.
  - *Default value:* `0`

---

### Advanced Parameters List

- **`availInterrupter`** (PG = t supported): A boolean flag (`true`/`1` or `false`/`0`) enabling or disabling intermediate outputs to the availability interrupter. Because not all constraints and objective functions are evaluated at the same $N_i$ at this stage, the solver receives a primary 10-element vector ($f$ and $c_1 \dots c_9$) alongside a secondary 10-element vector indicating the $N_i$ at which each component was evaluated (where $f, c_8, c_9$ reflect the previous iteration $N_{i-1}$, or $\infty$ on the first call). Has no effect if intermediate outputs are not used by the solver.
  - *Default value:* `true`

- **`Interrupter`** (function, PG = t supported): Specifies the path to the `.jl` file and the name of the Julia function responsible for deciding whether to continue (`true`) or early-terminate (`false`) the evaluation at an intermediate output. In `ARGS.txt` or the command line, specify both the file path and function name (e.g., `MICRO_PRIAD_HOME/src/InterrupterFunctions.jl printInterReturnInterrupter`).
  
  Built-in functions already implemented:
  - `basicInterrupter`: Always returns `true` (never interrupts the black-box execution). Intended for solvers that do not use intermediate outputs. *--> Default value*
  - `printInterReturnInterrupter`: Logs intermediate results and fidelity levels into a primary text file (e.g., `result.txt`) and pauses, waiting for an external solver to write a boolean (`true` or `false`) into a secondary text file (e.g., `decision.txt`). Requires file path(s) via `AnyParamForInterrupter`.
  - `DeterministicInfoInterrupter`: Returns `false` (aborts execution) as soon as one of the 5 deterministic constraints ($c_1 \dots c_5$) is violated, and `true` otherwise. Requires no additional parameters.
  - `feasiblePtsFinderInterrupter`: Uses the central limit theorem to identify a feasible solution faster than evaluating all $N$ MC draws.

- **`AnyParamForInterrupter`** (PG = t supported): A string parameter passed directly to the selected `Interrupter` Julia function (used by `printInterReturnInterrupter` to specify the path(s) for the intermediate output and decision `.txt` files). If left empty, defaults to `MICRO_PRIAD_HOME/src/interReturnLog.txt`.
  - *Default value:* `""`

- **`SubSampler`** (function, PG = t supported): Specifies the path to the `.jl` file and the name of the Julia function that subsamples the stage-one (Unavailability Simulator) output before passing it to stage two (Electrical Cost Computation). It receives stage-one outputs in groups of size `s` and returns the indices of the draws to evaluate in stage two.
  
  Built-in function already implemented:
  - `basicSubSampler`: Does not subsample; simply returns all indices. Requires no additional parameters. *--> Default value*

- **`AnyParamForSubSampler`** (PG = t supported): A string parameter passed directly to the selected `SubSampler` Julia function.
  - *Default value:* `""`

- **`loggingTime`**: Enables or disables benchmarking execution time logging (`true`/`1`, `false`/`0`, a directory path, or a full `.txt` file path). Records the exact evaluation time of a single point in a text file, excluding any decision-making time taken by the optimization algorithm (between points, during intermediate communication, or during subsampling). If set to `true`, creates `loggingTime.txt` in the Micro-PRIAD directory.
  - *Default value:* `false`

- **`loggingN`**: Enables or disables benchmarking MC trial count logging (`true`/`1`, `false`/`0`, a directory path, or a full `.txt` file path). Records the exact number of MC trials completed at each black-box call in a text file. If set to `true`, creates `loggingN.txt` in the Micro-PRIAD directory.
  - *Default value:* `false`

---

### Other Parameters

- **`first_s_to_one`**: A boolean flag (`true` or `false`) enabling or disabling a single-draw initial check that `Interrupter` can leverage. When enabled, the first iteration of the MC loop evaluates only `1` MC draw (without counting toward the eta loop iterations), and the subsequent iteration evaluates `s - 1` MC draws.
  - *Default value:* `false`

- **`single_MC_info_return`** (function): Specifies the path to the `.jl` file and the name of the Julia function responsible for logging information at every individual MC trial (e.g., `MICRO_PRIAD_HOME/src/Single_MC_info_return_Functions.jl print_single_MC_info_return`).

  Three built-in functions are already implemented:
  - `basic_single_MC_info_return`: Does not output anything. Intended for solvers that do not require per-trial MC data. *--> Default value*
  - `print_single_MC_info_return`: Prints the values of $f, c_6, c_7, c_8,$ and $c_9$ to a `.txt` file at each MC trial. Requires `eta` to be set to `1`, and cannot be used alongside a subsampling algorithm.
  - `print_single_MC_info_return_for_subSampling`: Prints the values of $f, c_8,$ and $c_9$ (stage-two outputs) to a `.txt` file at each MC trial.

- **`AnyParamForSingle_MC_Info_ReturnFunction`**: A string parameter passed directly to the selected `single_MC_info_return` Julia function to specify the directory path and/or filename of the logging `.txt` file. If left empty, defaults to `MICRO_PRIAD_HOME/src/single_MC_info_log.txt`. If this parameter is specified to `CONSOLE`, the logging is done direcly in the terminal as a print with the prefix : `SMCI`.
  - *Default value:* `""`

- **`fidelity`**: A real number bounded between `0.0` and `1.0` (with a resolution of `0.0001` at default `N = 10000`) controlling the fidelity level at which the final output is returned. The mapping to MC trials is linear: each increment of `0.0001` adds 1 MC trial, up to `10000` trials at `1.0` (when `N` is unchanged).
  - *Default value:* `1.0`

- **`loggingPhi`**: Enables or disables benchmarking fidelity logging (`true`/`1`, `false`/`0`, a directory path, or a full `.txt` file path). Records the fidelity level at which each black-box call was evaluated in a text file (taking the highest fidelity among outputs if they differ). If set to `true`, creates `loggingPhi.txt` in the Micro-PRIAD directory.
  - *Default value:* `false`

---

> **Note:** Parameters flagged with `(function)` accept custom user-defined Julia functions by passing `<path/to/file.jl> <functionName>`. For specific usage details of built-in functions and their arguments, refer to the Micro-PRIAD GERAD technical report (G-2026-45).

> **Note:** Parameters flagged with `(PG = t supported)` are supported by the simplified tenth instance (`-PG t`), which simulates a single unconstrained transformation substation ($m = 0$, $n = 4$, fixed $eta = 1$) and only exposes intermediate outputs related to equipment availability.

--------------------------------------------

> A briefly described summary of the Micro-PRIAD needs is presented in the tests [directory](../../Tests/instance=1/ex_ARGS.txt).

--------------------------------------------

[Back to Main README](../README.md)