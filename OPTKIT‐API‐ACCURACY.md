In this wiki page, we will execute the same benchmarks on different architectures and compare results to perf and native performance tool (intel vtune, amd uprof etc.) when possible to demonstrate how accurate OPTKIT is.

For Comparison, [NAS-OMP](https://www.nas.nasa.gov/software/npb.html) **is,ep,cg,mg and ft** benchmarks are selected

---
# AMD ZEN4 

Neofetch output of the machine executed is given below.

| Category | Details |
| :--- | :--- |
| **OS** | Ubuntu 24.04.3 LTS x86_64 |
| **Host** | MS-7E51 1.0 |
| **Kernel** | 6.14.0-37-generic |
| **Uptime** | 3 days, 1 hour, 6 mins |
| **Packages** | 2765 (dpkg), 20 (snap) |
| **Shell** | bash 5.2.21 |
| **Resolution** | 2560x1440, 1080x1920 |
| **DE** | GNOME 46.0 |
| **WM / Theme** | Mutter / Adwaita |
| **Theme / Icons** | Yaru-dark / Yaru [GTK2/3] |
| **Terminal** | x-terminal-emul |
| **CPU** | AMD Ryzen 9 7950X (32) @ 5.449GHz |
| **GPU 1** | NVIDIA GeForce RTX 5080 |
| **GPU 2** | AMD ATI 71:00.0 Raphael |
| **Memory** | 10037MiB / 63341MiB |

*** 


## IS Bench
IS - Integer Sort, **random memory access**

### Linux perf output

`perf stat -M PipelineL1 ./is.C.x`

| Raw Count        | Event Name                                   | Percentage / Category        | Time Scaling |
| :---             | :---                                         | :---                         | :---         |
| 79,459,860,366   | `de_src_op_disp.all`                         | 0.0% **Bad Speculation**     | (24.98%)     |
| 157,148,659,952  | `ls_not_halted_cyc`                          | 8.4% **Retiring**            | (24.98%)     |
| 79,209,156,424   | `ex_ret_ops`                                 | —                            | (24.98%)     |
| 154,169,127,811  | `de_no_dispatch_per_slot.smt_contention`     | 16.3% **SMT Contention**     | (25.00%)     |
| 157,164,937,644  | `ls_not_halted_cyc`                          | —                            | (25.00%)     |
| 64,393,095,292   | `de_no_dispatch_per_slot.no_ops_from_frontend` | 6.8% **Frontend Bound**    | (25.03%)     |
| 157,185,245,123  | `ls_not_halted_cyc`                          | —                            | (25.03%)     |
| 644,399,656,510  | `de_no_dispatch_per_slot.backend_stalls`     | 68.3% **Backend Bound**      | (24.99%)     |
| 157,184,396,515  | `ls_not_halted_cyc`                          | —                            | (24.99%)     |

### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./is.C.x`

| Metric Name       | Value (%) | Data Type | Type   |
| :---              | :---      | :---      | :---   |
| **Frontend Bound**   | 5.06%    | double    | metric |
| **SMT Contention**   | 17.73%   | double    | metric |
| **Backend Bound**    | 69.11%   | double    | metric |
| **Retiring**         | 8.24%    | double    | metric |
| **Bad Speculation**  | 0.02%    | double    | metric |

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/73353a74-c998-47af-a96a-fb0b9935587d" />
<img width="1000" height="640" alt="carm_roofline_AVX2" src="https://github.com/user-attachments/assets/58e8b3fa-c48f-4d59-8e05-c0fd36ababd3" />


***

## MG Bench

MG - Multi-Grid on a sequence of meshes, long- and short-distance communication, **memory intensive**

### Linux perf output

`perf stat -M PipelineL1 ./mg.C.x`

| Raw Count | Event Name | Percentage / Category | Time Scaling |
| :--- | :--- | :--- | :--- |
| 302,003,605,324 | `de_src_op_disp.all` | 0.0% **Bad Speculation** | (25.00%) |
| 1,879,463,387,099 | `ls_not_halted_cyc` | 2.7% **Retiring** | (25.00%) |
| 300,943,668,690 | `ex_ret_ops` | — | (25.00%) |
| 882,812,781,709 | `de_no_dispatch_per_slot.smt_contention` | 7.8% **SMT Contention** | (25.00%) |
| 1,879,184,506,287 | `ls_not_halted_cyc` | — | (25.00%) |
| 358,444,526,804 | `de_no_dispatch_per_slot.no_ops_from_frontend` | 3.2% **Frontend Bound** | (24.99%) |
| 1,879,975,614,921 | `ls_not_halted_cyc` | — | (24.99%) |
| 9,742,230,915,115 | `de_no_dispatch_per_slot.backend_stalls` | 86.4% **Backend Bound** | (25.00%) |
| 1,880,029,819,619 | `ls_not_halted_cyc` | — | (25.00%) |

### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./mg.C.x`

| Metric Name | Value (%) | Data Type | Type |
| :--- | :--- | :--- | :--- |
| **Backend Bound** | 85.83% | double | metric |
| **SMT Contention** | 9.75% | double | metric |
| **Retiring** | 2.69% | double | metric |
| **Frontend Bound** | 1.91% | double | metric |
| **Bad Speculation** | 0.02% | double | metric |

`optkit-cli stat --bench core-scaling -m topdown_l2_be -- ./mg.C.x`

| Metric Name        | Value (%) | Data Type | Type   |
| :---               | :---      | :---      | :---   |
| **Backend Bound Memory** | 76.97%   | double    | metric |
| **Backend Bound CPU**    | 8.87%    | double    | metric |

`optkit-cli report */*`

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/26bbf702-0311-42cd-8be4-0c5ccec7fa2c" />


`optkit-cli stat --bench core-scaling -m carm -- ./mg.C.x`

`optkit-cli report */*`

<img width="1000" height="640" alt="carm_roofline_AVX2" src="https://github.com/user-attachments/assets/1a4d6580-4b81-411a-bab6-29a38577495d" />

***


## EP Bench

EP - Embarrassingly Parallel

### Linux perf output

`perf stat -M PipelineL1 ./ep.C.x`

| Raw Count        | Event Name                                   | Percentage / Category        | Time Scaling |
| :---             | :---                                         | :---                         | :---         |
| 519,941,532,801  | `de_src_op_disp.all`                         | 4.1% **Bad Speculation**     | (25.02%)     |
| 285,890,808,436  | `ls_not_halted_cyc`                          | 26.2% **Retiring**           | (25.02%)     |
| 449,189,989,551  | `ex_ret_ops`                                 | —                            | (25.02%)     |
| 575,077,821,606  | `de_no_dispatch_per_slot.smt_contention`     | 33.5% **SMT Contention**     | (24.99%)     |
| 285,924,223,612  | `ls_not_halted_cyc`                          | —                            | (24.99%)     |
| 111,258,834,547  | `de_no_dispatch_per_slot.no_ops_from_frontend` | 6.5% **Frontend Bound**    | (25.00%)     |
| 285,995,464,055  | `ls_not_halted_cyc`                          | —                            | (25.00%)     |
| 510,464,581,187  | `de_no_dispatch_per_slot.backend_stalls`     | 29.8% **Backend Bound**      | (25.00%)     |
| 285,971,546,170  | `ls_not_halted_cyc`                          | —                            | (25.00%)     |

### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./ep.C.x`

| Metric Name       | Value (%) | Data Type | Type   |
| :---              | :---      | :---      | :---   |
| **Frontend Bound**   | 6.25%    | double    | metric |
| **SMT Contention**   | 32.85%   | double    | metric |
| **Backend Bound**    | 30.67%   | double    | metric |
| **Retiring**         | 26.07%   | double    | metric |
| **Bad Speculation**  | 4.23%    | double    | metric |

`optkit-cli --bench core-scaling -m carm-- ./mg.C.x`

`optkit-cli report */*`

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/e8e506fb-a2d8-434a-a2cb-459e490d0442" />
<img width="1000" height="640" alt="carm_roofline_AVX2" src="https://github.com/user-attachments/assets/3f0cdf78-6a1b-4846-b398-161a3aa44978" />



## CG Bench

CG - Conjugate Gradient, **irregular memory access and communication**

### Linux perf output

`perf stat -M PipelineL1 ./mg.C.x`

| Raw Count        | Event Name                                   | Percentage / Category        | Time Scaling |
| :---             | :---                                         | :---                         | :---         |
| 679,787,438,259  | `de_src_op_disp.all`                         | 0.1% **Bad Speculation**     | (24.99%)     |
| 2,475,638,180,691| `ls_not_halted_cyc`                          | 4.5% **Retiring**            | (24.99%)     |
| 666,172,903,199  | `ex_ret_ops`                                 | —                            | (24.99%)     |
| 1,794,140,394,836| `de_no_dispatch_per_slot.smt_contention`     | 12.1% **SMT Contention**     | (25.00%)     |
| 2,475,699,976,887| `ls_not_halted_cyc`                          | —                            | (25.00%)     |
| 543,204,734,300  | `de_no_dispatch_per_slot.no_ops_from_frontend` | 3.7% **Frontend Bound**    | (25.00%)     |
| 2,476,122,583,138| `ls_not_halted_cyc`                          | —                            | (25.00%)     |
| 11,838,034,389,245| `de_no_dispatch_per_slot.backend_stalls`    | 79.7% **Backend Bound**      | (25.00%)     |
| 2,476,118,486,450| `ls_not_halted_cyc`                          | —                            | (25.00%)     |

### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./mg.C.x`

| Metric Name       | Value (%) | Data Type | Type   |
| :---              | :---      | :---      | :---   |
| **Frontend Bound**   | 3.20%    | double    | metric |
| **SMT Contention**   | 13.32%   | double    | metric |
| **Backend Bound**    | 79.03%   | double    | metric |
| **Retiring**         | 4.41%    | double    | metric |
| **Bad Speculation**  | 0.08%    | double    | metric |

`optkit-cli report */*`

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/c25fe907-93c0-4b82-bc40-69109d89e56d" />

`optkit-cli stat --bench core-scaling -m carm -- ./mg.C.x`

`optkit-cli report */*`

<img width="1000" height="640" alt="carm_roofline_AVX2" src="https://github.com/user-attachments/assets/e9bdc1ec-b8dd-4b16-8fdc-7270cdc1c409" />

***
# Intel ICL (IceLake)

| Field                   | Value                                          |
| :---                    | :---                                           |
| **Architecture**        | x86_64                                         |
| **CPU op-mode(s)**      | 32-bit, 64-bit                                 |
| **Byte Order**          | Little Endian                                  |
| **CPU(s)**              | 64                                             |
| **On-line CPU(s)**      | 0-63                                           |
| **Thread(s) per core**  | 1                                              |
| **Core(s) per socket**  | 32                                             |
| **Socket(s)**           | 2                                              |
| **NUMA node(s)**        | 2                                              |
| **Vendor ID**           | GenuineIntel                                   |
| **CPU family**          | 6                                              |
| **Model**               | 106                                            |
| **Model name**          | Intel(R) Xeon(R) Gold 6338 CPU @ 2.00GHz       |
| **Stepping**            | 6                                              |
| **CPU MHz**             | 2000.000                                       |
| **CPU max MHz**         | —                                              |
| **CPU min MHz**         | —                                              |
| **BogoMIPS**            | 4000.00                                        |
| **Virtualization**      | —                                              |
| **L1d cache**           | 48K                                            |
| **L1i cache**           | 32K                                            |
| **L2 cache**            | 1280K                                          |
| **L3 cache**            | 49152K                                         |
| **NUMA node0 CPU(s)**   | 0-31                                           |
| **NUMA node1 CPU(s)**   | 32-63                                          |


## IS Bench
IS - Integer Sort, **random memory access**

### Linux perf output

`perf stat ./is.C.x`

| Raw Count        | Event Name              | Comment |
| :---             | :---                    | :---    |
| 34,145.39 ms     | `task-clock`            | 31.840 CPUs utilized |
| 93               | `context-switches`      | 2.724 /sec |
| 0                | `cpu-migrations`        | 0.000 /sec |
| 2,355            | `page-faults`           | 68.970 /sec |
| 88,571,612,560   | `cycles`                | 2.594 GHz |
| 64,436,631,191   | `instructions`          | 0.73 insn per cycle |
| 6,544,959,144    | `branches`              | 191.679 M/sec |
| 225,494          | `branch-misses`         | 0.00% of all branches |
| 442,858,062,800  | `slots`                 | 12.970 G/sec |
| 72,210,262,630   | `topdown-retiring`      | 16.3% retiring |
| 5,645,657,219    | `topdown-bad-spec`      | 1.3% bad speculation |
| 3,097,948,296    | `topdown-fe-bound`      | 0.7% frontend bound |
| 362,263,737,620  | `topdown-be-bound`      | 81.7% backend bound |
 
### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./is.C.x`

| Metric Name          | Value (%)   | Data Type | Type   |
| :---                 | :---        | :---      | :---   |
| **Backend Bound**    | 84.91%      | double    | metric |
| **Frontend Bound**   | 0.78%       | double    | metric |
| **Bad Speculation**  | 0.16%       | double    | metric |
| **Retiring**         | 14.15%      | double    | metric |

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/32c819d1-5553-4c8d-86df-d71bf78430fe" />



***

## MG Bench

MG - Multi-Grid on a sequence of meshes, long- and short-distance communication, **memory intensive**

### Linux perf output

`perf stat ./mg.C.x`

| Raw Count              | Event Name              | Comment |
| :---                   | :---                    | :---    |
| 127,306.11 ms          | `task-clock`            | 31.946 CPUs utilized |
| 345                    | `context-switches`      | 2.710 /sec |
| 0                      | `cpu-migrations`        | 0.000 /sec |
| 9,335                  | `page-faults`           | 73.327 /sec |
| 330,215,679,474        | `cycles`                | 2.594 GHz |
| 245,097,442,886        | `instructions`          | 0.74 insn per cycle |
| 14,844,600,587         | `branches`              | 116.606 M/sec |
| 40,311,357             | `branch-misses`         | 0.27% of all branches |
| 1,651,078,397,370      | `slots`                 | 12.969 G/sec |
| 225,723,709,132        | `topdown-retiring`      | 13.6% retiring |
| 37,629,803,005         | `topdown-bad-spec`      | 2.3% bad speculation |
| 17,667,640,443         | `topdown-fe-bound`      | 1.1% frontend bound |
| 1,379,041,033,626      | `topdown-be-bound`      | 83.1% backend bound |


### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./mg.C.x`

| Metric Name          | Value (%) | Data Type | Type   |
| :---                 | :---      | :---      | :---   |
| **Backend Bound**    | 86.65%    | double    | metric |
| **Frontend Bound**   | 1.08%     | double    | metric |
| **Bad Speculation**  | 0.17%     | double    | metric |
| **Retiring**         | 12.10%    | double    | metric |


`optkit-cli report */*`

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/30a813da-a27b-43d1-ac0d-e6a4c75583e4" />


***


## EP Bench

EP - Embarrassingly Parallel

### Linux perf output

`perf stat ./ep.C.x`

| Raw Count              | Event Name              | Comment |
| :---                   | :---                    | :---    |
| 221,543.09 ms          | `task-clock`            | 31.802 CPUs utilized |
| 474                    | `context-switches`      | 2.140 /sec |
| 2                      | `cpu-migrations`        | 0.009 /sec |
| 39,560                 | `page-faults`           | 178.566 /sec |
| 574,931,877,396        | `cycles`                | 2.595 GHz |
| 646,404,249,146        | `instructions`          | 1.12 insn per cycle |
| 72,404,053,848         | `branches`              | 326.817 M/sec |
| 5,174,103,923          | `branch-misses`         | 7.15% of all branches |
| 2,874,659,386,980      | `slots`                 | 12.976 G/sec |
| 664,368,762,427        | `topdown-retiring`      | 22.9% retiring |
| 1,191,775,414,209      | `topdown-bad-spec`      | 41.1% bad speculation |
| 154,223,939,245        | `topdown-fe-bound`      | 5.3% frontend bound |
| 886,990,787,071        | `topdown-be-bound`      | 30.6% backend bound |


### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./ep.C.x`

| Metric Name          | Value (%) | Data Type | Type   |
| :---                 | :---      | :---      | :---   |
| **Backend Bound**    | 40.28%    | double    | metric |
| **Frontend Bound**   | 4.62%     | double    | metric |
| **Bad Speculation**  | 35.45%    | double    | metric |
| **Retiring**         | 19.64%    | double    | metric |

 
`optkit-cli report */*`
 
<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/f5a65818-1dbc-4268-ae5f-b19a17747495" />



## CG Bench

CG - Conjugate Gradient, **irregular memory access and communication**

### Linux perf output

`perf stat ./cg.C.x`

| Raw Count              | Event Name              | Comment |
| :---                   | :---                    | :---    |
| 241,450.03 ms          | `task-clock`            | 31.798 CPUs utilized |
| 453                    | `context-switches`      | 1.876 /sec |
| 0                      | `cpu-migrations`        | 0.000 /sec |
| 13,232                 | `page-faults`           | 54.802 /sec |
| 616,222,621,406        | `cycles`                | 2.552 GHz |
| 677,645,524,747        | `instructions`          | 1.10 insn per cycle |
| 99,846,361,370         | `branches`              | 413.528 M/sec |
| 505,061,304            | `branch-misses`         | 0.51% of all branches |
| 3,081,113,107,030      | `slots`                 | 12.761 G/sec |
| 551,284,384,420        | `topdown-retiring`      | 17.8% retiring |
| 146,484,840,781        | `topdown-bad-spec`      | 4.7% bad speculation |
| 64,116,102,764         | `topdown-fe-bound`      | 2.1% frontend bound |
| 2,342,901,804,493      | `topdown-be-bound`      | 75.5% backend bound |


### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./cg.C.x`

| Metric Name          | Value (%) | Data Type | Type   |
| :---                 | :---      | :---      | :---   |
| **Backend Bound**    | 40.28%    | double    | metric |
| **Frontend Bound**   | 4.62%     | double    | metric |
| **Bad Speculation**  | 35.45%    | double    | metric |
| **Retiring**         | 19.64%    | double    | metric |



`optkit-cli report */*`
 
<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/2fccc7ac-9599-48df-b541-0ca525c08d15" />




***

# Intel SKL (Skylake)

`lscpu` output of the system is given below

| Field              | Value                                      |
| :---               | :---                                       |
| **Architecture**   | x86_64                                     |
| **CPU op-mode(s)** | 32-bit, 64-bit                             |
| **Byte Order**     | Little Endian                              |
| **CPU(s)**         | 36                                         |
| **On-line CPU(s)** | 0-35                                       |
| **Thread(s) per core** | 1                                     |
| **Core(s) per socket** | 18                                    |
| **Socket(s)**      | 2                                          |
| **NUMA node(s)**   | 2                                          |
| **Vendor ID**      | GenuineIntel                               |
| **CPU family**     | 6                                          |
| **Model**          | 85                                         |
| **Model name**     | Intel(R) Xeon(R) Gold 6240 CPU @ 2.60GHz   |
| **Stepping**       | 7                                          |
| **CPU MHz**        | 3300.000                                   |
| **CPU max MHz**    | 2601.0000                                  |
| **CPU min MHz**    | 1000.0000                                  |
| **BogoMIPS**       | 5200.00                                    |
| **Virtualization** | VT-x                                       |
| **L1d cache**      | 32K                                        |
| **L1i cache**      | 32K                                        |
| **L2 cache**       | 1024K                                      |
| **L3 cache**       | 25344K                                     |
| **NUMA node0 CPU(s)** | 0-17                                   |
| **NUMA node1 CPU(s)** | 18-35                                  |


## IS Bench
IS - Integer Sort, **random memory access**

### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./is.C.x`

| Metric Name       | Value (%) | Data Type | Type   |
| :---              | :---      | :---      | :---   |
| **Frontend Bound**   | 0.14%    | double    | metric |
| **Backend Bound**    | 81.14%   | double    | metric |
| **Retiring**         | 18.58%   | double    | metric |
| **Bad Speculation**  | 0.14%    | double    | metric |

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/5d6fca34-927f-434e-b0ae-839c4127f600" />



## MG Bench

MG - Multi-Grid on a sequence of meshes, long- and short-distance communication, **memory intensive**

### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./mg.C.x`

| Metric Name       | Value (%) | Data Type | Type   |
| :---              | :---      | :---      | :---   |
| **Frontend Bound**   | 0.75%    | double    | metric |
| **Backend Bound**    | 80.87%   | double    | metric |
| **Retiring**         | 17.97%   | double    | metric |
| **Bad Speculation**  | 0.41%    | double    | metric |

`optkit-cli report */*`

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/e34f54cd-f038-46ea-beba-51d53c92bf26" />


***


## EP Bench

EP - Embarrassingly Parallel

### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./ep.C.x`

| Metric Name       | Value (%) | Data Type | Type   |
| :---              | :---      | :---      | :---   |
| **Backend Bound**    | 31.58%   | double    | metric |
| **Frontend Bound**   | 6.30%    | double    | metric |
| **Bad Speculation**  | 23.20%   | double    | metric |
| **Retiring**         | 38.92%   | double    | metric |

`optkit-cli report */*`

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/a8f75f5a-34d9-4106-9848-7255c7de77c5" />



***

## CG Bench

CG - Conjugate Gradient, **irregular memory access and communication**

### OPTKIT output

`optkit-cli --bench core-scaling -m topdown_l1 -- ./cg.C.x`

| Metric Name       | Value (%) | Data Type | Type   |
| :---              | :---      | :---      | :---   |
| **Frontend Bound**   | 1.42%    | double    | metric |
| **Backend Bound**    | 82.05%   | double    | metric |
| **Retiring**         | 15.72%   | double    | metric |
| **Bad Speculation**  | 0.81%    | double    | metric |

`optkit-cli report */*`

<img width="1100" height="600" alt="topdown_blocksl1" src="https://github.com/user-attachments/assets/1bfb1660-4e19-4b55-a551-d4b9d273d807" />

***
