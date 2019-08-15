# High-level picture

Shown below is a high-level diagram which should help explain what each file in the design is used for:

![](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/Verilog%20Modules.png)

Refer to the comments at the top of each file for more details on each particular block.

## More detailed high-level picture

The only error in the above diagram is that it only shows two memory buffers inside `packetmem.v`. In fact, I upgraded this to three buffer, and put together quite a bit of glue logic to make it happen. This diagram adds in all that extra detail:

![Detailed high level picture](https://github.com/esophagus-now/fpga-bpf/raw/nodiv/Figures/Verilog%20Modules%20(detailed).png)
