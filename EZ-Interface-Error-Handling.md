Both the EZ Interface and the core library provides extensive support for handling errors. 

### Definitions

* Pure Runtime Errors - These are errors as a result of the library receiving an invalid operand, option, or a valid operand or constraints the violates a set of defined constraints to include the presence or absence of option arguments. These types of errors generally depend on content generated externally and provided to the library at runtime--for example produced by user input.

* Pure Logic Errors - These are errors that violate specific pre-conditions, post-conditions, or rules defined by the library. These types of errors exist at compilation and represent programmer errors rather than user input errors.

* Hybrid Errors - These are errors that blur the line between pure runtime and logic errors. These can be a result of external input outside of the library but represent mistakes by the application developer. For example, loading internationalized content from an external dictionary that includes invalid substitution keys.

### Error Handling

In the purest form of application development, only pure runtime errors generate exceptions that are caught for error presentation to the user and recovery. Logic errors generate assertion failures, uncaught exceptions, or raise other failure mechanisms that cause the application to immediately terminate while providing error identification that is easy for the application developer to diagnose and fix. Since this is a library that is intended to be used by client applications, aborting the application may not always be the best policy--especially in the case of hybrid errors. The library therefore takes the following approach:

1. If a pure runtime error is encountered, the library generates the appropriate exception based on the the error encountered. These exceptions are derived from `std::runtime_error`. The exception is intended to be caught by the libraries client application and recover appropriately. 

1. If a pure logic error is encountered, the library aborts with an assertion failure.

1. If a hybrid error is encountered, the library's policy takes into account where and when the error occurs. 

   1. If the error is encountered prior to parsing, the library aborts the application with an assertion failure. For example, an invalid option specification string. In most uses of the library, these types of errors would abort the application prior to initial user input and should be easily diagnosable during unit testing. 

   1. For errors generated in portions of the library that are associated with internationalization, appropriate exceptions are thrown. The reason that these are handled differently is because language translation is often a runtime function and depending on how the library is used, the error could only manifest itself in certain languages. These exceptions are derived from `std::logic_error` and are intended to allow client applications the choice of not handling the exception and thereby aborting the application or handling the exception and generating the appropriate developer feedback.

All library-specific runtime errors are through a hierarchy derived from std::exception. This exception hierarchy is described below and is intended to support localized error message content.

### Parse errors

Errors related to parsing derive from `co::parse_error` which is derived from `std::runtime_error`. The `what()` method simply returns the name of the exception and is generally not intended to be presented to the user. It includes two additional parameters, `posn` which is the nth operand or option that generated the exception and `argn` which is the nth argument presented to the parse. The library does not throw a `parse_error` but rather a further derived exception type specific to the type of error encountered.

```C++
class parse_error : public std::runtime_error {
  public:
    parse_error(std::size_t posn, std::size_t argn)
      :std::runtime_error("parse_error"), _position(posn),
        _argument(argn) {}

    // std::runtime_error::what() returns "parse_error"

    std::size_t position(void) const;
    std::size_t argument(void) const;
};
```

#### Unknown Options

Thrown by the core library.

During parsing, if no `option_description` handles the given argument, the parse function generates an `unknown_option_error`.

```C++
class unknown_option_error : public parse_error {
  public:
    unknown_option_error(std::size_t posn, std::size_t argn)
      :parse_error("unknown_option_error",posn,argn) {}
};
```

#### Missing Arguments

Thrown by the core library.

During parsing, if an `option_description` claims to handle an option but no argument is provided either via a packed argument or in a separate field, the parse function generates a `missing_argument_error`.

```C++
class missing_argument_error : public parse_error {
  public:
    missing_argument_error(std::size_t posn, std::size_t argn)
      :parse_error("missing_argument_error",posn,argn) {}
};
```

#### Missing Arguments

Thrown by the core library.

During parsing, if an `option_description` handles an option and does not require an argument but one is nonetheless provided either via a packed argument or in a separate field, the parse function generates a `unexpected_argument_error `.

```C++
class unexpected_argument_error : public parse_error {
  public:
    unexpected_argument_error(std::size_t posn, std::size_t argn)
        :parse_error("unexpected_argument_error",posn,argn) {}
};
```

#### Invalid Arguments

Thrown by the EZ Interface only.

If an option argument or an operand fails to convert to the type specified by cmd_options::value<T>, an `invalid_argument_error` is thrown.

```C++
class invalid_argument_error : public parse_error {
  public:
    invalid_argument_error(std::size_t posn, std::size_t argn)
        :parse_error("invalid_argument_error",posn,argn) {}
};
```

### Constraint errors

