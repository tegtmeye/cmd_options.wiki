The documentation for Boost's program_options provides an example that demonstrates how to accept custom types as stored values in the `variable_map` as well as validating option argument input. As of this writing, it could be found under `example/regex.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_regex.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_regex.cc).

This example is approximately the same number of lines of code and complexity between the two libraries. Some basic differences between the two libraries are discussed in the previous examples. Additional differences found in this example are:

1. As previously mentioned, the syntax for defining an option is different between **program_options** and **cmd_options**. It is reprinted here to highlight the custom type `magic_number`.

   **program_options**:
   ```C++
   ...
   ("magic,m", value<magic_number>(), 
        "magic value (in NNN-NNN format)")
   ...
   ```

   **cmd_options**:
   ```C++
   ...
   co::make_option("magic,m",co::value<magic_number>(),
     "magic value (in NNN-NNN format)",co::constrain().occurrences(0,1))
   ...
   ```
