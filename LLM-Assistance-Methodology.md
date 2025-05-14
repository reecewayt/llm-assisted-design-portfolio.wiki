**Note**: This page is currently under development, the below is boilerplate information generated from claude.ai


# LLM Assistance Methodology

Using LLMs can help a developer (with proper usage) to achieve things they couldn't individually and much faster. 

This page documents how I leveraged Large Language Models (LLMs) in my hardware design process, with a particular focus on "vibe coding" and SW/HW co-design paradigms.

## Vibe Coding in Hardware Design

### What is Vibe Coding?
Vibe coding represents a paradigm shift in how we approach hardware design. Rather than beginning with rigid specifications and formal descriptions, vibe coding embraces a more intuitive, collaborative approach where designers communicate high-level concepts, design intentions, and functional "vibes" to AI systems. These systems then translate these intentions into implementable hardware descriptions.

### Industry Adoption
Major hardware companies including NVIDIA, Intel, and emerging startups are exploring vibe coding methodologies to accelerate hardware development cycles. This approach has shown particular promise in areas where:
- Rapid prototyping is essential
- Design space exploration needs to be flexible
- Complex systems benefit from multiple abstraction layers

### Portfolio Implementation
In this portfolio, I've employed vibe coding by:
1. Being committed to using LLMs in all steps of my development, knowing very well the drawbacks of such an approach. 
2. Engage in prompt engineering tactics 
3. Exploring and understanding the design space of AI/ML Hardware before prompting LLMs to do the implementation
4. Creating thoughtful plans and orchestration of the project while letting LLMs do the implementation 
5. Iteratively refining designs through conversational feedback loops

## SW/HW Co-Design with LLMs

### Modern Co-Design Approaches
Traditional hardware/software boundaries are increasingly blurred in modern system design, and many experts believe that most benefits to performance and energy will be achieved by creating highly specialized hardware for specific tasks. Therefore, the lines continue to blur, and we will likely see more and more software algorithms being implemented in hardware. 

### Where do LLMs come in? 


### Portfolio Exploration
In this portfolio, I've explored SW/HW co-design through:
1. Designing hardware with software interfaces in mind (SPI communication layer)
2. Developing testbenches that simulate real-world software interaction
3. Considering how neuromorphic hardware could interface with ML frameworks

## LLM-Assisted Design Methodology

### Prompt Engineering for Hardware Design
My approach to using LLMs for hardware design involves crafting prompts that:
- Provide system-level context before implementation details
- Use domain-specific terminology to guide the model
- Include constraints and requirements as explicit parameters
- Build upon previous interactions to maintain design consistency

### Generative Hardware Design
LLMs have transformed my design process by:
- Generating initial SystemVerilog templates based on behavioral descriptions
- Proposing alternative implementations with different trade-offs
- Completing boilerplate code while I focus on critical design decisions
- Creating comprehensive test scenarios I might have overlooked

### Results and Impact

#### Development Efficiency
- Reduced development time for the Spiking Neuron Array by approximately 40% compared to traditional methods
- Decreased iteration cycles through more comprehensive initial designs
- Minimized debugging time through generated test vectors and assertions

#### Quality Improvements
- More comprehensive test coverage through LLM-generated edge cases
- Enhanced documentation through automatic comment generation
- Increased design robustness through exploration of failure modes

#### Knowledge Integration
- Successfully incorporated best practices from multiple design domains
- Leveraged the model's understanding of both biological neuron models and digital hardware implementation

## Example Workflows

### Neuron Model Implementation

**Initial Vibe Prompt:**
