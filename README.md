# ops-split

2D Orthogonal Planes Split Native Library

<img src="OPS%20Figure.png" alt="OPS illustration" width="233">

## Version and author

- Version: 1.5.5
- Author: © Nektarios Valous
- Website: [nekvalous.github.io](https://nekvalous.github.io)

## What it does

OPS Split rapidly computes the 2D Orthogonal Planes Split of quaternion data using factors `f` and `g` supplied by you. It accepts 1D signals, 2D images, higher-dimensional arrays and tiles. Each full output matches the input shape. C, Julia, MATLAB, and Python interfaces call the compiled core. Optional acceleration routes depend on your hardware, drivers and SDKs.

## Start here

1. Extract the release and open a terminal in its root directory.
2. Open `README_COMPILATION.md` and follow your language's build instructions.
3. Open `README_USAGE.md` and run a complete example for your language.
4. Open `benchmarks_1024/README.md` to measure CPU computation time yourself.

## Where to find things

The following paths are relative to the extracted release's root directory.

| File or directory | Purpose |
| --- | --- |
| `README.md` | Project overview and links to the main guides. |
| `README_COMPILATION.md` | Requirements, hardware options and build commands. |
| `README_USAGE.md` | Examples for complete arrays, tensors, images and tiles. |
| `src/` and `include/` | Native implementations and public C headers. |
| `CMakeLists.txt` | Native build configuration. |
| `julia/` | Julia interface and package configuration. |
| `matlab/` | MATLAB interface and MEX build helper. |
| `python/` | Python interface and package configuration. |
| `examples/` | Runnable programs for the four languages. |
| `data/` | Included example inputs and their source attribution. |
| `benchmarks_1024/` | Pure Python and Julia/native CPU benchmarks, with input. |
| `CITATIONS.md` | Publication details and links for citation. |
| `SHA256SUMS` | Checksums of the files in this release package. |

The private source package additionally contains `README_PRIVATE.md`, development tests and tools, current validation records and historical benchmark results. These are not required to use the public package.

## Support

For compilation, runtime or performance problems, contact Nektarios Valous through [nekvalous.github.io](https://nekvalous.github.io). Include the command and full error output, operating system, hardware, compiler and language versions.

## Please cite

1. Computational workflows for natural and biomedical image processing based on hypercomplex algebras.  
   [DOI: 10.1016/j.patter.2025.101388](https://doi.org/10.1016/j.patter.2025.101388) · [Full text](<https://www.cell.com/patterns/fulltext/S2666-3899(25)00236-3>)

2. Protocol for natural and biomedical image processing in the hypercomplex domain using the 2D orthogonal planes split.  
   [DOI: 10.1016/j.xpro.2026.104548](https://doi.org/10.1016/j.xpro.2026.104548) · [Full text](<https://www.cell.com/star-protocols/fulltext/S2666-1667(26)00201-7>)
