Several examples are provided with the library source and are subsequently discussed in this documentation. All examples can be found in the examples subdirectory.

## For the Impatient

A quick start example discussed on the [Home](Home) page is found under [examples/impatient.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/impatient.cc)

## Parsing Multiple Arguments

There are several ways to parse multiple arguments depending on the need. Three different methods are discussed under [Parsing Arguments](Parsing-Arguments).

1. The first example demonstrates how to parse multiple sources using a single, monolithic `co::options_group` and is discussed on the [Parsing Argument](Parsing-Arguments#first-scenario) page is found under [examples/scenario1.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/scenario1.cc).
1. The second example demonstrates how to parse multiple sources when the `co::variable_map` must be in a valid state along the way but it is considered incomplete until the final arguments parsed. This scenario is discussed on the [Parsing Argument](Parsing-Arguments#second-scenario) page is found under [examples/scenario2.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/scenario2.cc).
1. The third example demonstrates how to parse multiple sources when the interim `co::variable_map` is allowed to be in an invalid state until the final arguments are parsed and then the `co::variable_map` must be complete and valid. This scenario is discussed on the [Parsing Argument](Parsing-Arguments#third-scenario) page is found under [examples/scenario3.cc](https://github.com/tegtmeye/cmd_options/blob/master/examples/scenario3.cc).

## Examples used in Boost Program Options

The Boost Program Options library provides several examples in the documentation. Generally equivalent versions are provided here for those wishing to transition to `cmd_options`.

[Previous: Error handling](Error-handling) | [Next: Boost Program Options First Example](Boost-Program-Options-First-Example)