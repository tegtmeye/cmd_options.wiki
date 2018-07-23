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

1. The same option can be specified multiple times in **program_options** but wrapping the option's type in a `std::vector` in `po::value`. On the surface, it may seem like simply wrapping the output type in a `std::vector` may be cleaner but it sets up some fundamental issues when the same `variable_map` key is shared. For example, the **program_options** example includes a positional option (operand) with the same `variable_map` key and sets it to be allowed an unlimited number of times. What if it was specified only once? What is the resulting type to be extracted from the `variable_map`? A `std::vector` or `std::string`?

   **program_options**:
   ```
   ...
   ("input-file", po::value< vector<string> >(), "input file")
   ...
   ```

   Allowing multiple occurrences is handled by setting (or relaxing) constraints in **cmd_options**. Since the `variable_map` IS a `std::multimap`, access to the results is always the same.

   **cmd_options**:
   ```
   ...
   co::make_option("input-file",co::value<std::string>(),"input file"),
   ...
   ```

1. Allowing operands are specified by creating and instance of a `po::positional_options_description` with `variable_map` keys and the number of times it can be used. It must then be added to the parser via some clumsy syntax.

   **program_options**:
   ```
   ...
   po::positional_options_description p;
   p.add("input-file", -1);

   po::variables_map vm;
   po::store(po::command_line_parser(ac, av).
             options(desc).positional(p).run(), vm);
   ...
   ```

   The same result is accomplished by simply adding a properly constrained operand to the base `co::options_group`. Like the **program_options** example, it has a shared `variable_map` key with an operand.


   **cmd_options**:
   ```
   ...
   co::make_operand("input-file",co::value<std::string>())
   ...
   ```

[Previous: Boost Program Options Multiple Sources](Boost-Program-Options-Multiple-Sources) | [Next: Boost Regex](Boost-Program-Options-Regex)