_"Make simple things easy and hard things possible..."_

The **cmd_options** library is a small library for parsing command options. Command options are traditionally what one would think of being passed to the `main` function in `argv`---but it doesn't have to be. These typically represent values that are set or enabled/disabled as runtime configurations. The **cmd_options** library is designed for easy specification and handling of the `argv` array but it also can be used for general-purpose key/value validation. There are two APIs exposed in the library, the [EZ Interface](EZ-Interface) and a low-level [Advanced Interface](Advanced-Interface). For most applications of parsing the `argv` array passed to main as runtime configuration, the EZ Interface should cover all but the most uncommon use-cases. For advanced handling or cases with very non-standard syntax, the Advanced Interface can be used to handle most anything. The EZ and the Advanced Interface can be used seamlessly together within the same parse as the EZ Interface is simply a convenience formatting veneer over the Advanced Interface.

The **cmd_options** library was heavily influenced by Boost's **program_options** library and much, but not all, of the syntax and style is borrowed from it. For those familiar with `program_options`, transitioning to **cmd_options** should be relatively straightforward for most use-cases. There are some idiosyncrasies that Boost-users should be aware of however as some syntax was deliberately not mimicked as they represent less-than orthogonal behavior. For a complete treatise on the differences, advantages vs disadvantages, and **program_options** examples reproduced as **cmd_options**, see [cmd_options vs Boost program_options](Versus-Boost-Program-Options).

**A Word on Notation:**

For the purposes of this document, definitions and notation will follow that of POSIX's [_Utility Argument Syntax_](http://pubs.opengroup.org/onlinepubs/009695399/basedefs/xbd_chap12.html). For the following definitions, please reference the POSIX example:

```
utility_name -v -foo -b arg operand -- --foobar
```

* **Option:** A string starting with option prefix, a single hyphen `-` in the case of POSIX, a double hyphen `--` in the case of GNU extended options. An option may or may not take an argument. If an option does not take an argument, it is often referred to as a "flag". If it does take an argument, then it is sometimes referred to as an "option-argument". In the above example, the `-v` and `-b` are options.
* **Flag:** An option that strictly does not take an argument. Flags are typically used as boolean or inclusionary/exclusionary settings. For example, `-v` may mean "be verbose" in the output whereas not setting the options means "do not be verbose". Although some options may allow the argument to be optional, for the purposes of this document, optional arguments are defined as "option-arguments". In the above example, the `-v` would be considered a flag.
* **Packed Flags** Per POSIX, multiple flags can share the same option prefix. That is, there is no space between each flag. Packed flags cannot take arguments. In the above example, the `-foo` is a packed option and is equivalent to `-f`, `-o`, `-o`.
* **Option-argument:** An option that strictly or optionally takes an argument. In the above example, the `-b` with the argument `arg` are both considered as a single option-argument.
* **End-of-options flag:** In POSIX and GNU extended options, a double hyphen without any trailing characters means to consider all strings following the end-of-options flag as operands, even if they are prefixed with a single or double hyphen. In the above example, `--foobar` follows an isolated occurrence of `--` so it is therefore interpreted as an operand in the POSIX and GNU-style of utility argument syntax.
* **Operand:** Any string not considered an option. In the above example, `operand` and `--foobar` are operands. 

For both the EZ and the Advanced interface, basic use comes down to the following steps:

1. Build an `std::vector` of `option_description` objects where each describe a specific type of option or operand handling.
1. Provide the vector of option descriptors and an array of tokens to be evaluated to the parse function. Parsing returns a `std::multimap` of key-value pairs of the parsed tokens.

The [EZ Interface](EZ-Interface) provides the most common POSIX and GNU-style argument handling. That is, if you simply want to parse the `argv` array provided to `main` using standard POSIX or GNU long-option syntax, then the EZ interface will probably meet your needs. If you need non-standard syntax or custom handling, you can drop down into the [Advanced Interface](Advanced-Interface) as needed to supplement, customize, or completely replace the EZ interface.

## Design Philosophy

