*Template v1.1*

# Fuzzing101 - Exercise [NUMBER] - [TARGET]

## Overview

[QUICK SUMMARY OF THE EXERCISE AND ITS GOALS, TARGET VERSION, TARGET CVEs]

## How to reproduce

### 1. Setup, fuzzing and triaging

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

- **Mode:** [AFL++ MODE, USEFUL ARGS, NUMBER OF INSTANCES]
- **Instrumentation:** [COMPILER, FLAGS, ASan/UBSan]
- **Extras:** [DICTIONARY, CMPLOG, HARNESS / PERSISTENT MODE IF NEEDED]
- **Seed corpus:** [LINK AND / OR QUICK DESCRIPTION, RAW COUNT, MINIMIZED COUNT]

| Instance | Role / Focus | Env | Flags | Corpus | Build |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `NAME` | SHORT DESCRIPTION | `ENV VARS` | `IMPORTANT FLAGS` | [min / raw] | [fuzz / debug / asan] |

## Results

- **Environment:** [OS] | [CPU] | [RAM]
- **Fuzzer:** [NAME, VERSION]
- **Runtime:** [RUNTIME] (cumulated: [CUMULATED])
- **Throughput:** [TOTAL EXECS/S] exec/s ([TOTAL EXECS] total execs)
- **Coverage:** [EDGES FOUND / MAP DENSITY] (`afl-showmap -C`)
- **Corpus:** [RAW ENTRIES] raw entries, [MINIMIZED ENTRIES] minimized 
- **Stability:** min: [MIN] %, max: [MAX] %
- **Crashes:** [TOTAL SAVED] saved ([TOTAL UNIQUE AFTER TRIAGE] unique after triage)
- **Hangs:** [TOTAL SAVED] saved

| Instance | Execs/s | Total execs | Own finds | Imported | Saved crashes | Saved Hangs | Stability | 
|:---------|:--------|:------------|:----------|:---------|:--------------|:------------|:----------|
| `name`   | ...     | ...         | ...       | ...      | ...           | ...         | ... %     |

## Findings

### [VULN CVE / NUMBER] - [LABEL]

[QUICK DESCRIPTION]

- **Type / Signal:** [TYPE, SIGNAL]
- **Location:** [LOCATION IN THE CODE]
- **Root cause:** [DESCRIPTION]
- **Fix:** [QUICK DESCRIPTION]
- **Note:** [QUICK REMARKS IF NEEDED]

## Personal notes

- [TAKEAWAYS / ANYTHING VALUABLE IF NEEDED]
