# Awesome Computer Architecture [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Computer architecture resources, including simulators, benchmarks, tools, and tutorials for researchers, graduate students, and hardware engineers.

## Contents

- [Books](#books)
- [Conferences](#conferences)
- [Simulators](#simulators)
  - [CPU Simulators](#cpu-simulators)
  - [GPU/Accelerator Simulators](#gpuaccelerator-simulators)
  - [Memory System Simulators](#memory-system-simulators)
  - [Full-System/Cloud Simulators](#full-systemcloud-simulators)
  - [RTL/FPGA Simulators](#rtlfpga-simulators)
  - [Specialized/Historical Tools](#specializedhistorical-tools)
- [Benchmarks](#benchmarks)
- [Tools for Research](#tools-for-research)
  - [Performance Analysis](#performance-analysis)
  - [Power & Energy](#power--energy)
  - [Design Language](#design-language)
  - [Visualization](#visualization)
- [ISA References & Specs](#isa-references--specs)
- [Open-Source Processors & SoCs](#open-source-processors--socs)
- [Compilers & Binary Analysis](#compilers--binary-analysis)
- [Traces & Datasets](#traces--datasets)
- [Tutorials](#tutorials)
- [Cutting-Edge Research & Emerging Architectures](#cutting-edge-research--emerging-architectures)
  - [AI & Large Language Model (LLM) Hardware](#ai--large-language-model-llm-hardware)
  - [Advanced Packaging & Chiplets (2.5D/3D Integration)](#advanced-packaging--chiplets-25d3d-integration)
  - [Memory Disaggregation & Processing-in-Memory (PIM)](#memory-disaggregation--processing-in-memory-pim)
  - [Hardware Security & Confidential Computing](#hardware-security--confidential-computing)
- [Research Labs in Computer Architecture & Systems](#research-labs-in-computer-architecture--systems)
  - [Notable & Highly Influential Labs](#notable--highly-influential-labs)
  - [Core Labs](#core-labs)
  - [Additional Architecture & Systems Labs](#additional-architecture--systems-labs)
- [Hall of Fame](#hall-of-fame)

## Books

Essential reading materials for computer architecture, ranging from foundational concepts to advanced quantitative analysis.

- [CMOS VLSI Design: A Circuits & Systems Perspective](https://www.pearson.com/en-us/subject-catalog/p/cmos-vlsi-design-a-circuits-and-systems-perspective/P200000003427/9780321547743) - Fundamentals of CMOS technology, circuits, and VLSI chip design by Weste & Harris.
- [Computer Architecture: A Quantitative Approach](https://shop.elsevier.com/books/computer-architecture/hennessy/978-0-443-15406-5) - The definitive guide for graduate-level architecture by Hennessy, Patterson & Kozyrakis; seventh edition.
- [Computer Organization and Design (RISC-V Edition)](https://shop.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6) - Best for undergraduate basics and RISC-V fundamentals by Patterson & Hennessy.
- [Digital Design and Computer Architecture](https://shop.elsevier.com/books/digital-design-and-computer-architecture/harris/978-0-12-394424-5) - Connecting logic gates to processor design by Harris & Harris.
- [Parallel Computer Architecture: A Hardware/Software Approach](https://shop.elsevier.com/books/parallel-computer-architecture/culler/978-1-55860-343-1) - The classic text on parallel computing and high-performance architecture by Culler, Singh, & Gupta.
- [Principles and Practices of Interconnection Networks](https://shop.elsevier.com/books/principles-and-practices-of-interconnection-networks/dally/978-0-12-200751-4) - Definitive guide on router architecture, topology, and routing by Dally & Towles.

## Conferences

The top-tier (Tier-1) academic conferences where the latest computer architecture research is published.

- [ASPLOS](https://www.asplos-conference.org) - Architectural Support for Programming Languages and OS; the intersection of hardware, OS, and compilers.
- [HPCA](https://hpca-conf.org) - International Symposium on High-Performance Computer Architecture; high-performance system design and analysis.
- [ISCA](https://iscaconf.org/) - International Symposium on Computer Architecture; the premier forum for new ideas in computer architecture.
- [MICRO](https://www.microarch.org/) - International Symposium on Microarchitecture; advanced microarchitecture and compiler techniques.

## Simulators

### CPU Simulators

- [ChampSim](https://github.com/ChampSim/ChampSim) - Trace-driven simulator for branch prediction and prefetching, considered a de-facto standard for ISCA/MICRO research.
- [gem5](https://www.gem5.org/) - Modular, open-source CPU/SoC simulator used for studying cache, branch prediction, and out-of-order CPUs.
- [MARSSx86](https://github.com/donggyukim/Marssx86) - Cycle-accurate x86 simulator for x86 microarchitecture analysis.
- [QEMU](https://www.qemu.org/) - Fast full-system emulator heavily used for OS and software prototyping.
- [Scarab](https://github.com/hpsresearchgroup/scarab) - Cycle-accurate microarchitecture simulator from HPS and ETH, with trace-driven and execution-driven modes.
- [Sniper](https://snipersim.org/) - Interval-based multicore simulator for large-scale CMP performance studies.
- [SST](https://sst-simulator.org/) - Parallel simulator for large-scale systems focusing on HPC/SoC co-design.
- [ZSim](https://github.com/s5z/zsim) - Fast, scalable x86-64 multicore simulator for cache hierarchy and NUCA research.

### GPU/Accelerator Simulators

- [Accel-Sim](https://github.com/accel-sim/accel-sim-framework) - Validated GPU simulator for modern workloads like tensor cores and deep learning workloads.
- [GPGPU-Sim](https://github.com/gpgpu-sim/gpgpu-sim_distribution) - Cycle-accurate NVIDIA GPU simulator for CUDA kernel analysis.
- [SCALE-Sim](https://github.com/scalesim-project/SCALE-Sim) - Systolic array simulator for deep neural networks and TPU-like architectures.
- [STONNE](https://stonne-simulator.github.io) - Cycle-level microarchitectural simulator for flexible DNN inference accelerators.
- [Timeloop](https://github.com/NVlabs/timeloop) - Deep learning accelerator modeling framework for energy and performance optimization.

### Memory System Simulators

- [DRAMSim3](https://github.com/umd-memsys/DRAMsim3) - Cycle-accurate DRAM simulator for DDRx and LPDDRx modeling.
- [MQSim](https://github.com/CMU-SAFARI/MQSim) - Simulator for modern multi-queue NVMe and SATA SSDs, modelling request queues, steady-state behaviour, and end-to-end I/O latency.
- [Ramulator](https://github.com/CMU-SAFARI/ramulator) - Original DRAM simulator covering DDR3/4, GDDR5, and HBM; superseded by Ramulator 2, kept for reproducing older studies.
- [Ramulator 2](https://github.com/CMU-SAFARI/ramulator2) - Recommended DRAM simulator; modular and cycle-accurate, supporting DDR5, LPDDR5, HBM3, and RowHammer mitigation research.

### Full-System/Cloud Simulators

- [FireSim](https://fires.im/) - FPGA-accelerated datacenter simulator for cloud hardware research.
- [Simics](https://www.intel.com/content/www/us/en/developer/articles/tool/simics-simulator.html) - Commercial full-system simulator for enterprise virtual prototyping.

### RTL/FPGA Simulators

- [VCS](https://www.synopsys.com/verification/simulation/vcs.html) - Commercial RTL simulator by Synopsys for ASIC/FPGA validation.
- [Verilator](https://www.veripool.org/verilator/) - Fast RTL-to-C++ simulator for pre-silicon verification.

### Specialized/Historical Tools

- [SimpleScalar](https://github.com/toddmaustin/simplesim-3.0) - Classic CPU simulator generally used for teaching pipeline basics.
- [Spike](https://github.com/riscv-software-src/riscv-isa-sim) - RISC-V ISA reference simulator for RISC-V software development.

## Benchmarks

Benchmark suites crucial for evaluating computer system performance, selected based on their relevance and widespread use in academic research and industry.

- [Graph500](https://graph500.org/) - Graph-based workload benchmark for memory-bound and graph analytics research.
- [MiBench](https://vhosts.eecs.umich.edu/mibench) - Benchmark suite for evaluating embedded systems performance.
- [MLPerf Inference: Datacenter](https://mlcommons.org/benchmarks/inference-datacenter/) - Industry-standard datacenter inference benchmark for AI accelerator and GPU evaluation.
- [NAS Parallel Benchmarks](https://www.nas.nasa.gov/software/npb.html) - High-performance computing benchmarks for parallel systems performance.
- [PARSEC](https://github.com/connorimes/parsec-3.0) - Benchmark suite for shared-memory computers, heavily used in multicore research.
- [PolyBench/C](https://sourceforge.net/p/polybench/home/HOME) - Kernel benchmark suite for compilers and performance optimization.
- [Rodinia](https://rodinia.cs.virginia.edu) - Heterogeneous computing benchmark suite for GPU and heterogeneous architectures.
- [SPEC CPU2017](https://www.spec.org/cpu2017) - Standard benchmark suite for comprehensive CPU performance evaluation.
- [SPLASH-3](https://github.com/SakalisC/Splash-3) - Shared-memory parallel programs for cache coherence and multicore studies.
- [STREAM](https://www.cs.virginia.edu/stream/) - Synthetic benchmark program that measures sustainable memory bandwidth.

## Tools for Research

Essential tools categorized for performance analysis, power measurement, design, and visualization.

### Performance Analysis

- [ARM Development Studio](https://www.arm.com/products/development-tools/embedded-and-software/arm-development-studio) - Performance tools for ARM architectures.
- [Intel VTune](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html) - Detailed performance analysis for Intel architectures.
- [Linux perf](https://perfwiki.github.io/main/) - Profiling tool for Linux systems.

### Power & Energy

- [CACTI](https://github.com/HewlettPackard/cacti) - DRAM and SRAM cache power and area model.
- [Intel PCM](https://github.com/intel/pcm) - Energy measurement tool for Intel processors.
- [McPAT](https://github.com/HewlettPackard/mcpat) - Power, area, and timing modeling framework.
- [Wattch](https://www.engineering.upenn.edu/~leebcc/teachdir/ece299_fall10/Brooks00_Wattch.pdf) - Power modeling integrated with cycle-level simulators.

### Design Language

- [Bluespec SystemVerilog](https://github.com/B-Lang-org/bsc) - High-level language and compiler for hardware design.
- [Chisel](https://www.chisel-lang.org/) - Hardware construction language for custom processors.

### Visualization

- [Flame Graphs](https://github.com/brendangregg/FlameGraph) - Performance visualization tool.
- [SpeedScope](https://www.speedscope.app/) - Web-based profiling data analysis tool.

## ISA References & Specs

Official specifications and reference manuals for major instruction set architectures.

- [ARM Architecture Reference Manual](https://developer.arm.com/documentation/ddi0487/latest) - Complete ARMv8/v9 ISA reference.
- [Intel x86 Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) - Full x86-64 ISA and microarchitecture reference.
- [MIPS32 Architecture For Programmers](https://www.ece.lsu.edu/ee4720/mips32v2.pdf) - Official MIPS32 instruction set manual (Volume II), the classic teaching ISA; university mirror, as MIPS no longer hosts the specification.
- [RISC-V Spec](https://github.com/riscv/riscv-isa-manual/releases) - Official unprivileged and privileged ISA specifications.

## Open-Source Processors & SoCs

Synthesizable RTL implementations used as baselines for architecture research, FPGA prototyping, and tapeouts.

- [BlackParrot](https://github.com/black-parrot/black-parrot) - Linux-capable, cache-coherent RV64GC multicore designed as an accelerator host.
- [BOOM](https://github.com/riscv-boom/riscv-boom) - Berkeley Out-of-Order Machine; a synthesizable, parameterizable RV64GC superscalar core written in Chisel.
- [Chipyard](https://github.com/ucb-bar/chipyard) - Framework for designing and evaluating full RISC-V SoCs, integrating Rocket Chip, BOOM, and accelerators.
- [CVA6](https://github.com/openhwfoundation/cva6) - Six-stage, single-issue, in-order RV64GC application-class core, formerly known as Ariane.
- [Ibex](https://github.com/lowRISC/ibex) - Small, production-quality 32-bit RISC-V core for embedded control applications.
- [Microwatt](https://github.com/antonblanchard/microwatt) - Open POWER ISA soft core written in VHDL and targeted at FPGAs.
- [OpenPiton](https://github.com/PrincetonUniversity/openpiton) - Manycore research framework with directory-based cache coherence across on-chip networks.
- [PicoRV32](https://github.com/YosysHQ/picorv32) - Size-optimized RV32 core for use as an auxiliary processor in FPGA designs; archived upstream but still widely used.
- [Rocket Chip](https://github.com/chipsalliance/rocket-chip) - SoC generator producing RISC-V cores and caches, and the basis for many research prototypes.
- [VexRiscv](https://github.com/SpinalHDL/VexRiscv) - FPGA-friendly RV32 core written in SpinalHDL with a plugin-based pipeline.
- [XiangShan](https://github.com/OpenXiangShan/XiangShan) - High-performance open-source RV64GC out-of-order superscalar processor.

## Compilers & Binary Analysis

Tools for compiler research, binary instrumentation, and code generation.

- [Capstone](https://www.capstone-engine.org/) - Lightweight multi-architecture disassembly framework for binary analysis and reverse engineering.
- [DynamoRIO](https://dynamorio.org/) - Runtime code manipulation framework for dynamic analysis and custom instrumentation.
- [GCC](https://gcc.gnu.org/) - GNU Compiler Collection with broad architecture support for cross-compilation and ISA-level code generation.
- [Intel Pin](https://www.intel.com/content/www/us/en/developer/articles/tool/pin-a-dynamic-binary-instrumentation-tool.html) - Dynamic binary instrumentation framework for trace generation, profiling, and microarch analysis.
- [LLVM](https://llvm.org/) - Modular compiler infrastructure and IR framework for custom backends, pass development, and arch-aware optimization.
- [Valgrind](https://valgrind.org/) - Instrumentation framework for dynamic analysis, memory error detection, and cache profiling.

## Traces & Datasets

Memory, branch, and instruction traces used as inputs for simulators and predictor research.

- [CRC2 Traces](https://crc2.ece.tamu.edu/) - Traces from the Cache Replacement Championship for replacement policy research.
- [CVP-1](https://www.microarch.org/cvp1/) - Championship Value Prediction framework and historical value-prediction traces; the official page marks the trace and trace-reader downloads unavailable pending rehosting.
- [DPC-3 Traces](https://dpc3.compas.cs.stonybrook.edu/) - Traces from the Data Prefetching Championship for prefetcher design and evaluation.

## Tutorials

Online courses and specific guides for learning computer architecture, catering to both beginners and graduate researchers.

- [gem5 Bootcamp](https://bootcamp.gem5.org/) - Official multi-day gem5 course with structured modules, slides, and exercises.
- [gem5 Tutorials](https://www.gem5.org/documentation/learning_gem5/introduction/) - Official tutorials for hands-on learning with the gem5 simulator.
- [Georgia Tech HPCA](https://www.youtube.com/playlist?list=PLAwxTw4SYaPmqpjgrmf4-DGlaeV0om4iP) - Advanced course on high-performance computer architecture.
- [GPU Architecture Tutorial](https://medium.com/codex/understanding-the-architecture-of-a-gpu-d5d2d2e8978b) - Detailed explanation of GPU architecture internals.
- [MIT 6.004 Computation Structures](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/) - Foundational digital design and architecture course.
- [Princeton Computer Architecture](https://www.coursera.org/learn/comparch) - Comprehensive architecture course for graduate students.
- [RISC-V Tutorials](https://github.com/riscv/learn) - Official learning resources for the open standard RISC-V ISA.
- [UC Berkeley CS61C](https://cs61c.org/) - Great Ideas in Computer Architecture; RISC-V, processor design, caches, pipelining, and parallelism.

## Cutting-Edge Research & Emerging Architectures

Tools and frameworks actively used in recent top-tier publications (ISCA, MICRO, HPCA, ASPLOS) to evaluate next-generation computing paradigms.

### AI & Large Language Model (LLM) Hardware

- [ASTRA-sim](https://github.com/astra-sim/astra-sim) - Distributed deep learning training simulator for modeling multi-GPU communication and network endpoints.
- [Sparseloop](https://github.com/Accelergy-Project/micro22-sparseloop-artifact) - Analytical modeling for sparse tensor accelerators exploring hardware exploitation of unstructured/structured sparsity.
- [Timeloop + Accelergy](https://github.com/Accelergy-Project/accelergy-timeloop-infrastructure) - Joint performance and energy modeling for full design-space exploration of AI chips and DNN accelerators.

### Advanced Packaging & Chiplets (2.5D/3D Integration)

- [Booksim2](https://github.com/booksim/booksim2) - Cycle-accurate network-on-chip (NoC) simulator for modeling Network-on-Interposer (NoI) and chiplet routing.
- [Garnet (gem5)](https://www.gem5.org/documentation/general_docs/ruby/garnet-2/) - Detailed NoC model integrated into gem5 for on-chip network design and evaluation.

### Memory Disaggregation & Processing-in-Memory (PIM)

- [CXL Consortium](https://computeexpresslink.org/) - Official CXL specification and resources for understanding CXL memory pooling and coherency protocols.
- [ZSim+Ramulator](https://github.com/CMU-SAFARI/ramulator-pim) - Processing-in-Memory simulation framework combining ZSim and Ramulator.
- [Weights-As-Compute](https://github.com/adetion/Weights-As-Compute) - Open research testbed for MoE expert paging with a JEDEC-calibrated DRAM/PIM cycle-and-energy simulator and a pre-registered MXFP4 bit-serial study.

### Hardware Security & Confidential Computing

- [DRAM Bender](https://github.com/CMU-SAFARI/DRAM-Bender) - FPGA-based DRAM testing infrastructure for DDR4 modules and HBM2 chips, used for Rowhammer and reliability studies; supersedes SoftMC.
- [Revizor](https://github.com/hw-sw-contracts/revizor) - Microarchitectural fuzzing tool for detecting automated hardware information leaks like Spectre variants.

## Research Labs in Computer Architecture & Systems

A curated list of research groups with sustained, high-impact contributions in top-tier computer architecture and systems venues such as ISCA, MICRO, HPCA, and ASPLOS.

### Notable & Highly Influential Labs

- [CMU CALCM – Computer Architecture Lab at Carnegie Mellon](https://research.ece.cmu.edu/calcm/) - The primary architecture hub at CMU, historically and currently strong in storage systems, non-volatile memories, accelerators, parallel processing, and HW/SW co-design.
- [Georgia Tech FAST – Future Architectures and Systems Lab](https://fast.cc.gatech.edu/) - Led by Moinuddin Qureshi, with world-class research on cache/memory hierarchies, scalable memory systems, secure architecture, and quantum computing architecture.
- [UC Berkeley SLICE Lab](https://slice.eecs.berkeley.edu/) - Successor to the ADEPT Lab, focusing on open-source silicon ecosystems (RISC-V), agile hardware design methodologies, ML accelerators, and warehouse-scale computing.
- [UIUC I-ACOMA Lab](https://iacoma.cs.uiuc.edu/) - Led by Josep Torrellas, renowned for work on extreme-scale architectures, parallel architectures, memory consistency models, and secure hardware.

### Core Labs

- [Cambridge Computer Architecture Group (CAG)](https://www.cst.cam.ac.uk/research/comparch) - Specializes in manycore and interconnect architectures, memory systems, on-chip networks, and secure, low-power design.
- [Cornell Computer Systems Laboratory (CSL)](https://www.csl.cornell.edu/) - A powerhouse for HW/SW co-design, datacenter networking microarchitecture, secure enclaves, scalable servers, and agile hardware.
- [EPFL PARSA / EcoCloud](https://parsa.epfl.ch/) - Focuses on datacenter and cloud server architectures, rack-scale computing, energy-efficient computing, and hardware for big data.
- [ETH Zürich SAFARI Research Group](https://safari.ethz.ch/) - Led by Onur Mutlu, a highly prolific lab pioneering Processing-in-Memory (PIM), DRAM/NVM architectures, Rowhammer/hardware security, and bioinformatics acceleration.
- [Georgia Tech Synergy Lab](https://synergy.ece.gatech.edu/) - Led by Tushar Krishna, leading research in deep learning accelerators, Network-on-Chip (NoC), spatial architectures, and AI performance modeling.
- [Harvard Architecture, Circuits, and Compilers Group](https://vlsiarch.eecs.harvard.edu) - Renowned for pioneering work in power/thermal-efficient architectures, edge AI hardware accelerators, autonomous systems, and HW/SW co-design.
- [MIT CSG – Computation Structures Group](https://csg.csail.mit.edu/) - Highly influential in parallel architectures, spatial accelerators, cache coherence, secure hardware, and programmable ML hardware.
- [Princeton Parallel Group](https://parallel.princeton.edu/) - Led by David Wentzlaff, known for manycore processors, scalable memory systems, datacenter/cloud architectures, and open-source hardware (e.g., OpenPiton).
- [Stanford AHA – Agile Hardware Project](https://aha.stanford.edu/) - Pushing the boundaries of domain-specific accelerators, CGRAs, reconfigurable fabrics, memory systems, and agile hardware design tooling.
- [Tsinghua PACMAN Group](https://pacman.cs.tsinghua.edu.cn/) - Focuses on high-performance processors, accelerators for AI and HPC, memory systems, and heterogeneous systems design.
- [UCLA VAST Lab](https://vast.cs.ucla.edu/) - Led by Jason Cong, pioneers in domain-specific computing, FPGA/heterogeneous acceleration, High-Level Synthesis (HLS), and automated ML hardware design tools.
- [Universitat Politècnica de Catalunya (UPC) DAC](https://www.ac.upc.edu/en) - Deeply integrated with the Barcelona Supercomputing Center (BSC), conducting world-leading research in HPC, superscalar microarchitecture, vector processors, and memory systems.
- [University of Michigan – Computer Engineering Lab (CE)](https://ce.engin.umich.edu/) - Home to multiple top PIs researching secure/trustworthy hardware, in-memory computing, energy-efficient architectures, and robust system design.
- [University of Toronto – EECG](https://www.eecg.utoronto.ca/) - Contains multiple elite sub-groups, globally recognized for energy-efficient ML systems, GPU microarchitecture, FPGA design, and memory for AI.
- [University of Washington – Sampa Lab](https://sampa.cs.washington.edu/) - Cutting-edge work in large-scale systems, approximate computing, DNA data storage, ML systems, and novel hardware substrates.
- [UT Austin LCA – Laboratory for Computer Architecture](https://lca.ece.utexas.edu/) - Elite research in core CPU microarchitecture, branch prediction, cache/memory hierarchies, GPU memory systems, and hardware reliability.
- [UW–Madison Computer Architecture](https://engineering.wisc.edu/departments/electrical-computer-engineering/research/computer-systems-and-architecture/) - A historically legendary hub for architecture, focusing on classic and modern CPU microarchitecture, memory consistency models, heterogeneous computing, and tool development (e.g., gem5).

### Additional Architecture & Systems Labs

- [KAIST – School of Computing](https://cs.kaist.ac.kr/) - School-level directory for several architecture groups publishing on NVM, SSD architectures, AI accelerators, and main memory systems.
- [Seoul National University – HPCS Lab](https://hpcs.snu.ac.kr/) - High Performance Computer System Lab, working on deep learning accelerators, GPU architectures, advanced memory structures, and hardware-software co-design.
- [TU Delft – Quantum & Computer Engineering](https://www.tudelft.nl/en/eemcs/the-faculty/departments/quantum-computer-engineering/) - Leading European research in quantum computing control microarchitecture, memristor-based computing, and edge AI accelerators.
- [UC Berkeley BAR – Berkeley Architecture Research Group](https://bar.eecs.berkeley.edu/) - Deeply influential in the RISC-V movement, vector architectures, out-of-order processor generators (BOOM), and SoC design tools.
- [University of Edinburgh – ICSA](https://informatics.ed.ac.uk/icsa) - A leading European institute known for high-performance compilers, heterogeneous computing, low-power systems, and advanced microarchitecture.
- [University of Manchester – APT Group](https://www.cs.manchester.ac.uk/research/expertise/advanced-processor-technologies/) - Famous for the SpiNNaker project, neuromorphic computing, and massive-scale many-core systems.

## Hall of Fame

Official Hall of Fame registries maintained by the top-tier conferences based on paper publication counts.

- [HPCA Hall of Fame](https://ieeetcca.org/awards/hpca-hall-of-fame/) - Recognizes authors who have made significant contributions to HPCA over the years.
- [ISCA Hall of Fame](https://pages.cs.wisc.edu/~arch/www/iscabibhall.html) - Recognizes authors with 8 or more papers in the International Symposium on Computer Architecture.
- [MICRO Hall of Fame](https://www.sigmicro.org/awards/microhof.php) - Recognizes authors with 8 or more papers in the International Symposium on Microarchitecture.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to add new tools, benchmarks, or tutorials to this list.
