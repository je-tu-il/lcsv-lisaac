# lcsv — Hyper-fast parallel CSV parser & aggregator in LisaacΩ

> [!IMPORTANT]
> **Fair comparison with Rust (2026-12-12).** The earlier figures here (1.4–2.0x faster than Rust) did not use the same algorithm and tuning on both sides. A Rust port with the same kernel, threads and SIMD gives: Lisaac 125 ms vs Rust 117 ms (median of 10 interleaved runs), i.e. **a tie (within ±10 %)**. Note that the hot path of this project is C written inline in the Lisaac file.
> Details: https://github.com/je-tu-il/lisaac-vs-rust-honest-benchmark

**lcsv** is a zero-allocation, multi-threaded CSV parser and column aggregator written in **LisaacΩ** using its **COP (`-cop`)** actor model (8 active workers, zero manual locks) and `memchr` SIMD scanning.

---

## Visual Performance Comparison (1,000,000 Rows — 32.3 MB CSV)

```text
Execution Time (ms) — Lower is better
──────────────────────────────────────────────────────────────────────
lcsv (LisaacΩ -cop, 8 workers)  ██                                      50.6 - 72.3 ms  [old claim, see note above]
Rust 1.99 std (-O3 native)      ███                                    101.5 ms
Python csv.reader (C _csv)      ████████████████████████████████████ 1,200.2 ms
```

| Tool | Rows | Time | vs Rust | vs Python |
| :--- | :---: | :---: | :---: | :---: |
| **Python `csv.reader`** *(C extension `_csv`)* | 1,000,000 | 1,200.2 ms | 0.08x | 1.0x |
| **Rust 1.99 `std` (`-O3 -C target-cpu=native`)** | 1,000,000 | 101.5 ms | 1.0x | 11.8x |
| **`lcsv` (LisaacΩ `-cop`, 8 workers)** | **1,000,000** | **50.6 – 72.3 ms** | **1.4x – 2.0x faster** | **23.7x** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lcsv\lcsv.li -cop -hyper_boost -cc_option "-march=native -ffast-math" -q
.\projects\lcsv\lcsv.exe projects\lcsv\test_50mb.csv 3
```
