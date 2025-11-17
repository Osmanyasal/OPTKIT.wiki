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
  
Each utility is automatically built locally and linked during compilation except msr-safe which requires admin priviledges to load the module and mrs\_allowlist under `/dev/cpu/msr_allowlist`. 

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
- **Memory**: Memory info

The functionality of OPTKIT depends on its utility programs, as outlined above.

## OPTKIT API

**OPTKIT** provides C-style macros with default configurations that cover the most common performance monitoring scenarios. All macros are prefixed with `OPTKIT`.

**OPTKIT** is structured based on the RAII principle.  **Energy**, **Performance**, and **Collector** macros perform measurements starting from the point they're defined and continue until the end of their enclosing scope. After the scope ends, results are automatically written to an output file.

- **Frequency macros** are *immediate*: they take effect as soon as they're invoked.
  - Changing **CPU frequency** typically takes ~1 ms.
  - Adjusting **GPU frequency** may take longer — usually between 5 ms and 200 ms, depending on the GPU.

Often, **OPTKIT** uses the `perf_event_open` kernel call to monitor both PMC (performance monitoring counters) and RAPL (energy consumption). By default, it is configured to monitor **only the current program**, explicitly excluding kernel events.

Additionally, if the monitoring thread (the one that calls `perf_event_open`) spawns new threads, OPTKIT is set up to automatically monitor these child threads as well and aggregate their results at the end of the measurement.

However, to provide more flexibility and support a wider range of use cases, **OPTKIT** also supports `msr-safe` for direct access to CPU **Model-Specific Registers (MSRs)**.

Using `msr-safe` allows OPTKIT to read and write MSRs safely without requiring elevated privileges or risking system stability. This approach is particularly useful for collecting low-level hardware performance data that may not be accessible through `perf_event_open`.

**Also note:** *msr-safe* provides system-wide access since it interacts directly with the CPU registers. Because *msr-safe* operates outside the OS and kernel context, it cannot limit monitoring to just a single program. Instead, it performs system-wide event counting, meaning that other running programs also contribute to the measurements.

This behavior is similar to using the command `perf stat -a`, which collects performance data across the entire system.

By combining both `perf_event_open` and `msr-safe`, OPTKIT offers a comprehensive toolkit for performance and energy monitoring across diverse hardware platforms and configurations, giving users the best of both worlds in terms of accuracy and ease of use.

```cpp
#include <optkit.hh>
int main(){ 
  
    OPTKIT_INIT();  // it will create json files for each block and prints results there.
    OPTKIT_INIT(false); // it won't create json files, prints std::cout instead
    
    // ****** CPU Energy Monitoring ********* //
    OPTKIT_CPU_ENERGY("block_name"); 
    
    // ****** PMU Event Monitoring ********* //
    OPTKIT_CPU_EVENTS("block_name", optkit::metrics::performance::cpu_metrics::*);
    OPTKIT_CPU_EVENTS("block_name", optkit::metrics::performance::cpu_metrics::*);
    OPTKIT_CPU_BLOCK_EVENTS("block_name", optkit::metrics::performance::cpu_metrics::*);

    // ****** GPU Event Monitoring ********* //
    OPTKIT_GPU_EVENTS("block_name", optkit::metrics::performance::gpu_metrics::*);

    // ****** GPU Energy Monitoring ******** //
    OPTKIT_GPU_ENERGY_EVENTS("block_name");
    OPTKIT_GPU_ENERGY_EVENTS_WITH_METRICS("block_name", optkit::metrics::energy::gpu_metrics::*);

    // ****** DISK Event Monitoring ********* //
    OPTKIT_DISK_EVENTS("block_name");
    OPTKIT_DISK_EVENTS_WITH_METRICS("block_name", optkit::metrics::disk::core_metrics::*);

    // ****** Temperature Monitoring ********* //
    OPTKIT_GPU_TEMPERATURE_EVENTS("block_name");
    OPTKIT_HWMON_TEMPERATURE_EVENTS("block_name"); 
    
    // ****** Frequency Setting ********* //
    OPTKIT_SET_CPU_FREQUENCY(core_freq, uncore_freq, socket);
    OPTKIT_SET_CPU_CORE_FREQUENCY(frequency, socket);
    OPTKIT_SET_CPU_UNCORE_FREQUENCY(frequency, socket);

    OPTKIT_RESET_CPU_FREQUENCY(socket);
    OPTKIT_RESET_CPU_CORE_FREQUENCY(socket);
    OPTKIT_RESET_CPU_UNCORE_FREQUENCY(socket);   

    OPTKIT_SET_GPU_FREQUENCY(core_freq, uncore_freq, socket);
    OPTKIT_SET_GPU_CORE_FREQUENCY(frequency, socket);
    OPTKIT_SET_GPU_UNCORE_FREQUENCY(frequency, socket);

    OPTKIT_RESET_GPU_FREQUENCY(socket);
    OPTKIT_RESET_GPU_CORE_FREQUENCY(socket);
    OPTKIT_RESET_GPU_UNCORE_FREQUENCY(socket);   
    

    // ****** Queries ********* //
    optkit::Query::*; 
    optkit::gpu::Query::*; 
    optkit::pmu::cpu::Query::*
    optkit::frequency::cpu::Query::*
    optkit::frequency::gpu::Query::*
}
```

