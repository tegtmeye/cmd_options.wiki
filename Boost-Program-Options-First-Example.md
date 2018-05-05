The documentation for Boost's **program_options** provides a simple first example for how to use the library. As of this writing, it could be found under `example/first.cpp` in the **program_options** source tree. This example handles two options. An equivalent version using the **cmd_options** library can be found under [examples/co_first.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_first.cc).

This example is approximately the same number of lines of code and complexity between the two libraries. Major differences between them are:

1. The `co::options_group` cannot be named like `po:options_description` as the `co::options_group` is simply a C++ STL container. The equivalent functionality is achieved by simply including the name in the out function. Outputting the descriptions are also different. **program_options** overloads the `po::options_description` where **cmd_options** provides a `co::to_string` function.

   **program_options**:
   ```
   po::options_description desc("Allowed options");
   ...
   if (vm.count("help")) {
     cout << desc << "\n";
   ```

   **cmd_options**:
   ```
   po::options_description desc("Allowed options");
   ...
   std::cout << "Allowed options\n" << co::to_string(grp) << "\n";
   ```

1. Both options can only be provided once. In **program_options** `--help` is only allowed once by default and `--compression` is controlled by providing a non-std::vector type in `po::value`. In **cmd_options** this is controlled by setting the number of occurrences on the option's constraints. Incidentally, it isn't clear how to allow an option without a value more than once in **program_options**. Additionally, by specifying a `std::vector<double>` as the type in `po::value` means that `--compression` can be specified more than once but there is no way to restrict it to an exact number of times other than to query the size of the resulting vector after parsing is complete.


   **program_options**:
   ```
   desc.add_options()
     ("help", "produce help message")
     ("compression", po::value<double>(), "set compression level")
   ```

   **cmd_options**:
   ```
   co::options_group grp{
     co::make_option("help","produce help message",
       co::constrain().occurrences(0,1)),
     co::make_option("compression",co::value<double>(),
       "set compression level",co::constrain().occurrences(0,1))
   ```


1. You must parse the command line, store the results, and then notify the variable map that parsing is complete in **program_options** whereas a calling `parse_arguments` achieves the same result in **cmd_options**. Although **program_options** is arguably not as elegant, in this case the additional code is not a meaningful burden.

   **program_options**:
   ```
   po::variables_map vm;
   po::store(po::parse_command_line(ac, av, desc), vm);
   po::notify(vm);
   ```

   **cmd_options**:
   ```
   co::variable_map vm = co::parse_arguments(argv+1,argv+argc,grp);
   ```

1. Access to the stored values is fundamentally different between the two libraries with **program_options** having the edge for this simple example. Both use an `any_cast` interface to extract the stored value but the `variable_map` container is very different. The interface of `po::variable_map` generally mimics a `std::map` whereas `co::variable_map` IS a `std::multimap`. There are concrete advantages is storing the results in a one-to-many associative container but the syntax to access the results is not one of them. As stated in the [Design Philosophy](Introduction#design-philosophy), for better or worse the library uses standard C++ types and containers wherever possible, even if that means some less-than ideal interfaces. 

   **program_options**:
   ```
   if (vm.count("compression")) {
     cout << "Compression level was set to "
          << vm["compression"].as<double>() << ".\n";
   ```

   **cmd_options**:
   ```
   auto &&comp = vm.lower_bound("compression");
   if(comp != vm.end()) {
     std::cout << "Compression level was set to "
               << co::any_cast<double>(comp->second) << ".\n";
   ```

[Previous: Examples](Examples) | [Next: Boost Program Options Multiple Sources](Boost-Program-Options-Multiple-Sources)
