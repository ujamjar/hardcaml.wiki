# Potential projects

# Infrastructure

**hardcaml-llvm**

Difficulty: ★★☆☆☆ (with some knowledge of llvm)

A LLVM based, cycle accurate, simulation backend.  There is an old implementation in the staging directory which should be split out into a new repository.  The only missing feature from it was memories, which should be implemented.  Could consider a rewrite atop the higher level imperative library to simplify the code significantly.

**hardcaml-hls**

Difficulty: Initially ★★☆☆☆, then ★★★★★

This converts a imperative style algorithmic description into a hardware design.  I have code for the front end, ssa+basic block conversion and the initial clique partitioning steps.  It should actually be fairly close to being able to generate a verilog design.

The hard part is the optimisation layers needed to run to generate efficient code and extract different architectures, but they can be added over time.

**hardcaml-gaa**

Difficulty: ★★★★★

Guarded atomic actions DSL.  There is some simple infrastructure code available.  Quite a few sub-projects; code generation for FRL, MRL constraints inference, code generation for MRL, DSL interface.

**hardcaml-framework**

Difficulty: ★☆☆☆☆

As used in hardcaml-examples, turns out to be quite a nice little design flow for setting up hardcaml based projects.

Split framework out of hardcaml-examples, add javascript backend.

**hardcaml-firrtl**

Difficulty: ★★☆☆☆ (???)

Convert upcoming FIRRTL imtermediate representation (from the Chisel folk) into a hardcaml circuit.  Should allow hardcaml access to the ucb risc-v designs.  Chisel could also use hardcaml based tools.

# Soft CPU cores

**harcaml-mor1kx**

Difficulty: ★★☆☆☆

The mor1kx has been ported to hardcaml, but not tested.  Using the hardcaml-vpi interface, we could do cosimulation with the ported hardcaml design and the actual rtl, uncover and fix any conversion errors.  Not a particularly difficult project, but quite a big one.  Need to go through a dozen or so lower level modules, then start building bigger chunks of the design.  In the early stages I think a fairly generic, randomised test strategy (just bit bang the ports with random junk) might work quite well.

**hardcaml-riscv**

Difficulty: ★★★☆☆

Design a risc-v cpu core ground up in hardcaml.  Maybe 3 or so stages of development

1. Design pipeline (with forwarding and hazard detection), but a simple (instruction) memory (ie ROM).
2. Implement caches and a more realistic (ie variable latency) memory architecture.
3. Deal with exceptions/interrupts and add MMU.

Stage 1 should be fairly easy.  2 and 3 will be more involved.  Each stage produces something that has some use on it's own.

# Cores

**hardcaml-libz**

Difficulty: ★★★★☆

Compression would be a very useful core to have.  libz seems a good target as it is widely used, especially for HTTP communications.  Looking at lz4 may also be worthwhile.

**hardcaml-jpeg**

Difficulty: ★★☆☆☆

A JPEG encoder and/or decoder.  Can base the DCT off the RAC code in hardcaml-examples.

**hardcaml-re**

Difficulty: ★★★☆☆

Regular expression compiler.  A simple matching engine should be pretty easy.  Add backtracking and extracting sub-matches and this becomes a lot harder.

**hardcaml-zinc**

Difficulty: ★★★★☆

An implementation of the Ocaml ZINC bytecode interpreter as a hardware statemachine married to a RISC cpu core to run the C/runtime parts.  Then target it at the Ocamllabs multicore runtime and fit as many ZINC cores as possible on an FPGA.  Oh what fun!