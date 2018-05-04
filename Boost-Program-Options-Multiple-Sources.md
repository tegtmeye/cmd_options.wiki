The documentation for Boost's program_options provides an example that creates a config file with common settings which is parsed together with those provided on the command line. As of this writing, it could be found under `example/multiple_sources.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_multiple_sources.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_multiple_sources.cc).

This example is approximately the same number of lines of code and complexity between the two libraries. Some basic differences between the two libraries are discussed in the [previous](Boost-Program-Options-First-Example) example. Additional differences found in this example are:

1. The default values for each of `opt` and `config_file` are stored directly in the standalone variables in **cmd_options** as opposed to a `default_value` parameter in **program_options**. The notion of a _default_ value is not provided in **cmd_options** for [various reasons](Versus-Boost-Program-Options#implicit-is-not-the-same-as-default_value). Storing the default value directly in the standalone variable works in this example because the `variable_map` is never used for this key. If it were, it would be better to pre-populate the `variable_map` with the default values instead of using a standalone variable because the two are out of sync in the case where the option was not provided. That is, the standalone variable has a value and the key/value is missing in the `variable_map`.

   **program_options**:
   ```
   int opt;
   string config_file;
   ...
   generic.add_options()
       ("config,c", po::value<string>(&config_file)->default_value("multiple_sources.cfg"),
             "name of a file of a configuration.")
       ;
   ...
   config.add_options()
       ("optimization", po::value<int>(&opt)->default_value(10),
             "optimization level")
   ```

   **cmd_options**:
   ```
   int opt = 10;
   std::string config_file{"co_multiple_sources.cfg"};

   co::options_group generic{
     ...
     co::make_option("config,c",co::value<std::string>(&config_file),
       "name of a file of a configuration.",co::constrain().occurrences(0,1)),
     ...
     co::options_group config{
       co::make_option("optimization", co::value<int>(&opt),
         "optimization level", co::constrain().occurrences(0,1)),
   ```

