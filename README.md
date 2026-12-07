# lcsv — Hyper-fast parallel CSV parser & aggregator in LisaacΩ

**lcsv** is a zero-allocation, multi-threaded CSV parser and column aggregator written in **LisaacΩ** using its **COP (`-cop`)** actor model (8 active workers, zero manual locks) and `memchr` SIMD scanning.

---

## Benchmark Results

Measured on Windows (PowerShell `Measure-Command`) parsing & summing 1,000,000 rows (**32.3 MB CSV**):

| Tool | Rows | Time | Speedup vs Python |
| :--- | :---: | :---: | :---: |
| **Python `csv.reader`** *(C extension `_csv`)* | 1,000,000 | 1200.2 ms | 1.0x |
| **`lcsv` (LisaacΩ `-cop`, 8 workers)** | **1,000,000** | **50.6 ms** | **23.7x** |

---

## Build & Run

From `Lisaac/`:

```powershell
# Compile with COP concurrency + -hyper_boost (-O3) + native arch
.\bin\lisaac.exe projects\lcsv\lcsv.li -cop -hyper_boost -cc_option "-march=native -ffast-math" -q

# Run (file + 0-based numeric column index)
.\projects\lcsv\lcsv.exe projects\lcsv\test_50mb.csv 3
```
