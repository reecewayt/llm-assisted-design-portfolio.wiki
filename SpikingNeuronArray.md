# Spiking Neuron Array Project

## Project Overview
Implementation of a neuromorphic computing element consisting of a network of spiking neurons implemented in SystemVerilog.

## Components
- Neuron model implementation
- Multi-input synapse
- Network architecture
- SPI interface for external communication

## Implementation Details

### Neuron Model
The neuron model (`neuron.sv`) implements a simplified leaky integrate-and-fire (LIF) model with:
- Membrane potential accumulation
- Leakage mechanism
- Threshold-based firing
- Refractory period

### Network Architecture
The network (`network.sv`) connects multiple neurons together with:
- Configurable topology
- Weight adjustments for synaptic connections
- Spike propagation logic

### SPI Interface
The SPI interface (`spi_interface.sv`) provides external control with:
- Configuration register access
- Runtime parameter adjustments
- Neuron state monitoring

## Development Process
[Detailed description of your development process, challenges faced, and solutions]

## Testing
The project includes several testbenches:
- `neuron_tb.cpp`: Tests individual neuron behavior
- `network_tb.cpp`: Validates network-level functionality
- `standalone_spi_test.cpp`: Verifies SPI communication protocol

## Results
[Summary of results, waveforms, or performance metrics]

## Future Improvements
[Ideas for extending the project]
