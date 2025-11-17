`optkit-CLI` is cli counterparts of the OPTKIT library. It has similar semantics with `linux perf` tool.

Here's the building steps

```bash
make -j$(nproc) config=release optkit_static  # static lib of optkit
cd tools/optkit-cli; make -j $(nproc); alias optkit-cli=$(pwd)/optkit
```

### Features

```bash
optkit-cli - Performance and Energy Profiling & Optimization Tool

USAGE:
    optkit-cli <COMMAND> [OPTIONS] [-- <PROGRAM>]

COMMANDS:
    topology [cpu|gpu]              Show system topology
    list <TYPE> [cpu|gpu]           List available components
    stat [OPTIONS] -- <PROGRAM>     Run single-shot profiling (like perf stat)

TOPOLOGY:
    optkit-cli topology                 Show complete system topology
    optkit-cli topology cpu             Show CPU topology only
    optkit-cli topology gpu             Show GPU topology only

LIST:
    optkit-cli list [all|cpu|gpu]           List all PMU capabilities
    optkit-cli list [all|cpu|gpu] pmu       List available PMU info
    optkit-cli list [all|cpu|gpu] events    List available PMU events
    optkit-cli list [all|cpu|gpu] metrics   List available metrics

PROFILING (stat):
    Single execution profiling - runs program once and collects metrics
    
    optkit-cli stat -- <program>                                 Default profiling
    optkit-cli stat -e <event> -- <program>                      Profile specific event
    optkit-cli stat -m <metric> -- <program>                     Profile specific metric
    optkit-cli stat -e <event> -m <metric> -- <program>          Profile event + metric

BENCHMARKING (--bench):
    Multiple execution analysis - runs program multiple times with different configurations
    
    optkit-cli stat --bench freq-scaling -- <program>            Frequency scaling analysis
    optkit-cli stat --bench core-scaling -- <program>            Core scaling analysis 

    Options can be interleaved:
    optkit-cli stat --bench freq-scaling -e cycles -m ipc -- <program>
 
EXAMPLES:
    # Topology queries
    optkit-cli topology
    optkit-cli topology cpu
    optkit-cli topology gpu

    # List capabilities
    optkit-cli list all
    optkit-cli list cpu all
    optkit-cli list cpu events
    optkit-cli list cpu metrics
    optkit-cli list gpu all
    optkit-cli list gpu events
    optkit-cli list gpu metrics

    # Single-shot profiling (executes once)
    optkit-cli stat -- ./my_program
    optkit-cli stat -e cycles -e instructions -- ./app
    optkit-cli stat -m ipc -m cache-miss-rate -- ./benchmark

    # Benchmark analysis (executes multiple times)
    optkit-cli stat --bench freq-scaling -- ./compute_heavy
    optkit-cli stat --bench core-scaling -- ./parallel_app 

    # Interleaved options (benchmark + specific profiling)
    optkit-cli stat --bench freq-scaling -e cycles -m ipc -- ./program --input data.txt
    optkit-cli stat -e cache-misses -m energy --bench core-scaling -- ./app 

NOTE:
    - 'stat' without --bench <...>: Single execution, collects specified events/metrics
    - 'stat' with --bench <...>: Multiple executions with varying configurations
      (e.g., different frequencies or core counts)

```

### Examples of optkit-cli

