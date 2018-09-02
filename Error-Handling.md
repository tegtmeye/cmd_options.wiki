Both the EZ Interface and the core library provides extensive support for handling errors. 

### Definitions

* Pure Runtime Errors - These are errors as a result of the library receiving an invalid operand, option, or a valid operand or constraints the violates a set of defined constraints to include the presence or absence of option argument. These types of errors generally depend on content generated externally and provided to the library at runtime--for example produced by user input.

* Pure Logic Errors - These are errors that violate specific pre-conditions, post-conditions, or rules defined by the library. These types of errors exist at compilation and represent programmer errors rather than user input errors.

* Hybrid Errors - These are errors that blur the line between pure runtime and logic errors. These can be a result of external input outside of the library but represent mistakes by the application developer. For example, loading internationalized content from an external dictionary that includes invalid substitution keys.

In the purest form of application development, only pure runtime errors generate exceptions that are caught for error presentation to the user and recovery. Logic errors generate assertion failures, uncaught exceptions, or raise other failure mechanisms that cause the application to immediately terminate while providing error identification that is easy for the application developer to diagnose and fix. 

Since this is a library that is intended to be used by client applications, it also provides some support for common errors that could be considered logic errors or incorrect usage. This type of behavior is also discussed below.

### Pure runtime errors

