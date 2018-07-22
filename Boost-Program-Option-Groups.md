The documentation for Boost's program_options provides an example that partitions options based on specific sources, adds structure (for example in help messages), and hide certain options from printing. As of this writing, it could be found under `example/option_groups.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_option_groups.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_option_groups.cc).

This example is approximately the same number of lines of code and complexity between the two libraries. Some basic differences between the two libraries are discussed in the [previous](Boost-Program-Options-First-Example) example. Additional differences found in this example are:

1. The `all` `options_group` contains each of the other `options_groups` but must be concatenated together using `std::vector` utilities which isn't as clean as the `add` method in *program_options*.

   **program_options**:
   ```
   ...
   options_description all("Allowed options");
   all.add(general).add(gui).add(backend);
   ...
   ```

   **cmd_options**:
   ```
   ...
   co::options_group all;
   all.insert(all.end(),general.begin(),general.end());
   all.insert(all.end(),gui.begin(),gui.end());
   all.insert(all.end(),backend.begin(),backend.end());
   ...
   ```

1. There is no `visible` `options_group` because printing the groups is decoupled from the aggregation. That is to say, there is no need to create a new `options_group` containing the `general` and `gui` group for the purposes of printing.

   **program_options**:
   ```
   ...
   options_description visible("Allowed options");
   visible.add(general).add(gui);
   ...
   ```

1. The parsing behavior in **program_options** when there are optional, option-arguments could be interpreted as different than expected

[Previous: Boost Program Options First Example](Boost-Program-Options-First-Example) | [Next: Boost Program Options Multiple Sources](Boost-Program-Options-Multiple-Sources)