# GEMM Units
This page describes my project goals and reports on the results achieved through hardware synthesis. Physical hardware was not manufactured, so these are preliminary baseline measurements to conclude if my design has the "possibility" to be a software implementations. For comparability, I wrote a Python script to perform similar operations to my hardware design. 

> **Project description:**
This project is part of a coding challenge to create an accelerator for some AI/ML workload or algorithm. What I designed are two prototypes for a parallel processing array. One for 8-bit floating point, and one for 8-bit integer operations. At this [link](https://github.com/reecewayt/llm-assisted-design-portfolio/wiki/E4M3Background) is a description of the floating-point format I used. The workload I set to accelerate here is CNNs, but this project focuses solely on the processing array with the assumption that an img2column transformation is applied to an input feature map. 
  
Please see git submodule for 🔗[source code](https://github.com/reecewayt/cnn-accelerator)

## Summary of Hardware Design Results
The synthesis results demonstrate distinct performance characteristics between the integer and floating-point processing arrays. The floating-point design achieves a higher maximum clock frequency (104 MHz vs 72 MHz) but consumes significantly more power and area resources.

Metric | Integer Array | FP Array | Ratio (FP/Int)
-- | -- | -- | --
Power | 1.45 mW | 3.97 mW | 2.7x
Max Clk Rate | 72 MHz | 104 MHz | 1.4x
Area | 90 mm² | 127 mm² | 1.4x
Gates | 4,898 | 7,948 | 1.6x
Power per MHz | 20 µW/MHz | 38 µW/MHz | 1.9x


Computational Throughput Analysis:
Based on simulated timing results, the integer design completes operations in 1 cycle while the floating-point design requires 9 cycles on average. For comparison purposes, both throughput calculations assume a 3×3 processing array configuration:
- Integer Array: 648 million operations/second (72 MHz × 1 op/cycle × 9 PEs)
- Floating-Point Array</strong>: 104 MFLOP/s (104 MHz ÷ 9 cycles/op × 9 PEs)
>Note: The actual floating-point implementation used a 2×2 array, but throughput is normalized to a 3×3 configuration for direct comparison with the integer design.  
  
The results indicate that while the floating-point design offers higher precision for AI/ML workloads, it comes with substantial overhead in power consumption (2.7×) and computational latency (9× cycles per operation), making the integer design more suitable for power-constrained applications where 8-bit precision is sufficient.



