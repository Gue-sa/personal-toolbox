*Template v1*

# Fuzzing101 - Exercise [NUMBER] - [TARGET]

## Overview

[QUICK SUMMARY OF THE EXERCISE AND ITS GOALS, TARGET VERSION, TARGET CVEs]

## How to reproduce

### 1. Setup and fuzzing

```shell
[COMMANDS]
```

### 2. Reproducing crashes

```shell
[COMMANDS]
```

### 3. Debugging

```shell
[COMMANDS]
```

### 4. Applying and verifying the fix

```shell
[COMMANDS]
```

## Strategy

- **Mode:** [AFL++ MODE + USEFUL ARGS]
- **Instrumentation:** [COMPILER, FLAGS, ASan/UBSan]
- **Extras:** [DICTIONARY, CMPLOG, HARNESS / PERSISTENT MODE IF NEEDED]
- **Seed corpus:** [LINK AND / OR QUICK DESCRIPTION, RAW COUNT, MINIMZED COUNT]

## Results

- **Environment:** [OS] | [CPU] ([CORES USED]) | [RAM]
- **Fuzzer:** [NAME, VERSION]
- **Runtime:** [RUNTIME]
- **Throughput:** [EXECS/S] ([TOTAL EXECS])
- **Coverage:** [TOTAL MAP DENSITY, COUNT COVERAGE, EDGES FOUND]
- **Corpus:** [ENTRIES, OWN FINDS, IMPORTED, FAVORED, DEPTH]
- **Stability:** [STABILITY]
- **Crashes:** [TOTAL CRASHES, TOTAL SAVED, TOTAL UNIQUE AFTER TRIAGE]
- **Hangs:** [TOTAL TIMEOUTS, TOTAL SAVED]

## Findings

### [VULN CVE / NUMBER] - [LABEL]

[QUICK DESCRIPTION]

- **Type / Signal:** [TYPE, SIGNAL]
- **Location:** [LOCATION IN THE CODE]
- **Root cause:** [DESCRIPTION]
- **Fix:** [QUICK DESCRIPTION]
- **Note:** [QUICK REMARKS IF NEEDED]

## Personal notes

- [TAKEWAYS / ANYTHING VALUABLE IF NEEDED]