1. The fundamental basis of **cmd_options** design philosophy is that options processing, especially in the case of those provided to the `main` function is often the most uninteresting part of an application's development. Therefore, the code to do so should be straightforward, and easy to use--self explanatory if possible. The goal of **cmd_options** is to enable someone who is using the library to add another option or operand to their application by simply looking at the existing options processing code. That is, unless you need nonstandard syntax or special handling, you should not need to look at the documentation. This means that sometimes the syntax may be a little more verbose than absolutely necessary. For example, consider the `value` type and the constraints associated with the option below.
 
   ```C++
   co::make_option("foo",co::value<int>().implicit(42),
     "Description...", 
     co::constrain().occurrences(1).mutually_exclusive("bar"))
   ```

   The implicit value and constraints associated with this option are immediately apparent from the code with little to no runtime impact. Strictly speaking, each of these could have been parameters to an appropriately-overloaded constructor but not remembering the order of the constructor arguments would have meant a trip to the documentation.


2. Introduce as little new input and output types as possible. Oftentimes, introducing an existing library into your application means understanding the new types come with it. Some are necessary and appropriate to encapsulate modern design principles. Others are simply there for convenience. The problem is that they ultimately turn out to be not very convenient in the long term simply because using the library (or looking at the library after being away for awhile) means re-familiarizing yourself with the API and correct way of working with the type. Again, another trip to documentation. In this library, if encapsulation can be handled by a built-in or C++ Standard Template Library (STL) type, then it is preferred. Not all aspects of the STL are ideal but they are universal---they come with every C++ compiler and there are volumes of information available on the correct way to use them.

1. Make extension and customization convenient at the point of use. The [Advanced Interface](Advanced-Interface) is different than what typical software engineering dogma dictates. The fundamental type controlling the behavior of an option or operand is an `option_description`. One, more traditional implementation route, in-line with good object-oriented principles would be to make this an abstract base class with the different built-in behaviors implemented in a new, derived class. The main argument against this design philosophy for **cmd_options** is that any new customization is likely one-off. Suppose that a slight change in behavior from one of the built-in behaviors is needed. In this case, a new class would need to be defined, placed in a header file somewhere, tracked and remembered for something that is ultimately only going to be instantiated once. This design also moves the location of what the "special behavior is" away from where it is actually used. I suspect that many will dispute my stated disadvantages but for better or worse, the **cmd_options** library takes a different approach that takes advantage of many of C++11's new features.

   The `option_description` type here is simply a structure containing `std::function` objects. The presence or absence of certain functions changes whether or not the description is an option or an operand or changes how the option or operand behaves. The [EZ Interface](EZ-Interface) simply provides free functions to populate the structure to provide the most common use-cases. Although populating a structure with function pointers seems like a very "C" design philosophy, it offers real advantages here.

   1. Many changes to the EZ interface behavior are likely fairly minor. Subclassing an object seems very heavyweight in these instances. C++11 introduces lambda functions that allow custom behavior injection right at the point of use---when populating the `options_group`. This also means that maintainers don't have to look in some other location/translation unit to understand what the custom behavior was.  This doesn't prohibit larger, complex behavior implemented elsewhere if that is what makes sense.

   1. It is easy to accept most of the standard behavior offered by the EZ interface and just customize parts if that is what is needed.

   1. Reduces complexity. Deep or complex class hierarchies that hit all of the buzzwords du jour may satisfy OOP design critics but ultimately any advantages needs to be weighed against the overall code bloat and maintenance burden. There are very few "gold stars" given for a work of art OOP design. A design is much more likely to receive criticism for extra classes, boilerplate, or infrastructure code where the fundamental functionality can be replaced by a handful of lines of code using a different paradigm. 

It is worth restating that command argument processing is often the least interesting part of an application. Ultimately my stated advantages apply to this use and do not universally apply. The design goal of **cmd_options** is to allow someone to compactly define how the options are parsed, parse them, and obtain the results for further use in as few lines as possible without having to pour over mountains of documentation.

[Previous: Getting Started](Home) | [Next: EZ Interface](EZ-Interface)