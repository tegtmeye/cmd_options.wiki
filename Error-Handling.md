Both the EZ Interface and the core library provides extensive support for handling errors. 

### Definitions

* Pure Runtime Errors - These are errors as a result of the library receiving an invalid operand, option, or a valid operand or constraints the violates a set of defined constraints to include the presence or absence of option argument. These types of errors generally depend on content generated externally and provided to the library at runtime.

* Pure Logic Errors - These are errors that violate specific pre-conditions, post-conditions, or rules defined by the library. These types of errors exist at compilation and 

Since this is a library that is intended to be used by client applications, it also provides some support for common errors that could be considered logic errors or incorrect usage. This type of behavior is also discussed below.

Pure run