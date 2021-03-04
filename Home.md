# Welcome to the FORCE-RISCV wiki!

## What is FORCE-RISCV?

FORCE-RISCV is an open-source RISCV Instruction Stream Generator (ISG), a powerful verification tool for RISC-V based CPU design,
developed and released by IC-Lab of Futurewei Technologies, contributed to the OpenHW Group under Apache 2.0 license.

The FORCE-RISCV Instruction Stream Generator (ISG)：
* Supports 64-bit version of RISC-V with RV64I, M, A, Zicsr, F, D, C extensions, Machine, Supervisor, User modes.
* Supports dynamic ISS interaction, dynamic Virtual Memory management, loops, configurable state transition.
* It has powerful and extensible Python scriptable API based test template writing framework.
* Supports Vector extension V0.9.
* Supports full paging exception control.
* Future release will include but not limited to advanced memory sub-system verification features, advanced resource dependency, and 32-bit version of RISC-V.

## Getting Started

FORCE-RISCV is available for download at https://github.com/openhwgroup/force-riscv

Simply download and start using.  Following is a sample bash script to download and compile the tool:

<pre>
#!/bin/bash

git clone https://github.com/openhwgroup/force-riscv

export FORCE_CC=/usr/bin/g++
export FORCE_PYTHON_VER=3.6
export FORCE_PYTHON_LIB=/usr/lib/x86_64-linux-gnu/
export FORCE_PYTHON_INC=/usr/include/python3.6

cd force-riscv
make |& tee make.log
make tests |& tee make_tests.log

# Run example test generation
fpath=`pwd`
export FORCE_PATH=${fpath}

cd ..
mkdir riscv_tests
cd riscv_tests
$FORCE_PATH/utils/regression/master_run.py -f $FORCE_PATH/examples/riscv/_def_fctrl.py -c $FORCE_PATH/utils/regression/config/_def_riscv_fcfg.py -k all

</pre>

