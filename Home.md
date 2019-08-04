# High-level picture

Shown below is a high-level diagram which should help explain what each file in the design is used for:

![](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/Verilog%20Modules.png)

Refer to the comments at the top of each file for more details on each particular block.

# System-level Dataflow Graph

This is a diagram I drew a while ago when I was first writing the Verilog code. Basically, it shows how multiple BPFVM cores can each be "snooping" on different connections in the FPGA, and all of them forwarding accepted packets to a central location (such as an ethernet controller or off-chip memory):

![](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/System-level%20DFG.png)

The "snooper" is kind of a placeholder. I'm imagining it as something which looks at some wires in your design, and then streams out what it sees (probably using AXI Stream).

# Ping-pang-pung controller in `packetmem.v`

This was an ordeal. Every time I thought I had it completely figured out, another irritating detail would come up. Anyway, I ended up having to make quite a few Verilog modules; `packetmem.v` was much harder to do than the BPF CPU itself. Well, anyway, here's a picture showing how all the different parts are connected:

![Ping pang pung controller](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/pingpangpung.png)

# The idea of job queues in `p3ctrl.v`

Each "agent" (i.e. the snooper, CPU, or forwarder) has a small FIFO queue of buffers to operate on. Since there are only three buffers to begin with, the queues only need to have space for three elements. When the agent signals that it is finished operating on its current buffer, that buffer is then added to the next agent's queue. For example, once the snooper is done reading in a packet, it adds the newly filled buffer to the CPU's queue. The CPU will then run the BPF program and decide whether to accept the packet (and enqueue it on the forwarder's queue) or reject it (and enqueue it back on the snooper's queue).

Actually, I spent a long time coming up with this. I had about 5 fairly different ideas for implementing the arbitration logic, and in the end I picked the job queue method since it was the simplest to understand (and thus had a good chance of being the most efficient).

Note that in theory, since each buffer appears exactly once, there are only 60 possible arrangements for the jobs in the queues. This means that there might be some super-slick state machine you could make with only 6 bits of state. However, it's unlikely that it would use any less area; the only way it would be more efficient is if the next-state and output logic had some really clean implementation.

# Channel-level Detailed look at "Pipelining"

**NOT PART OF THE DESIGN YET**

This is a very rough draft of how the different modules should be pipelined. I basically drew this to help me make the next round of changes to the code. Specifically, the snooper is sourcing data into the channel pipeline, and if neither the ping or pong buffer is available for writing (for example if the CPU is taking a really long time) then the packet is dropped.

![](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/Channel-level%20pipeline.png)

Again, this is a very early draft. Some of these details may need to change.