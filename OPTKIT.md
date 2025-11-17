OPTKIT is a highly customizable C++11 library and toolset designed for measuring energy consumption, detecting performance bottlenecks, and tuning hardware parameters at runtime to improve overall energy efficiency. Its overhead remains low, primarily depending on the frequency of measurements and the number of monitored regions.

OPTKIT integrates seamlessly into the development workflow like any other library. It can assist developers during development by providing energy and performance bottleneck-related insights to guide code improvements and refactoring, or it can be embedded into production environments to dynamically optimize hardware settings for greater energy efficiency.

The library provides comprehensive monitoring capabilities for CPUs, GPUs, and I/O systems across multiple architectures including Intel, AMD, ARM, and NVIDIA platforms. It supports real-time frequency control, energy monitoring via RAPL, performance monitoring through PMU events, and includes a rich set of utility tools for performance analysis and optimization.


## Key Features

Each feature in OPTKIT is implemented using only a few classes, with numerous monitoring configurations available for each. While users can customize these settings as needed, OPTKIT provides C-style macros with default configurations that cover most common use cases.

OPTKIT uses the `perf_event_open` system call to monitor both PMU (Performance Monitoring Unit) events and RAPL energy metrics without needing additional *root* privileges, provided that global configurations are all set. It relies on:

- `perf_event_open` linux kernel call for both energy and performance monitoring.
- `libpfm4` for PMU-related queries and event code database
- `sysfs` for modifying CPU core frequencies it is necessary to have access to `/sys/devices/system/cpu/cpu*/cpufreq/**`
- `googletest` for comprehensive unit testing
- `spdlog` for advanced logging capabilities
- `python3` for various utility tools
- `msr-safe (optional)` library for direct CPU MSR access -- please install manually [check how to](https://github.com/LLNL/msr-safe)
- `carm-roofline (optional)` to get roofline limits [check how to](https://github.com/champ-hub/carm-roofline)
  
Each utility is automatically built locally and linked during compilation except carm-roofline and msr-safe which requires admin priviledges to load the module and mrs\_allowlist under `/dev/cpu/msr_allowlist`. 

**note:** users also need to update the msr_allowlist, they can find their list under `lib/msr-safe/allowlists`, they need to remove comment. `(0x620 for uncore frequency in intel cpus)`

### Architecture Support

- **CPU**: Intel, AMD, ARM
- **GPU**: NVIDIA, AMD

### Monitoring Capabilities

- **Energy**: RAPL-based energy monitoring for CPU and GPU
- **Performance**: PMU events monitoring with architecture-specific optimizations
- **Disk I/O**: Comprehensive disk performance profiling
- **Temperature**: CPU and GPU temperature monitoring
- **Frequency**: Real-time frequency monitoring and control 
