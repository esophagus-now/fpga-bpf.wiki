# High-level picture

Shown below is a high-level diagram which should help explain what each file in the design is used for:

![](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/Verilog%20Modules.png)

Refer to the comments at the top of each file for more details on each particular block.

# System-level Dataflow Graph

This is a diagram I drew a while ago when I was first writing the Verilog code. Basically, it shows how multiple BPFVM cores can each be "snooping" on different connections in the FPGA, and all of them forwarding accepted packets to a central location (such as an ethernet controller or off-chip memory):

![](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/System-level%20DFG.png)

The "snooper" is kind of a placeholder. I'm imagining it as something which looks at some wires in your design, and then streams out what it sees (probably using AXI Stream).

# Channel-level Detailed look at "Pipelining"

This is a very rough draft of how the different modules should be pipelined. I basically drew this to help me make the next round of changes to the code. Specifically, the snooper is sourcing data into the channel pipeline, and if neither the ping or pong buffer is available for writing (for example if the CPU is taking a really long time) then the packet is dropped.

![](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/Channel-level%20pipeline.png)

Again, this is a very early draft. Some of these details may need to change.

# Ping-pong controller in `packetmem.v`

This is my next big job. It's actually fairly tricky to get right, and I might make some changes to `packetram.v`. 