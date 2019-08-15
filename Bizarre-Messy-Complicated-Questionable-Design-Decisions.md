This page tries to clear up parts of the code that are tricky to understand, especially for any of the following reasons:

- Tacit assumptions
- Arbitrary design decisions
- Design decisions made for reasons I'm not sure about
- Belonging to logic which can't really be simplified any further

## Variable-length byte-addressable memory

The packet memory is a little bizarre. I needed a way to read as many as 32 bits from any byte address (in a single cycle). My solution was as follows: given a byte address, we divide it by 4 (by stripping off the least significant two bits) to get a word address. 

Example: CPU requests 16 bits from byte address 7 (`111` in binary). We strip off the last two bits to get address 1. 

We use the packetram's first read port to get the word at this address, and we use the second read port to get the word at the *next* address.

Continuing the example: we get the 32 bit word at address 1, and the 32 bit word at address 2. The last byte of the first word and the first byte of the second word make up the 16 bits requested by the CPU

Well, the technique is to select only parts of the total 64 bits read from memory. The following diagram illustrates the example:

[TODO: add diagram]

## Removing operations from the ALU

While designing the controller, I figured that it would be troublesome to figure out how to handle ALU operations that could take an unknown number of cycles. Also, I was just using the `*`, `/`, and `%` Verilog operators, and basically had no idea what Vivado was synthesizing. This meant I probably had to find or make a math core...

So in the end I looked around and decided that virtually no packet filter program uses these operations. So, I simply chopped them out

## Odd choices in implementation of job queue

If you look at the code for the job queues, you may become extremely angry at how messy the implementation is. Basically, it uses a lot of kludges and shortcuts to get the job done.

First, a queue is implemented as three registers. On each cycle, if a register is empty (i.e. it contains `00` instead of `01`, `10`, or `11`, which signify ping, pang, and pung, respectively) we shift down the values from the other registers.

Also, there a very clunky rule where we always add into the last register (`third`) unless two writes are happening at the same time. In this case, we write into both `second` and `third`.

Finally, in order to avoid waiting for new values to trickle down the FIFO to `first`, the output is actually the earliest non-empty register (selected combinationally).

Yeah, it's not my finest work... but it gets the job done.

One more thing: this implementation wouldn't work in general. It uses the assumption that there can only ever be two writes (or fewer) in a single clock cycle, and that there will always be enough clock cycles for values to trickle down before getting overwritten with new ones. It so happens that this assumption is guaranteed for the very specific use case of arbitrating access to a fixed number of buffers.

What. a. mess.

## Quick-n-dirty hack for getting packet length

For a long time I had no good way of finding the packet length. The options were to force snoopers to provide it as a separate signal, or just keep track of the largest address the snooper wrote to. I decided to do the second one.

Problem is, snoopers write 32 bits at a time, CPUs read 8-32 bits at a time, and forwarders read 64 bits at a time.

And by the way, the max address is not the length! You need to add 1!

So yeah, occasionally I have ad-hoc logic for multiplying/dividing the length...