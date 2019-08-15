[TODO: Add pictures, make text clearer, etc...]

# Ping-pang-pung controller in `packetmem.v`

This was an ordeal. Every time I thought I had it completely figured out, another irritating detail would come up. Anyway, I ended up having to make quite a few Verilog modules; `packetmem.v` was much harder to do than the BPF CPU itself. Well, anyway, here's a picture showing how all the different parts are connected:

![Ping pang pung controller](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/pingpangpung.png)

# The idea of job queues in `p3ctrl.v`

Each "agent" (i.e. the snooper, CPU, or forwarder) has a small FIFO queue of buffers to operate on. Since there are only three buffers to begin with, the queues only need to have space for three elements. When the agent signals that it is finished operating on its current buffer, that buffer is then added to the next agent's queue. For example, once the snooper is done reading in a packet, it adds the newly filled buffer to the CPU's queue. The CPU will then run the BPF program and decide whether to accept the packet (and enqueue it on the forwarder's queue) or reject it (and enqueue it back on the snooper's queue).

The following picture shows what might happen to the queues under certain circumstances. At first, all buffers are in the snooper's queue. As soon as the snooper finishes writing a packet into the ping buffer, the ping buffer is added to the CPU's queue (and the snooper can start writing to the pang buffer). At any given moment, the "head" of each queue is used to wire up an agent to a particular buffer (and if the queue is empty, the corresponding agent is disabled).

![Job queues](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/Job%20Queues.png)

Actually, I spent a long time coming up with this. I had about 5 fairly different ideas for implementing the arbitration logic, and in the end I picked the job queue method since it was the simplest to understand (and thus had a good chance of being the most efficient).

Note that in theory, since each buffer appears exactly once, there are only 60 possible arrangements for the jobs in the queues. This means that there might be some super-slick state machine you could make with only 6 bits of state. However, it's unlikely that it would use any less area; the only way it would be more efficient is if the next-state and output logic had some really clean implementation.