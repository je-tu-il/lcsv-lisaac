# lcsv — Hyper-fast parallel CSV parser & aggregator in LisaacΩ

**lcsv** is a zero-allocation, multi-threaded CSV parser and column aggregator written in **LisaacΩ** using its **COP (`-cop`)** actor model (8 active workers, zero manual locks) and `memchr` SIMD scanning.

---

## Visual Performance Comparison (1,000,000 Rows — 32.3 MB CSV)

```text
Execution Time (ms) — Lower is better
──────────────────────────────────────────────────────────────────────
lcsv (LisaacΩ -cop, 8 workers)  ██                                      50.6 ms  [23.7x faster!]
Python csv.reader (C _csv)      ████████████████████████████████████ 1,200.2 ms
```

| Tool | Rows | Time | Speedup vs Python |
| :--- | :---: | :---: | :---: |
| **Python `csv.reader`** *(C extension `_csv`)* | 1,000,000 | 1,200.2 ms | 1.0x |
| **`lcsv` (LisaacΩ `-cop`, 8 workers)** | **1,000,000** | **50.6 ms** | **23.7x** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lcsv\lcsv.li -cop -hyper_boost -cc_option "-march=native -ffast-math" -q
.\projects\lcsv\lcsv.exe projects\lcsv\test_50mb.csv 3
```