### Supported Metrics in OPTKIT

This document lists all currently supported performance and energy metrics in **OptKit**.  
Each metric is implemented via a `MetricBuilder<T>` function and categorized by domain. Althoguh we support many important metrics, users of the library are free to implement their own metrics and pass to a Profiler.

```cpp
// ✅ Example: MetricBuilder to build IPC metric for intel architectures.
static const MetricBuilder<uint64_t> &ipc()
{
    static const MetricBuilder<uint64_t> metric = []
    {
        std::string inst_retired_name = to_string(CoreEvents::INST_RETIRED);
        std::string unhalted_core_cycles_name = to_string(CoreEvents::UNHALTED_CORE_CYCLES);

        return MetricBuilder<uint64_t>{}
            .add(inst_retired_name, intel::EventMapper::get(CoreEvents::INST_RETIRED)) // event_name -- event_code
            .add(unhalted_core_cycles_name, intel::EventMapper::get(CoreEvents::UNHALTED_CORE_CYCLES))
            .build("ipc", [inst_retired_name, unhalted_core_cycles_name](const std::unordered_map<std::string, uint64_t> &counts) -> double
                    {
                    uint64_t inst_retired = get_event_count(counts,inst_retired_name);
                    uint64_t unhalted_core_cycles = get_event_count(counts,unhalted_core_cycles_name);

                    if (unhalted_core_cycles == 0)
                            return std::numeric_limits<double>::quiet_NaN();
                    return static_cast<double>(inst_retired) / static_cast<double>(unhalted_core_cycles); });
    }();
    return metric;
}
```

---

### CPU Utilization

| Metric | Description |
|--------|--------------|
| **cpu_max_capacity_based_utilization** | `100 * (UNHALTED_CLK_CYCLES / (OPTKIT_ENV_CPU_TOTAL_LOGICAL_CPUS * max_freq_khz * 1000 * duration_sec))` — CPU utilization normalized by maximum frequency and logical cores. |

---

### Cache Metrics

| Metric | Description |
|--------|--------------|
| **l1_mpki** | `1000 * L1_MISSES / INST_RETIRED` — L1 cache true misses per kilo instruction. |
| **l2_mpki** | `1000 * L2_MISSES / INST_RETIRED` — L2 cache true misses per kilo instruction. |
| **l3_mpki** | `1000 * L3_MISSES / INST_RETIRED` — L3 cache true misses per kilo instruction. |
| **l1_hit_ratio** | `100 * (L1_CACHE_ACCESSES - L1_MISSES) / L1_CACHE_ACCESSES` — L1 cache hit ratio. |
| **l2_hit_ratio** | `100 * (L2_CACHE_ACCESSES - L2_MISSES) / L2_CACHE_ACCESSES` — L2 cache hit ratio. |
| **l3_hit_ratio** | `100 * (L3_CACHE_ACCESSES - L3_MISSES) / L3_CACHE_ACCESSES` — L3 cache hit ratio. |

---

### Branch Metrics

| Metric | Description |
|--------|--------------|
| **branch_mispr_ratio** | `BR_MISP_RETIRED.ALL_BRANCHES / BR_INST_RETIRED.ALL_BRANCHES` — Ratio of all branches that mispredict. |

---

### TLB Metrics

| Metric | Description |
|--------|--------------|
| **itlb_mpki** | `1000 * ITLB_MISSES.WALK_COMPLETED / INST_RETIRED` — ITLB miss per kilo instruction. |
| **dtlb_mpki** | `1000 * DTLB_MISSES.WALK_COMPLETED / INST_RETIRED` — DTLB miss per kilo instruction. |
| **tlb_mpki** | `1000 * TLB_MISSES.WALK_COMPLETED / INST_RETIRED` — Combined TLB MPKI. |

---

### Latency & Parallelism

| Metric | Description |
|--------|--------------|
| **load_miss_latency** | `L1D_PEND_MISS.PENDING / MEM_LD_COMPLETED.L1_MISS_ANY` — Average latency for L1 D-cache miss demand load operations (in core cycles). |
| **ilp** | `UOPS_EXECUTED.THREAD / ((is_smt_enabled? 2 : 1 ) * UOPS_EXECUTED.CORE_CYCLES_GE1)` — Instruction-level parallelism per core. |
| **mlp** | `L1D_PEND_MISS.PENDING / L1D_PEND_MISS.PENDING_CYCLES` — Memory-level parallelism per thread. |

