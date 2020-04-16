As root:
```
echo 1 > /proc/sys/kernel/perf_event_paranoid
```
As user:
```
ohelp # See the available events.

# Intel
OPERF_EVENTS="CPU_CLK_UNHALTED:100000,INST_RETIRED:100000"
# AMD
OPERF_EVENTS="CPU_CLK_UNHALTED:100000,RETIRED_INSTRUCTIONS:100000"

# Run operf
operf --events $OPERF_EVENTS -- command args

# Print report
opreport --symbols `command-binary`
# Print report for libtool-built binary
libtool --mode=execute opreport --symbols `command-binary`
```