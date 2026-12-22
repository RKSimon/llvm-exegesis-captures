# llvm-exegesis-captures
LLVM Exegesis CPU/SchedModel Capture Data

## Adding a new uarch

To add a new uarch, run llvm-exegesis on the uarch of interest with
`-opcode-index=-1` in both latency mode and uops mode:

```bash
llvm-exegesis \
  --mode=latency \
  --opcode-index=-1 \
  --repetition-mode=min \
  --measurements-print-progress \
  --benchmarks-file=./<uarch name>/latency.yaml

llvm-exegesis \
  --mode=uops \
  --opcode-index=-1 \
  --repetition-mode=min \
  --measurements-print-progress \
  --benchmarks-file=./<uarch name>/uops.yaml
```

