# Spatial Block Compressor

**Turn labelled grids into fewer rectangles and cuboids, without losing a single cell.**

A dependency-free Java implementation of lossless spatial decomposition for 2D maps and 3D voxel models. It chooses among several partitioning strategies and checks that the result reconstructs the original model exactly.

![Java 11+](https://img.shields.io/badge/Java-11%2B-ED8B00?style=flat-square) [![MIT license](https://img.shields.io/badge/license-MIT-3D8065?style=flat-square)](LICENSE) ![Dimensions](https://img.shields.io/badge/dimensions-2D%20%2F%203D-456EAA?style=flat-square)

<div align="center">
  <img src="assets/compression.svg" width="760" alt="Illustration: a 4 by 4 labelled grid represented by three rectangular regions">
</div>

## Results at a glance

| Correctness | Regions saved | Largest input | Largest input runtime |
| :---: | :---: | :---: | :---: |
| **16/16** tests passed | **1,516** fewer than baseline | **4,194,304** cells | **1.32 s** |

These are the project's recorded public-test measurements, not a new performance claim. The validator reported no gaps, overlaps or out-of-bounds regions. Timings depend on hardware and include JVM startup and I/O.

<details>
<summary>View the full public benchmark</summary>

| Dataset | Dimensions | Cells | Baseline regions | Output regions | Difference | Runtime | Validator |
| :---: | :---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **2.in** | $4 \times 4 \times 1$ | 16 | 11 | **9** | **-18.2%** | ~106 ms | PASS |
| **3.in** | $24 \times 16 \times 1$ | 384 | 18 | **18** | 0 | ~98 ms | PASS |
| **4.in** | $32 \times 16 \times 1$ | 512 | 20 | **18** | **-10.0%** | ~124 ms | PASS |
| **5.in** | $64 \times 48 \times 1$ | 3,072 | 294 | **294** | 0 | ~204 ms | PASS |
| **6.in** | $64 \times 64 \times 1$ | 4,096 | 272 | **272** | 0 | ~139 ms | PASS |
| **7.in** | $512 \times 512 \times 1$ | 262,144 | 37,497 | **37,150** | **-347** | ~1084 ms | PASS |
| **8.in** | $2048 \times 2048 \times 1$ | 4,194,304 | 311,551 | **310,963** | **-588** | ~1322 ms | PASS |
| **9.in** | $120 \times 72 \times 1$ | 8,640 | 630 | **628** | **-2** | ~346 ms | PASS |
| **10.in** | $2 \times 2 \times 2$ | 8 | 6 | **5** | **-16.7%** | ~118 ms | PASS |
| **11.in** | $12 \times 8 \times 8$ | 768 | 8 | **8** | 0 | ~127 ms | PASS |
| **12.in** | $12 \times 8 \times 8$ | 768 | 32 | **32** | 0 | ~124 ms | PASS |
| **13.in** | $12 \times 8 \times 8$ | 768 | 14 | **14** | 0 | ~123 ms | PASS |
| **14.in** | $16 \times 16 \times 8$ | 2,048 | 18 | **18** | 0 | ~111 ms | PASS |
| **15.in** | $32 \times 32 \times 12$ | 12,288 | 1,014 | **1,001** | **-13** | ~169 ms | PASS |
| **16.in** | $128 \times 128 \times 16$ | 262,144 | 9,346 | **9,170** | **-176** | ~638 ms | PASS |
| **17.in** | $256 \times 256 \times 16$ | 1,048,576 | 25,161 | **24,776** | **-385** | ~1978 ms | PASS |

</details>

## How it works

1. **Decompose** the grid into independent parent blocks, preserving the required boundaries.
2. **Compare** candidate partitions: guillotine dynamic programming for small 2D blocks, largest-box-first, directional greedy and best-axis greedy for 3D blocks.
3. **Consolidate** compatible adjacent regions and retain the best available result.
4. **Validate** coverage, label fidelity, boundaries and non-overlap independently.

The implementation uses a contiguous 16-bit label grid, reusable timestamped visit buffers and buffered UTF-8 I/O to reduce memory and allocation overhead. An adaptive time budget limits expensive strategies.

Read the [algorithm analysis](solution/analysis.md) for the detailed design, complexity and correctness arguments.

## Quick start

Requires Java 11 or later; no external dependencies or build tools.

```bash
cd solution
javac *.java
java Main < ../tests/0.in > output.out
java Validator ../tests/0.in output.out
```

On Windows PowerShell, replace the compression command with:

```powershell
cmd /c "java Main < ..\tests\0.in > output.out"
```

Run the complete timed public test suite:

```bash
java Grader
```

## Explore the project

| Path | Purpose |
| --- | --- |
| [solution/](solution/) | Compressor, command-line runner, validator and grader |
| [tests/](tests/) | Sample and public test inputs |
| [Algorithm analysis](solution/analysis.md) | Design, complexity and benchmarks |
| [Solution guide](solution/README.md) | Detailed build and execution instructions |
| [Project specification](CSW310_Project_Statement.pdf) | Original course requirements |
| [Submission archive](GroupID_SpatialCompression.zip) | Original packaged coursework |

## Credits

Developed for **Analysis and Design of Algorithms (CSW310)** at Eastern International University by Trần Khánh Bình, Lý Trần Thu Ngân and Trần Thị Ngọc Thủy.

Released under the [MIT License](LICENSE).