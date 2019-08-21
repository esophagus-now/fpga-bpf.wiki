# What this wiki is

I'm working on filling this wiki with information on the design. My goal is to make it somewhat possible to understand the code I wrote to make this project work.

Maybe in the future (when the design is more stable and battle-tested) I'll start adding instructions for actually using it.

## Terminology

- **BPF CPU**: The actual CPU that reads and executes packet filter code
- **Packet memory**: The buffers used to store packets while the CPU decides whether or not to accept them
- **Code memory**: Read only memory which stores the packet filter code (note: it's only read-only for the CPU; there is a write interface to allow a user to change the filter at runtime)
- **BPF VM**: The CPU, packet memory, and code memory. Essentially, this has an interface for uploading new filter code, writing new packets, and reading out accepted packets.
- **Snooper**: A circuit (external to the BPF VM) which looks at wires in an FPGA and writes relevant data into packet memory
- **Forwarder**: A circuit (external to the BPF VM) which reads accepted packets from packet memory and sends them somewhere else (such as over the network or into off-chip memory)

## High-level picture

Shown below is a high-level diagram which should help explain what each file in the design is used for:

![](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/Verilog%20Modules.png?)

Refer to the comments at the top of each file for more details on each particular block.

Note that there are three memory buffers in the packet memory. This is because I have three "agents": the snooper, the BPF CPU, and the forwarder. To allow (the chance for) all three to run in parallel, I need three separate buffers which I call ping, pang, and pung.

I did my best to explain the inner workings of the BPF CPU on the "Design of the BPF CPU" page. The fairly messy logic needed to arbitrate the memory buffers is explained in more detail on the "Ping Pang Pung Controller" page. Finally, I'm trying to maintain a page of important little details that don't really belong anywhere else.

## More detailed high-level picture

Open this image in a new tab to zoom in

![Detailed high level picture](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/Verilog%20Modules%20(detailed).png?)
