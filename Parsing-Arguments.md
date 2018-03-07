There are two types of argument parsing: complete and incremental. Complete argument parsing simply parses the given argument sequence given an `co::options_group` and returns a new `co::variable_map` with the results. Incremental parsing defers constraint checking provided in the `co::options_group` returning a new, possibly constraints-violating `co::variable_map`. This is useful for parsing arguments from multiple places but only checking for final correctness at the end. 

## Complete Argument Processing

Complete argument processing is provided by one of the following free functions:

```C++
/*
   parse arguments stored in first,last against the descriptions in grp 
   returning a new co::variable_map with the results. End of options is 
   recognized as a double hyphen '--' as per POSIX
*/
template<typename BidirectionalIterator>
co::variable_map parse_arguments(BidirectionalIterator first, 
  BidirectionalIterator last, const co::options_group &grp);

/*
   parse arguments stored in first,last against the descriptions in grp 
   starting from the contents stored in vm returning a new 
   co::variable_map with the results. End of options is recognized as a
   double hyphen '--' as per POSIX
*/
template<typename BidirectionalIterator>
co::variable_map parse_arguments(BidirectionalIterator first, 
  BidirectionalIterator last, const co::options_group &grp, 
  const co::variable_map &vm);

/*
   parse arguments stored in first,last against the descriptions in grp 
   using using the string stored in end_of_options as the end of options 
   indicator returning a new co::variable_map with the results.
*/
template<typename BidirectionalIterator>
co::variable_map parse_arguments(BidirectionalIterator first, 
  BidirectionalIterator last, const co::options_group &grp, 
  const std::string &end_of_options);

/*
   parse arguments stored in first,last against the descriptions in grp 
   starting from the contents stored in vm returning a new 
   co::variable_map with the results. End of options is determined by 
   the string value stored in end_of_options
*/
template<typename BidirectionalIterator>
co::variable_map parse_arguments(BidirectionalIterator first, 
  BidirectionalIterator last, const co::options_group &grp, 
  const co::variable_map &vm, const std::string &end_of_options);
```

In each case, the returned `co::variable_map` will be checked for compliance against all constraints defined in the given `co::options_group`. Providing a starting `co::variable_map` is used to finalize constraints compliance after incrementally parsing. [See Incremental Argument Processing](#Incremental-Argument-Processing) below.


## Incremental Argument Processing


## Example

The example below simulates parsing arguments from some other source (possibly from a configuration file) and then the `main` function with GNU-extended processing style. This example source can be found under [examples/parsing.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/parsing.cc)


```C++
int main (int argc, char *argv[])
{
  namespace co = cmd_options;

  co::options_group grp{
    // accepts --bar and -b without an argument
    co::make_option("bar,b","Description of the bar flag"),

    // accepts --foo <arg> or -f <arg> The mapped value is a string
    co::make_option("foo,f",co::value<std::string>(),
      "Description of option that requires a string argument",
      co::constrain().occurrences(1)),

    // accepts -z <arg> or -z The mapped value is a string with default
    // "implicit'
    co::make_option(",z",co::value<std::string>().implicit("implicit"),
      "Description of the 'z' option that takes an optional string"),

    // accepts an operand in any position. The mapped value is a string
    co::make_operand("operand_key",co::value<std::string>())
  };


  /*
    Assume conf was created from some other source, a configuration file
    for example.
  */
  std::vector<std::string> conf{
    "--bar"
  };

  /*
    The there should be exactly 1 'foo' option in a valid variable_map
    instance but since the parse was incremental, there is no error.
  */
  co::variable_map vm = co::parse_incremental_arguments(conf.begin(),
    conf.end(),grp);


  /*
    parse the main arguments and put into the variable map. Don't forget
    that the first argument (argv[0]) is the program name! Since this is
    a full parse, there will be an error if 'foo' has not been given.
  */
  vm = co::parse_arguments(argv+1,argv+argc,grp,vm);

  for(auto &key_val : vm) {
    std::cout << "key: " << key_val.first;
    if(!co::is_empty(key_val.second))
      std::cout << " value: " << co::any_cast<std::string>(key_val.second);
    std::cout << "\n";
  }

  return 0;
}
```

Compiling and then running without providing the `--foo` option yields an error but only at the point main's arguments are parsed.

```
> ./parsing 
libc++abi.dylib: terminating with uncaught exception of type cmd_options::occurrence_error: occurrence_error
Abort trap: 6


> ./parsing --bar -z operand
libc++abi.dylib: terminating with uncaught exception of type cmd_options::occurrence_error: occurrence_error
Abort trap: 6

> ./parsing --foo arg
key: bar
key: foo value: arg
```