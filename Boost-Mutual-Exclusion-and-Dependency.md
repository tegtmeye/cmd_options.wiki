The documentation for Boost's **program_options** does not discuss how to handle option mutual exclusivity and dependency but it does contain an example. As of this writing, it could be found under `example/real.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_real.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_real.cc).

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

...

store(parse_command_line(argc, argv, desc), vm);

...

conflicting_options(vm, "output", "two");
conflicting_options(vm, "output", "body");
conflicting_options(vm, "output", "mainpackage");
conflicting_options(vm, "two", "mainpackage");
conflicting_options(vm, "body", "mainpackage");

conflicting_options(vm, "two", "body");
conflicting_options(vm, "libmakfile", "mainpackage");
conflicting_options(vm, "libmakfile", "mainpackage");

option_dependency(vm, "depends", "mainpackage");
option_dependency(vm, "sources", "mainpackage");
option_dependency(vm, "root", "mainpackage");
```

Checking for mutual (in)exclusivity is such a common task that **cmd_options** provides built-in support for this as part of the supplied constraints. Simply provide a list of the `variable_map` keys that should be checked for each. If the constraint is violated an `co::occurrence_error` exception is thrown.

**cmd_options**:
```C++
...
co::make_option("output,o", co::value<std::string>(),
  "pathname for output",
  co::constrain().occurrences(0,1).
    mutually_exclusive({"two","body","mainpackage"})),
...
co::make_option("depends,d", co::value<std::string>(&depends),
  "write dependencies to <pathname>",
  co::constrain().occurrences(0,1).
    mutually_inclusive({"mainpackage"})),
...
```

It is important to also understand that constraints checking is only accomplished during _complete_ rather than _incremental_ [argument parsing](Parsing-Arguments). Deferring these checks is needed in many use cases such as when parsing arguments from different sources. For example, if A and B are mutually exclusive but A is parsed from one source and B is parsed in another--a config file for example. Checking for the mutual exclusion can only be accomplished after both sources are read into the combined `variable_map`.

N.B. There are no checks to ensure there are no circular (in)exclusion constraints. For example, *A* cannot include *B* and *B* must include *A*.

[Previous: Boost Program Options Regex](Boost-Program-Options-Regex) | [Next: Boost Custom Syntax](Boost-Custom-Syntax)