---

### DRAM Bandwidth

| Metric | Description |
|--------|--------------|
| **dram_bandwidth_gbs** | `(64 * (RD + WR)) / (Time * 1GB)` — DRAM bandwidth in GB/s. |

---

### Instruction-per-Event Metrics

| Metric | Description |
|--------|--------------|
| **ipc** | `INST_RETIRED / UNHALTED_CLK_CYCLES` — Instructions per cycle. |
| **ip_call** | `INST_RETIRED / BR_INST_RETIRED.NEAR_CALL` — Instructions per near call. |
| **ip_branch** | `INST_RETIRED / BR_INST_RETIRED.ALL_BRANCHES` — Instructions per branch. |
| **ip_mem_load** | `INST_RETIRED / MEM_INST_RETIRED.ALL_LOADS_PS` — Instructions per memory load. |
| **ip_mem_store** | `INST_RETIRED / MEM_INST_RETIRED.ALL_STORES_PS` — Instructions per memory store. |
| **ip_mispredict** | `INST_RETIRED / BR_MISP_RETIRED.ALL_BRANCHES` — Instructions per misprediction. |

---

### Floating-Point & Vector Metrics

| Metric | Description |
|--------|--------------|
| **ip_flop** | Instructions per FP operation. |
| **ip_avx_any_flop** | Instructions per vector floating point operation. |
| **gflops** | GFLOPs per second — floating point performance. |
| **ai** | FLOP/Byte — arithmetic intensity. |
| **ip_arith_scalar_sp** | Instructions per scalar single-precision FP op. |
| **ip_arith_scalar_dp** | Instructions per scalar double-precision FP op. |
| **ip_arith_avx128** | Instructions per 128-bit vector FP op. |
| **ip_arith_avx256** | Instructions per 256-bit vector FP op. |
| **ip_arith_avx512** | Instructions per 512-bit vector FP op. |
| **ip_arith_vector_any** | Instructions per vector FP op (any width). |
| **scalarp_arith_vector** | Scalar FP per vector FP operation. |

---

### Software Prefetch

| Metric | Description |
|--------|--------------|
| **ip_swpf** | `INST_RETIRED / SW_PREFETCH_ACCESS.T0:u0xF` — Instructions per software prefetch. |

---

### Topdown (Pipeline Utilization) — Level 1

| Metric | Description |
|--------|--------------|
| **frontend_bound** | Fraction of slots not delivered by frontend. |
| **bad_speculation** | Fraction of slots wasted due to speculation. |
| **backend_bound** | Fraction of slots where backend could not accept µops. |
| **retiring** | Fraction of slots retired successfully. |
| **smt_contention** | Fraction of unused dispatch slots due to SMT contention. |

---

### Topdown — Level 2

| Metric | Description |
|--------|--------------|
| **frontend_bound_latency** | Portion of FrontendBound due to cache/TLB latency. |
| **frontend_bound_bw** | Portion of FrontendBound due to decode/queue bandwidth limits. |
| **bad_speculation_mispredicts** | Portion of BadSpeculation from branch mispredicts. |
| **bad_speculation_pipeline_restarts** | Portion of BadSpeculation from pipeline clears. |
| **backend_bound_memory** | Portion of BackendBound due to memory issues. |
| **backend_bound_cpu** | Portion of BackendBound due to core (non-memory) issues. |
| **retiring_fastpath** | Portion of Retiring serviced via fast-path execution. |
| **retiring_microcode** | Portion of Retiring from microcode or complex assists. |

---

### Aggregated & Composite Metrics

| Metric | Description |
|--------|--------------|
| **all_mpki** | Combined MPKI across all cache levels. |
| **all_cache_hit_ratio** | Combined cache hit ratios. |
| **all_stlb_mpki** | Aggregated STLB MPKI. |
| **all_latency_and_parallelism** | Combined latency and parallelism metrics. |
| **all_dram_bandwidth** | Combined DRAM bandwidth metrics. |
| **all_ip_metrics** | Combined instruction-per-event metrics. |
| **all_branch_metrics** | Combined branch metrics. |
| **carm** | Cache-Aware Roofline Model metric set. |
| **topdown_l1** | Aggregated L1 topdown metrics. |
| **topdown_l2_fe** | L2 frontend metrics. |
| **topdown_l2_be** | L2 backend metrics. |
| **topdown_l2_retiring** | L2 retiring subset. |
| **topdown_l2_bad_spec** | L2 bad speculation subset. |
| **topdown_l2** | Full L2 topdown view. |
| **all_topdown** | Combined Topdown (L1 + L2). |
| **all_metrics** | Full OptKit metric set (all categories). |

---