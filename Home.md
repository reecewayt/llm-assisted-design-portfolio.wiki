# LLM-Assisted Hardware Design Portfolio

Welcome to my documentation wiki for my LLM-Assisted Hardware Design Portfolio. This wiki tracks the development process, design decisions, and implementation details for various hardware design projects/coding challenges completed with LLM assistance. Note that this portfolio was developed over a 10-week course exploring LLMs to accelerate Hardware Design. 

<u>Disclaimer</u>: Anyone viewing this project can assume that an LLM was used to generate code or documentation. 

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
- [[CNN-Accelerator]] - TODO: Do process 

## Development Methodology
- [[Development-Process]] - Overview of my design and implementation workflow
- [[LLM-Assistance-Methodology]] - How I leverage LLMs in the hardware design process
