The documentation for Boost's **program_options** doe not discuss how to handle option mutual exclusivity and dependency but it does contain an example. As of this writing, it could be found under `example/real.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_real.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_real.cc).

This examples demonstrates some of the built-in advantages of **cmd_options** over **program_options**. Most differences between the two examples have been previously discussed. The main difference is handling mutual exclusion; one or the other but not both also known as XOR, and mutual dependency; if you have A then B must also provide B. In **cmd_options**, mutual dependency is known as _mutual inclusion_.

In **program_options**, mutual (in)exclusion is accomplished by writing a custom validator that runs after argument parsing. A reasonable solution is provided in the example:

**program_options**:
```C++
/* Auxiliary functions for checking input for validity. */

/* Function used to check that 'opt1' and 'opt2' are not specified
   at the same time. */
void conflicting_options(const variables_map& vm,
                         const char* opt1, const char* opt2)
{
    if (vm.count(opt1) && !vm[opt1].defaulted()
        && vm.count(opt2) && !vm[opt2].defaulted())
        throw logic_error(string("Conflicting options '")
                          + opt1 + "' and '" + opt2 + "'.");
}

/* Function used to check that of 'for_what' is specified, then
   'required_option' is specified too. */
void option_dependency(const variables_map& vm,
                        const char* for_what, const char* required_option)
{
    if (vm.count(for_what) && !vm[for_what].defaulted())
        if (vm.count(required_option) == 0 || vm[required_option].defaulted())
            throw logic_error(string("Option '") + for_what
                              + "' requires option '" + required_option + "'.");
}
```

