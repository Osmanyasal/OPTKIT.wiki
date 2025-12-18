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
