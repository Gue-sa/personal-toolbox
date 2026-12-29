# ALF++ : Out dir stats

Automatically retrieves some stats in order to complete [my report template](../../Templates/afl++/readme-template.md) more efficiently.

**Prerequisites:** copy-paste your AFL++ out dir as well as your raw and minimized seed corpus in a same parent dir.

**Usage:** `./out-stats.sh <parent dir path>`

```shell
#!/usr/bin/env bash

WORKDIR=${1:-}

# You may want to modify the following 3 vars
OUT_DIR_NAME="out"
RAW_CORPUS_DIR_NAME="raw_corpus"
MIN_CORPUS_DIR_NAME="min_corpus"



fmt() {
  local n
  n=$(LC_ALL=C printf "%.0f" "$1")
  echo "$n" | sed -E ":a; s/([0-9])([0-9]{3})($|,)/\1,\2\3/; ta"
}

add_floats() {
  awk -v a="$1" -v b="$2" 'BEGIN {printf "%.2f", a + b}'
}

gt_float() {
  awk -v a="$1" -v b="$2" 'BEGIN {exit !(a+0 > b+0)}'
}

os=$(uname -sr)
cpu=$(LC_ALL=C lscpu | awk -F': +' '/^Model name/ {print $2; exit}' | sed -E 's/$(R|TM)$//g; s/ CPU//; s/ @.*//; s/ (w\/|with) .*Graphics//')
mem_cap=$(awk '/^MemTotal/ {printf "%.1f GiB\n", $2/1024/1024}' /proc/meminfo)
mem_gen=$(sudo dmidecode -t memory | awk '/^\tType: .*DDR/ {print $2}' | sort -u)

runtime=0
tot_runtime=0
tot_exec_per_s=0
tot_execs=0
min_stability=100
max_stability=0
tot_saved_crashes=0
tot_saved_hangs=0

raw_corpus_len=$(find $WORKDIR/$RAW_CORPUS_DIR_NAME -mindepth 1 -maxdepth 1 -type f | wc -l)
min_corpus_len=$(find $WORKDIR/$MIN_CORPUS_DIR_NAME -mindepth 1 -maxdepth 1 -type f | wc -l)

stats_table=(
  "| Instance | Execs/s | Total execs | Own finds | Imported | Saved crashes | Saved Hangs | Stability |"
  "| :- | :- | :- | :- | :- | :- | :- | :- |"
)

for dir in $WORKDIR/$OUT_DIR_NAME/*; do
  instance=$(basename $dir)
  exec_per_s=$(awk '$1 == "execs_per_sec" {print $3}' $dir/fuzzer_stats)
  execs=$(awk '$1 == "execs_done" {print $3}' $dir/fuzzer_stats)
  own_finds=$(awk '$1 == "corpus_found" {print $3}' $dir/fuzzer_stats)
  imported=$(awk '$1 == "corpus_imported" {print $3}' $dir/fuzzer_stats)
  saved_crashes=$(awk '$1 == "saved_crashes" {print $3}' $dir/fuzzer_stats)
  saved_hangs=$(awk '$1 == "saved_hangs" {print $3}' $dir/fuzzer_stats)
  stability=$(awk '$1 == "stability" {print $3}' $dir/fuzzer_stats)
  stability=${stability%\%}

  stats_table+=("| $instance | $(fmt $exec_per_s) | $(fmt $execs) | $(fmt $own_finds) | $(fmt $imported) | $(fmt $saved_crashes) | $(fmt $saved_hangs) | $(fmt $stability) % |")

  run_time=$(awk '$1 == "run_time" {print $3}' $dir/fuzzer_stats)
  (( tot_runtime+=run_time ))
  if (( run_time > runtime )); then runtime=$run_time; fi

  tot_exec_per_s=$(add_floats $tot_exec_per_s $exec_per_s)
  (( tot_execs+=execs ))

  if gt_float $min_stability $stability; then min_stability=$stability; fi
  if gt_float $stability $max_stability; then max_stability=$stability; fi

  (( tot_saved_crashes+=saved_crashes ))
  (( tot_saved_hangs+=saved_hangs ))
done

echo "- **Environment:** $os | $cpu | $mem_cap $mem_gen"
echo "- **Fuzzer:** [NAME, VERSION]"
echo "- **Runtime:** $(printf '%dh %02dm %02ds\n' $((runtime / 3600)) $((runtime % 3600 / 60)) $((runtime % 60))) (cumulated: $(printf '%dh %02dm %02ds\n' $((tot_runtime / 3600)) $((tot_runtime % 3600 / 60)) $((tot_runtime % 60))))"
echo "- **Throughput:** $(fmt $tot_exec_per_s) exec/s ($(fmt $tot_execs) total execs)"
echo "- **Coverage:** [EDGES FOUND / MAP DENSITY] (afl-showmap -C)"
echo "- **Corpus:** $raw_corpus_len raw entries, $min_corpus_len minimized"
echo "- **Stability:** min: $(fmt $min_stability) %, max: $(fmt $max_stability) %"
echo "- **Crashes:** $tot_saved_crashes saved ([TOTAL UNIQUE AFTER TRIAGE] unique after triage)"
echo "- **Hangs:** $tot_saved_hangs saved"

echo ""

printf "%s\n" "${stats_table[@]}"
```
