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

For example, parsing the `main` function with GNU-extended processing style

```C++
co::options_group grp{
  // accepts --help and -h without an argument
  co::make_option("help,h","Display a help message"),

  // accepts --foo <arg> or -f <arg> The mapped value is a string
  co::make_option("foo,f",co::value<std::string>(), 
    "Description of option that requires a string argument"),

  // accepts -i <arg> or -i The mapped value is an int with default 42
  co::make_option(",i",co::value<int>().implicit(42),
    "Description of option with an optional integer argument"),

  // accepts an operand in any position. The mapped value is a string
  co::make_operand("operand_key",co::value<std::string>())
 };

// parse the options and put into the variable map. Don't forget that
// the first argument (argv[0]) is the program name!
co::variable_map vm = co::parse_arguments(argv+1,argv+argc,grp);
```

## Incremental Argument Processing