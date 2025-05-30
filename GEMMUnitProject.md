# GEMM Units
This page describes my project goals and reports on the results achieved through hardware synthesis. Physical hardware was not manufactured, so these are preliminary baseline measurements to conclude if my design has the "possibility" to be a software implementations. For comparability, I wrote a Python script to perform similar operations to my hardware design. 

> **Project description:**
This project is part of a coding challenge to create an accelerator for some AI/ML workload or algorithm. What I designed are two prototypes for a parallel processing array. One for 8-bit floating point, and one for 8-bit integer operations. At this [link](https://github.com/reecewayt/llm-assisted-design-portfolio/wiki/E4M3Background) is a description of the floating-point format I used. The workload I set to accelerate here is CNNs, but this project focuses solely on the processing array with the assumption that an img2column transformation is applied to an input feature map. 
  
Please see git submodule for 🔗[source code](https://github.com/reecewayt/cnn-accelerator)

## Summary of Hardware Design Results