In the EZ Interface, errors due to violations of specified constraints derive from `co::constraint_error` which is derived from `std::runtime_error`. The `what()` method simply returns the name of the exception and is generally not intended to be presented to the user. It includes an additional parameter, `mapped_key` that returns the `variable_map` key string that raised the exception. Neither the core library nor the EZ Interface throws a `co::constraint_error`. The EZ Interface throws one of the derived exceptions specific to the type of error encountered below.

Since error checking that throws constraint violations only occurs during parse finalization, exceptions related to constraint checking are not thrown during calls to `parse_incremental_arguments`.

```C++
class constraint_error : public std::runtime_error {
  public:
    constraint_error(const std::string &mapped_key)
      :std::runtime_error("constraint_error"), _mapped_key(mapped_key) {}

    const char * mapped_key(void) const noexcept;
};
```

#### Occurrence Error

Thrown by the EZ Interface Only

At the conclusion of `parse_arguments`, if the number of operands or arguments are not between the number specified by `co::basic_constraint<>::occurrences()`, an `occurrence_error` is thrown.

Three additional parameters are available:

1. `min` or the minimum number of acceptable occurrences for this `mapped_key`.

1. `max` or the maximum number of acceptable occurrences for this `mapped_key`.

1. `occurrences` or the number of times this `mapped_key` was occurred in the resulting `variable_map`.

```C++
class occurrence_error : public constraint_error {
  public:
    occurrence_error(const std::string &mapped_key, std::size_t min,
      std::size_t max, std::size_t occurrences)
        :constraint_error("occurrence_error",mapped_key), _min(min), _max(max),
          _occurrences(occurrences) {}

    const std::size_t min(void) const noexcept;

    const std::size_t max(void) const noexcept;

    const std::size_t occurrences(void) const noexcept;
};
```

#### Mutual Exclusion Error

Thrown by the EZ Interface Only

At the conclusion of `parse_arguments`, if different `mapped_key` exists in the `variable_map` that was previously specified to be forbidden in conjunction with `co::constraint_error::mapped_key()`, a `mutually_exclusive_error` exception is thrown.

One additional parameters is available; `exclusive_mapped_key` or the `variable_map` key that existed to cause the exception to be thrown. It is useful for cases where multiple different `mapped_keys` are exclusive to the specified `mapped_key`.

```C++
class mutually_exclusive_error : public constraint_error {
  public:
    mutually_exclusive_error(const std::string &mapped_key,
      const std::string &exclusive_mapped_key)
        :constraint_error("mutually_exclusive_error",mapped_key),
          _exclusive_mapped_key(exclusive_mapped_key) {}

    const char * exclusive_mapped_key(void) const noexcept;;
};
```

#### Mutual Inclusion Error

Thrown by the EZ Interface Only

At the conclusion of `parse_arguments`, if different `mapped_key` does not exist in the `variable_map` that was previously specified to be required in conjunction with `co::constraint_error::mapped_key()`, a `mutually_inclusive_error ` exception is thrown.

One additional parameters is available; `inclusive_mapped_key ` or the `variable_map` key that is missing that caused the exception to be thrown. It is useful for cases where multiple different `mapped_keys` are inclusive to the specified `mapped_key`.

```C++
class mutually_inclusive_error : public constraint_error {
  public:
    mutually_inclusive_error(const std::string &mapped_key,
      const std::string &inclusive_mapped_key)
        :constraint_error("mutually_inclusive_error",mapped_key),
          _inclusive_mapped_key(inclusive_mapped_key) {}

    const char * inclusive_mapped_key(void) const noexcept;
};
```

### Formatting errors

Thrown by the EZ Interface Only

Errors related to invalid substitution sequences during formatting options into a help string using the default formatter throw `formatter_error` which is derived from `std::logic_error`. The `what()` method simply returns the name of the exception and is generally not intended to be presented to the user. It includes an additional parameter, `position` which is the number of bytes from the beginning of the substitution sequence.

Since invalid substitution sequences often arise from externally-generated, internationalized code or translated strings, a std::logic_error` is thrown rather than aborting due an assertion error.

N.B. The `position` method returns the number of _bytes_ from the beginning of the substitution sequence rather than the number of characters as this depends on the character encoding which is outside the scope of this library.

```C++
class formatter_error : public std::logic_error {
  public:
    formatter_error(const std::string &what, std::size_t posn)
      :std::logic_error(what), _position(posn) {}

    std::size_t position(void) const;
};
```

[Previous: Help Formatting](Help-Formatting) | [Next: Customizing Behavior](Customizing-EZ-Interface-Behavior)