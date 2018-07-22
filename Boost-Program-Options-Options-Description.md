The documentation for Boost's program_options provides an example that accepts the same option multiple times but also introduces operands. As of this writing, it could be found under `example/options_descriptions.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_options_descriptions.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_options_description.cc).

This example is approximately the same number of lines of code and complexity between the two libraries. Some basic differences between the two libraries are discussed in the previous examples. Additional differences found in this example are:

1. Since *program_options* supports *default values* or the ability to set the `variable_map`'s key (or the directly assigned variable `portnum` in this case) even if the option is never seen, there is an extra argument to the `default_value` method to provide a custom printed value in the automatically-formatted help message. In this example, 'no' would be printed for the default value instead of '0'.

   **program_options**:
   ```
   ...
   ("listen,l", po::value<int>(&portnum)->implicit_value(1001)
        ->default_value(0,"no"),
        "listen on a port.")
   ...
   ```

   Since **cmd_options** does not support the functionality of a *default value* on [purpose](Versus-Boost-Program-Options#implicit-is-not-the-same-as-default_value), to print any such default value implemented outside of the library needs to be placed in the option's long description.

   **cmd_options**:
   ```
   ...
   co::make_option("listen,l",co::value<int>(&portnum).implicit(1001),
     "listen on a port. Default is no.", co::constrain().occurrences(0,1)),
   ...
   ```
