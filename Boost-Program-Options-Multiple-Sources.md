The documentation for Boost's program_options provides an example that creates a config file with common settings which is parsed together with those provided on the command line. As of this writing, it could be found under `example/multiple_sources.cpp` in the **program_options** source tree. An equivalent version using the **cmd_options** library can be found under [examples/co_multiple_sources.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/co_multiple_sources.cc).

This example is approximately the same number of lines of code and complexity between the two libraries. Some basic differences between the two libraries are discussed in the [previous](Boost-Program-Options-First-Example) example. Additional differences found in this example are:

1. The default values for each of `opt` and `config_file` are stored directly in the standalone variables in **cmd_options** as opposed to a `default_value` parameter in **program_options**. The notion of a _default_ value is not provided in **cmd_options** for [various reasons](Versus-Boost-Program-Options#implicit-is-not-the-same-as-default_value). Storing the default value directly in the standalone variable works in this example because the `variable_map` is never used for this key. If it were, it would be better to pre-populate the `variable_map` with the default values instead of using a standalone variable because the two are out of sync in the case where the option was not provided. That is, the standalone variable has a value and the key/value is missing in the `variable_map`. This behavior is specifically discussed in [Option And Argument Values](Option-And-Argument-Values).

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

1. In **program_options**, there is a third `po::options_description` created containing options that should not be shown to the user. This is not necessary in **cmd_options** as hidden options are directly supported by simply not including the description parameter in `co::make_option`. As an aside, in **program_options** an operand and an option can share the same `variable_map` key which can be useful. It isn't clear how the library behaves when the `composing` attribute is used or not on the option however. In **cmd_options**, `variable_map` keys can be specified for each option and operand and can be freely duplicated as needed.

   **program_options**:
   ```
   // Hidden options, will be allowed both on command line and
   // in config file, but will not be shown to the user.
   po::options_description hidden("Hidden options");
   hidden.add_options()
     ("input-file", po::value< vector<string> >(), "input file")
       ;

   po::options_description cmdline_options;
   cmdline_options.add(generic).add(config).add(hidden);

   po::options_description config_file_options;
   config_file_options.add(config).add(hidden);

   po::options_description visible("Allowed options");
   visible.add(generic).add(config);
   ```

   **cmd_options**:
   ```
   // Declare a group of options that will be
   // allowed both on command line and in a config file. The 'input-file'
   // parameter is hidden
   co::options_group config{
     ...
     co::make_option("input-file",co::value<std::string>())
   };
   ```

1. Unlike **program_options**, there is no built-in support for reading configuration files in **cmd_options**. This is on [purpose](Versus-Boost-Program-Options#no-built-in-configuration-file-parser) but a simplistic configuration file parser is shown in this example.

   **program_options**:
   ```
   store(parse_config_file(ifs, config_file_options), vm);
   notify(vm);
   ```

   **cmd_options**:
   ```
   // no config parsing functionality as part of cmd_options. Use a simple
   // config file scheme that simply pulls in args delimited by whitespace
   std::string arg;
   std::vector<std::string> config_vec;
   while((ifs >> arg))
     config_vec.push_back(arg);

   vm = co::parse_arguments(config_vec.begin(),config_vec.end(),config,vm);
   ```

[Previous: Boost Program Option Groups](Boost-Program-Option-Groups) | [Next: Boost Options Description](Boost-Program-Options-Options-Description)