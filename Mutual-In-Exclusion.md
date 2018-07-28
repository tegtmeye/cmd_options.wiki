The documentation for Boost's **program_options** doe not discuss how to handle option mutual exclusivity and dependency but it does contain an example. As of this writing, it could be found under `example/real.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_real.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_real.cc).

This examples demonstrates some of the built-in advantages of **cmd_options** over **program_options**. Some basic differences between the two libraries are discussed in the previous examples. Additional differences found in this example are:

