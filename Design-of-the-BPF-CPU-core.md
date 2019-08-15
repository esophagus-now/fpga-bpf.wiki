## Intro: Formal Methods and Literate Programming

I've discovered a few mistakes in my controller for the BPF CPU.

Although I'm tracking them down using simulations (and fixing them one by one) there's no real guarantee that I will find all bugs that way.

One approach would be to use formal methods to "prove" that there are no more bugs. However, formal methods are only as good as your own formal specification (and what if there are bugs in your spec?). Anyway, I decided to use a different method for "proving" that my design is bug free: explaining it.

## Datapath

First, let's look at a schematic of the processor datapath. Below is my own drawing that I was referencing. (Open image in new tab to zoom in)

![BPF CPU Datapath](https://github.com/esophagus-now/fpga-bpf/raw/master/Figures/BPF%20CPU%20Datapath.png?)

## Controller FSM

The controller is a simple-ish FSM which correctly sets all the select and enable lines in the datapath, depending on the instruction. Here is a quick-n-dirty drawing of the state transition diagram:

![Ugly state diagram](https://github.com/esophagus-now/fpga-bpf/raw/nodiv/Figures/BPF%20CPU%20State%20diagram.png?)

Now, one thing that has always confused me is that processors have a separate "decode" state. So, in my controller, the state which I call "decode" actually performs the first step of the instruction that was just fetched. 

### Everything except the complicated logic

The following code is taken from the old version of `bpfvm_ctrl.v` and should represent the FSM diagram from above. Note that I rewrote it in a different style, which helped Vivado synthesize a more efficient circuit with far less "incidental" logic. At some point I need to bite the bullet and add a discussion of the new code to this page...

```verilog
always @(posedge clk) begin
    //TODO: reset logic
    state <= next_state;
end
    
always @(*) begin
	{A_en, X_en, PC_en, PC_rst,
	regfile_wr_en, packet_mem_rd_en, 
	inst_mem_rd_en, accept, reject} = 0;	//Reset "dangerous" control bus lines to 0
							//Note the use of the blocking assignment
	case (state)
	//TODO: logic for the rst line
		reset: begin
			if (mem_ready) next_state = fetch;
			else next_state = reset;
		end fetch: begin
			PC_sel = `PC_SEL_PLUS_1; //Select PC+1
			PC_en = 1'b1;   //Update PC
			inst_mem_rd_en = 1'b1; //Enable reading from memory
				
			next_state = decode; //Need to wait a cycle for memory read
		end decode: begin
			<<<COMPLICATED LOGIC>>>
		end write_mem_to_A: begin
			A_en = 1'b1;
			A_sel = `A_SEL_PACKET_MEM;
			next_state = fetch;
		end write_ALU_to_A: begin
			A_en = 1'b1;
			A_sel = `A_SEL_ALU;
			next_state = fetch;
		end write_mem_to_X: begin
			X_en = 1'b1;
			X_sel = `X_SEL_PACKET_MEM;
			next_state = fetch;
		end msh_write_mem_to_X: begin
			X_en = 1'b1;
			X_sel = `X_SEL_MSH;
			next_state = fetch;
		end countdown: begin
			//This is used to wait for long ALU operations
			delay_count = delay_count - 1;
			if (delay_count == 0) begin
				next_state = dest_state_after_countdown;
			end
		end
	endcase
end    
```
The bit that says `<<<COMPLICATED LOGIC>>>` is almost 200 lines of spaghetti code. But with that hidden away, we can take a look at everything else, and make sure it matches the FSM diagram.

First, we have an `always @(posedge clk)` block that updates the state at each clock cycle. As you can see, I haven't bothered with the reset logic yet, but I'll have to do it eventually.

Now we have an `always @(*)` block for the next state logic. One important detail: to save myself the trouble of resetting the "dangerous signals" (i.e. those that could cause a write to A, X, PC, or memory when we don't intend it) in every single state, I use the blocking assignment operator to set them to zero. In this case I'm just letting the synthesizer do the work of setting it to zero instead of saying ti explicitly.

Now we go into the `case(state)` statement.
- If we are in the reset state, we only leave it when `packetmem.v` signals that the memory is ready; otherwise we loop back into reset. If we do leave, the next state is fetch.
- If we are in the fetch state, we do two things. First, we set `inst_mem_rd_en` high. This uses the **current** value of `PC` to index the instruction memory (and on the next cycle, `inst_mem_rd_data` will hold the instruction). Secondly, we select "increment by 1" and set `PC_en` high. This means that by the next clock cycle, PC is already pointing to the next instruction (but `inst_mem_rd_data` will hold the current instruction).
- If we are in the decode state, we do some complicated thinking. This is discussed below.
- If we are in the `write_mem_to_A` state, we select the packet memory on A's multiplexer and set `A_en` high. By the next clock cycle, `A` will have the correct value. Note that we could be more optimal here: instead of setting the next state to fetch, we could actually perform the fetch in this state and go right to decode. I decided this was overkill, but it would work.
- If we are in the `write_ALU_to_A` state, we select the ALU output on A's multiplexer and set `A_en` high. By the next clock cycle, `A` will have the correct value. We could apply the same fetching optimization here.
- If we are in the `write_mem_to_X` state, we select the packet memory on X's multiplexer and set `X_en` high. By the next clock cycle, `X` will have the correct value. We could apply the same fetching optimization here.
- If we are in the `msh_write_mem_to_X` state, we select the `(packet memory & 0xF) << 2` input on X's multiplexer and set `X_en` high. By the next clock cycle, `X` will have the correct value. We could apply the same fetching optimization here. No, I don't know why this is a separate instruction.

### The complicated logic, Part 1 of 3: State transition table for `current state = decode`

A summary of the "complicated outputs" and the next state logic is given in the following table. This represents what the FSM should do in the "`decode`" state. 

(Note: this is a regular state transition table, but where I haven't shown "current state" as one of the columns. This is because it's always `decode`; the other members of the state transition table are described in the immediately preceding section).

| Opcode class | Params | Outputs                                                                                            | Next State         | Comments                                      |
|--------------|--------|----------------------------------------------------------------------------------------------------|--------------------|-----------------------------------------------|
| LD           | IMM    | A_sel = IMM; A_en = 1;                                                                             | fetch              | A = IMM                                       |
|              | ABS    | addr_sel = ABS; packmem_rd_en = 1; (transfer_sz already handled with assign stmt)                  | write_mem_to_A     | A = mem[IMM]                                  |
|              | IND    | addr_sel = IND; packmem_rd_en = 1; (transfer_sz already handled with assign stmt)                  | write_mem_to_A     | A = mem[X + IMM]                              |
|              | MEM    | A_sel = regfile; A_en = 1; (regfile_addr already handled in datapath)                              | fetch              | A = regfile[IMM & 0xF]                        |
|              | LEN    | A_sel = packetlen; A_en = 1;                                                                       | fetch              | A = (packet length)                           |
|              |        |                                                                                                    |                    |                                               |
| LDX          | IMM    | X_sel = IMM; X_en = 1;                                                                             | fetch              | X = IMM                                       |
|              | ABS    | addr_sel = ABS; packmem_rd_en = 1; (transfer_sz already handled with assign stmt)                  | write_mem_to_X     | X = mem[IMM]                                  |
|              | IND    | addr_sel = IND; packmem_rd_en = 1; (transfer_sz already handled with assign stmt)                  | write_mem_to_X     | X = mem[X + IMM]                              |
|              | MEM    | X_sel = regfile; X_en = 1; (regfile_addr already handled in datapath)                              | fetch              | X = regfile[IMM & 0xF]                        |
|              | LEN    | X_sel = packetlen; X_en = 1;                                                                       | fetch              | X = (packet length)                           |
|              | MSH    | addr_sel = ABS; packmem_rd_en = 1;                                                                 | msh_write_mem_to_X | X = (mem[IMM] & 0xF) << 2                     |
|              |        |                                                                                                    |                    |                                               |
| ST           | N/A    | regfile_sel = A; regfile_wr_en = 1; (regfile_addr already handled in datapath)                     | fetch              | regfile[IMM & 0xF] = A                        |
|              |        |                                                                                                    |                    |                                               |
| STX          | N/A    | regfile_sel = X; regfile_wr_en = 1; (regfile_addr already handled) in datapath)                    | fetch              | regfile[IMM & 0xF] = X                        |
|              |        |                                                                                                    |                    |                                               |
| ALU          | (any)  | A_sel = ALU_out; A_en = 1; (ALU_op_sel and ALU_B_sel already handled in datapath)                  | fetch              | A = ALU(A,B)                                  |
|              |        |                                                                                                    |                    |                                               |
| JMP          | JA     | PC_inc_sel = IMM; PC_en = 1;                                                                       | fetch              | PC += IMM                                     |
|              | JEQ    | if (eq) PC_inc_sel = jt; else PC_inc_sel = jf; PC_en = 1; (ALU_B_sel already handled in datapath)  | fetch              | if (A == B) PC += jt else PC += jf            |
|              | JGT    | if (gt) PC_inc_sel = jt; else PC_inc_sel = jf; PC_en = 1; (ALU_B_sel already handled in datapath)  | fetch              | if (A > B) PC += jt else PC += jf             |
|              | JGE    | if (ge) PC_inc_sel = jt; else PC_inc_sel = jf; PC_en = 1; (ALU_B_sel already handled in datapath)  | fetch              | if (A > B) PC += jt else PC += jf             |
|              | JSET   | if (set) PC_inc_sel = jt; else PC_inc_sel = jf; PC_en = 1; (ALU_B_sel already handled in datapath) | fetch              | if (A & B != 0) PC += jt else PC += jf        |
|              |        |                                                                                                    |                    |                                               |
| RET          | IMM    | if (IMM_is_zero) cpu_rej = 1; else cpu_acc = 1;                                                    | reset              | if (IMM == 0) return false; else return true; |
|              | X      | if (X_is_zero) cpu_rej = 1; else cpu_acc = 1;                                                      | reset              | if (X == 0) return false; else return true;   |
|              | A      | if (A_is_zero) cpu_rej = 1; else cpu_acc = 1;                                                      | reset              | if (A == 0) return false; else return true;   |
|              |        |                                                                                                    |                    |                                               |
| MISC         | TAX    | X_sel = A; X_en = 1;                                                                               | fetch              | X = A                                         |
|              | TXA    | A_sel = X; A_en = 1;                                                                               | fetch              | A = x                                         |


So yeah it's pretty messy. But, as far as I know there isn't really a much better to do it, so our job now is to go through the Verilog and make sure that what we wrote corresponds to what we want. 

### The complicated logic, Part 2 of 3: Comparing Verilog code to state transition table

This next code excerpt is meant to be "copy-pasted" into the previous excerpt.

```verilog
<<<COMPLICATED LOGIC>>> = 
case (opcode_class)
	`BPF_LD: begin //LD
		<<<LD CODE>>>
	end `BPF_LDX: begin //LDX
		<<<LDX CODE>>>
	end `BPF_ST: begin //ST
		//scratch_mem[imm] = A
		regfile_wr_en = 1'b1;
		regfile_sel = `REGFILE_IN_A;
		//Note that datapath already takes care of regfile address
			
		next_state = fetch;
	end `BPF_STX: begin //STX
		//scratch_mem[imm] = X
		regfile_wr_en = 1'b1;
		regfile_sel = `REGFILE_IN_X;
		//Note that datapath already takes care of regfile address
			
		next_state = fetch;
	end `BPF_ALU: begin //ALU
		//Here we have A op= [X|K], with the exception of the NOT operator
		//It so happens that ALU_sel and B_sel are already taken care of.
		//The only thing I really want to do now is make sure enough clock
		//cycles go by.
		A_sel = `A_SEL_ALU;
			
		//Assume +,-,|,&,^ are single-cycle
		//Assume <<, >>, *, /, % take 32 cycles
		case (ALU_sel)
			`BPF_ADD,`BPF_SUB, `BPF_OR, `BPF_AND, `BPF_XOR:
				next_state = write_ALU_to_A;
			default: begin
				delay_count = 'd31;
				dest_state_after_countdown = write_ALU_to_A;
					
				next_state = countdown;
			end
		endcase
	end `BPF_JMP: begin //JMP
		//Except for JA, all the jump types use A and B in the ALU
		//It so happens that B is already selected correctly
		
		if (jmp_type == `BPF_JA) begin
			PC_sel = `PC_SEL_PLUS_IMM;
		end else if (
			(jmp_type == `BPF_JEQ && eq) ||
			(jmp_type == `BPF_JGT && gt) ||
			(jmp_type == `BPF_JGE && ge) ||
			(jmp_type == `BPF_JSET && set)
		) begin
			PC_sel = `PC_SEL_PLUS_JT;
		end else begin
			PC_sel = `PC_SEL_PLUS_JF;
		end
		PC_en = 1'b1;
			
		next_state = fetch;
	end `BPF_RET: begin //RET
		//I hope Vivado is smart enough to optimize this
			
		if (retval == `RET_IMM && !imm_is_zero) begin
			accept = 1;
		end else if (retval == `RET_X && !X_is_zero) begin
			accept = 1;
		end else if (retval == `RET_A && !A_is_zero) begin
			accept = 1;
		end else begin
			reject = 1;
		end
			
		next_state = reset;
			
	end `BPF_MISC: begin //MISC
		if (miscop == 0) begin //TAX
			X_sel = `X_SEL_A;
			X_en = 1'b1;
		end else begin //TXA
			A_sel = `A_SEL_X;
			A_en = 1'b1;
		end
			
		next_state = fetch;
	end default: begin
		next_state = reset; //ERROR!
	end
endcase
```

In the above code, I've separated out the most complicated parts (which have to do with `LD` and `LDX` instructions. These parts are given below, but I wanted to start with the simpler stuff.

I recommend duplicating this webpage in another window, and reading the following text side-by-side with the state transition table. (I mean, that's what I did in order to write it in the first place).

 - **`ST`**: Here, we want to store the contents of `A` into the register pointed at by the lower 4 bits of the immediate. The datapath already wires in the address to the register file. We need to select the right value for `idata`, and enable writing. Since the write will happen at the next clock edge, we can go to the fetch state.
 - **`STX`**: Exactly the same as `ST`, but we will select `X` isntead.
 - **`ALU`**: Here, we want to use bits 7-4 in the opcode as the `op_sel` on the ALU. The datapath already takes care of this. We also want to use bit `3` to select the `B` operand (which can be `X` or the immediate). Once again, the datapath takes care of this. At this point, I made a very questionable design decision: my ALU does not support any multi-cycle operations (yet). So, we select `ALU_out` as the input to `A` and assert `A`'s write enable. The next cycle is fetch.
 - **`JMP`**: 

[TODO: finish this? I mean, I'm really starting to wonder if it's worth the trouble. Not to mention that I pretty much rewrote the entire controller since I started writing this documentation...]

### The complicated logic, Part 3 of 3: Last part of Verilog code for state transition table

And finally, here are the last few bits of code needed to finish the controller:

```verilog
<<<LD CODE>>> =

//Does this LD use the immediate, packet memory, scratch memory, or length?
if (addr_type == `BPF_IMM) begin //immediate
	A_sel = `A_SEL_IMM;
	A_en = 1'b1;
		
	next_state = fetch;
end else if (addr_type == `BPF_MEM) begin //scratch memory
	//Note that datapath already takes care of regfile address
	A_sel = `A_SEL_MEM;
	A_en = 1'b1;
		
	next_state = fetch; //We can get away with this because I'm using
	//distributed RAM ("asynchronous" reads) in the register file
	//That is, I don't need to wait a clock cycle for the data to be
	//ready.
end else if (addr_type == `BPF_LEN) begin
	A_sel = `A_SEL_LEN;
	A_en = 1'b1;
		
	next_state = fetch;
end else if (addr_type == `BPF_ABS) begin //packet memory, absolute addressing
	addr_sel = `PACK_ADDR_ABS;
	packet_mem_rd_en = 1'b1;
	//transfer size already taken care of
		
	next_state = write_mem_to_A;
end else if (addr_type == `BPF_IND) begin //packet memory, indirect addressing
	addr_sel = `PACK_ADDR_IND;
	packet_mem_rd_en = 1'b1;
	//transfer size already taken care of
		
	next_state = write_mem_to_A;
end else begin
	//This is an error
	next_state = reset;
end
```

