As root:
```
echo 1 > /proc/sys/kernel/perf_event_paranoid
```
As user:
```
ohelp # See the available events.

operf --events CPU_CLK_UNHALTED:100000,INST_RETIRED:100000,LLC_MISSES:100000,LLC_REFS:100000,BR_INST_RETIRED:100000,BR_MISS_PRED_RETIRED:100000 -- command args

opreport --symbols `which command`
```