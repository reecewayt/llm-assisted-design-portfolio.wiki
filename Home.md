# LLM-Assisted Hardware Design Portfolio

Welcome to my documentation wiki for exploring LLM-assisted hardware design. This portfolio demonstrates how modern AI tools can accelerate the development of specialized computing architectures, focusing on CNN acceleration through parallel processing arrays.

> <u>Disclaimer</u>: This project extensively leverages LLM assistance for code generation, design exploration, and documentation.

### 🎯Core Project: Parallel Matrix Processing Array

> **Parallel Matrix Processing Array**: A broadcast-based architecture where input vectors are distributed simultaneously to all processing elements. Each PE independently computes one element of the result matrix using dedicated MAC units. This design prioritizes simplicity and predictable timing over the data reuse advantages of systolic arrays.

My main design goal was to accelerate the matrix multiplication operations found ubiquitously in CNNs and virtually all AI/ML workloads. As described above, I chose a design that would be simple but also hopefully scalable. Please see my full notes on this design in the link below or under the subpages

## Course Information
- **Course**: ECE 510: Hardware for AI/ML
- **Institution**:Portland State University
- **Term**: Spring 2025
- **Course Description (From Syllabus)**: "Hardware (HW) is the foundation upon which artificial intelligence (AI) and machine learning (ML) systems are built. It provides the necessary computational power, efficiency, and flexibility to drive innovation in these emerging fields. By using HW/SW co-design, students will learn how to use, design, simulate, optimize, and evaluate specialized HW, such as GPUs, TPUs, FPGAs, and neuromorphic chips, for modern AI/ML algorithms. The intersection of HW and AI/ML is a rapidly growing field with significant career opportunities for computer engineers."

## Project Overview
The main goal of this course was to develop a properly scaled--considering our 10-week deadline-- hardware accelerator for an AI/ML workload or algorithm. My main project was a GEMM unit for a CNN Accelerator, which you will find [here](https://github.com/reecewayt/cnn-accelerator). Below you will find other mini projects related to this course. 

## Current Projects
- [[SpikingNeuronArray]] - Implementation of a spiking neuron array in SystemVerilog, this coding challenge was inspired from "[Designing Silicon Brains using LLM: Leveraging ChatGPT for Automated Description of a Spiking Neuron Array](https://arxiv.org/abs/2402.10920)".
- [[AlexNetProfiling]] - Benchmarks the AlexNet Architecture at real-time inference tasks to determine possible software bottlenecks. As expect, the result of these tests painted a clear picture that the convolution operations were the most computationally intensive that could benefit from specialized hardware. 
- [[CNN-Accelerator]] - Main project of the course- a broadcast-based parallel processing array.  

## Development Methodology
- [[Development-Process]] - Overview of my design and implementation workflow
- [[LLM-Assistance-Methodology]] - How I leverage LLMs in the hardware design process