along with
```verilog
<<<LDX CODE>>> = 

//Does this use the immediate, packet memory, scratch memory, or length?
if (addr_type == `BPF_IMM) begin //immediate
	X_sel = `X_SEL_IMM;
	X_en = 1'b1;
		
	next_state = fetch;
end else if (addr_type == `BPF_MEM) begin //scratch memory
	//Note that datapath already takes care of regfile address
	X_sel = `X_SEL_MEM;
	X_en = 1'b1;
		
	next_state = fetch; //We can get away with this because I'm using
	//distributed RAM ("asynchronous" reads) in the register file
	//That is, I don't need to wait a clock cycle for the data to be
	//ready.
end else if (addr_type == `BPF_LEN) begin
	X_sel = `X_SEL_LEN;
	X_en = 1'b1;
		
	next_state = fetch;
end else if (addr_type == `BPF_ABS) begin //packet memory, absolute addressing
	addr_sel = `PACK_ADDR_ABS;
	packet_mem_rd_en = 1'b1;
	//transfer size already taken care of
		
	next_state = write_mem_to_X;
end else if (addr_type == `BPF_IND) begin //packet memory, indirect addressing
	addr_sel = `PACK_ADDR_IND;
	packet_mem_rd_en = 1'b1;
	//transfer size already taken care of
		
	next_state = write_mem_to_X;
end else if (addr_type == `BPF_MSH) begin //That weird MSH instruction
	addr_sel = `PACK_ADDR_ABS;
	packet_mem_rd_en = 1'b1;
	//transfer size already taken care of
		
	next_state = msh_write_mem_to_X;
end else begin
	//This is an error
	next_state = reset;
end
```

[TODO: talk about the above code]