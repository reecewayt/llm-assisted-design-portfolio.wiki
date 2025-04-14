
**Note: This page is under development.**

# Why bother with hardware acceleration? 

It's well understood at this point that ML/AI algorithms can benefit from Hardware Acceleration, which I would assert is driving the development of domain-specific architectures. These aren't new ideas, and in fact Google has been discussing these ideas and working to deploy hardware solutions in their data centers since 2006 [[1](https://arxiv.org/ftp/arxiv/papers/1704/1704.04760.pdf)]. Although it's already well known that the most computationally intensive tasks in ML/AI algorithms are matrix operations, this project represents a self-study of the AlexNet architecture [[2](https://proceedings.neurips.cc/paper_files/paper/2012/file/c399862d3b9d6b76c8436e924a68c45b-Paper.pdf)], and profiling of inference classification. My scripts found in this project focus on profiling inference time (i.e. throughput/latency), algorithmic intensity, and GPU usage statistics ([Pytorch Profiler](https://pytorch.org/tutorials/recipes/recipes/profiler_recipe.html)). 

The following sections give some background context and report my results of doing this exercise of self-discovery. 

## Background

The overarching goal of this project is to create a hardware accelerator for inference tasks in CNNs. Before jumping to this development task, we need to answer the question of why bother with hardware acceleration. Again, as an exercise, I will be answering this question through a few experiments- although it is well known why we would develop such hardware. I'll be using the Heilmeier questions to help evaluate why hardware accelerations for CNNs are worth pursuing. I'll be discussing my answers to these in the results section. 

[The Heilmeier Catechism](https://github.com/reecewayt/llm-assisted-design-portfolio/wiki/AlexNetBenchmarking)
1. What are you trying to do? Articulate your objectives using absolutely no jargon. 
2. How is it done today, and what are the limits of current practice? 
3. What is new in your approach and why do you think it will be successful? 
4. Who cares? If you are successful, what difference will it make? 
5. What are the risks? 
6. How much will it cost? 
7. How long will it take? 
8. What are the mid-term and final “exams” to check for success? 

## 



## References: 

[1] - N. P. Jouppi et al., "In-Datacenter Performance Analysis of a Tensor Processing Unit," in 44th International Symposium on Computer Architecture (ISCA), Toronto, Canada, June 26, 2017, pp. 1-12. [Online]. Available: https://arxiv.org/ftp/arxiv/papers/1704/1704.04760.pdf, Accessed on: Apr. 14, 2025.  
<br>
[2] - A. Krizhevsky, I. Sutskever, and G. E. Hinton, “ImageNet classification with deep convolutional Neural Networks,” Communications of the ACM, vol. 60, no. 6, pp. 84–90, May 2017. doi:10.1145/3065386 



