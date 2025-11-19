In this wiki page, we will execute the same benchmark on different architectures and compare results to perf and native performance tool (intel vtune, amd uprof etc.) to demonstrate how accurate OPTKIT is.
Here is a clean, Markdown-ready rewrite:

---

This example mirrors the one in [[optkit-api-example](https://github.com/Osmanyasal/OPTKIT/wiki/OPTKIT%E2%80%90API#performance-analysis-results)](https://github.com/Osmanyasal/OPTKIT/wiki/OPTKIT%E2%80%90API#performance-analysis-results), but because `perf` measures the entire program, the patched section is commented out first and the original section is measured independently afterward.

From the measurements:

* **Original:**
  `756410213 / 19351635598 * 1000 = 39.08 MPKI`

* **Patched:**
  `185005862 / 9718493937 * 1000 = 19.03 MPKI`

These values closely match OptKit’s own report:

* **Original:** 41.54 MPKI
* **Optimized:** 18.99 MPKI

---


<img width="1117" height="393" alt="image" src="https://github.com/user-attachments/assets/69bd5776-0615-4a35-b1f1-10d2bb19ab75" />
<img width="1117" height="393" alt="image" src="https://github.com/user-attachments/assets/815f55b6-7169-4dcc-9b0c-9991a793f915" />

likewise l2 and l3 is also given
