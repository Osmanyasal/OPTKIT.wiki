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

In the optkit/examples directory there is nas_bench suite which NPB3.4-OMP is executed on the following device

```bash
            .-/+oossssoo+/-.               XXXXXXXXXXXXXXXX 
        `:+ssssssssssssssssss+:`           ---------------- 
      -+ssssssssssssssssssyyssss+-         OS: Ubuntu 24.04.3 LTS x86_64 
    .ossssssssssssssssssdMMMNysssso.       Host: MS-7E51 1.0 
   /ssssssssssshdmmNNmmyNMMMMhssssss/      Kernel: 6.14.0-33-generic 
  +ssssssssshmydMMMMMMMNddddyssssssss+     Uptime: 6 days, 5 hours, 36 mins 
 /sssssssshNMMMyhhyyyyhmNMMMNhssssssss/    Packages: 2704 (dpkg), 17 (snap) 
.ssssssssdMMMNhsssssssssshNMMMdssssssss.   Shell: bash 5.2.21 
+sssshhhyNMMNyssssssssssssyNMMMysssssss+   Resolution: 2560x1440, 1080x1920 
ossyNMMMNyMMhsssssssssssssshmmmhssssssso   DE: GNOME 46.0 
ossyNMMMNyMMhsssssssssssssshmmmhssssssso   WM: Mutter 
+sssshhhyNMMNyssssssssssssyNMMMysssssss+   WM Theme: Adwaita 
.ssssssssdMMMNhsssssssssshNMMMdssssssss.   Theme: Yaru-dark [GTK2/3] 
 /sssssssshNMMMyhhyyyyhdNMMMNhssssssss/    Icons: Yaru [GTK2/3] 
  +sssssssssdmydMMMMMMMMddddyssssssss+     Terminal: x-terminal-emul 
   /ssssssssssshdmNNNNmyNMMMMhssssss/      CPU: AMD Ryzen 9 7950X (32) @ 5.883GHz 
    .ossssssssssssssssssdMMMNysssso.       GPU: AMD ATI 70:00.0 Raphael 
      -+sssssssssssssssssyyyssss+-         GPU: NVIDIA GeForce RTX 5080 
        `:+ssssssssssssssssss+:`           Memory: 12491MiB / 63341MiB 
            .-/+oossssoo+/-.
```

```
$ optkit-cli stat --bench core-scaling -m carm -- ./ep.C.x
$ optkit-cli report */*
```
<img width="900" height="500" alt="exec_time_per_core" src="https://github.com/user-attachments/assets/6db0418a-4dcc-451d-bfce-a5e0fcfb8d74" />

<img width="900" height="500" alt="carm_roofline_AVX2" src="https://github.com/user-attachments/assets/8e394274-3932-43a5-96f4-f980e114c1b1" />


Likewise for topdown
```
$ optkit-cli stat --bench core-scaling -m topdown_l1 -- ./ep.C.x
$ optkit-cli report */*
```
<img width="900" height="500" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/b90a5d12-71ae-4ff4-93c6-f62d7da8be0a" />

For frequency scaling, it automatically performs core-uncore scaling and generates EDP, Energy and Execution time heatmaps. Since this is an AMD device, it only scales the core frequency. According to that below has the EDP and execution time heatmaps
```
$ optkit-cli stat --bench freq-scaling -- ./ep.C.x
$ optkit-cli report */*
```

As can be seen, the most energy x time performant is at 3.8 GHz
<img width="1400" height="420" alt="heatmap_energy_pkg" src="https://github.com/user-attachments/assets/bce810d5-faea-43af-9456-716bfe2cdb31" />
<img width="1400" height="420" alt="heatmap_duration_ms" src="https://github.com/user-attachments/assets/3dcf1bf7-398f-474c-86e9-3beac9574705" />
<img width="1400" height="420" alt="heatmap_kilo_edp_pkg" src="https://github.com/user-attachments/assets/dfd4217c-3fef-474b-86d1-c006d2807eb3" />

