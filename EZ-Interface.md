First and foremost, the EZ Interface is a simple wrapper around the [Advanced Interface](Advanced Interface) so any feature that you like or dislike can be modified as necessary to achieve your goals. The interface is broken down into several parts:

1. **_Option and operand creation:_** Each of the supported types of options and operands are created via a free function with reasonable defaults.

1. **_POSIX and GNU extended option handling:_** Each given option string can be parsed according to the full POSIX or GNU extended option syntax guidelines. That is, using the EZ Interface for option or operand creation will guarantee option syntax compliance according to these guidelines. There is no way to change this behavior within the EZ Interface but it is fairly trivial to inject your own syntax handling code using the Advanced Interface.

1. **_Option and operand formatting:_** Using the EZ Interface automatically outputs fully formatted help-style strings for all options built on fundamental types. If using your own type, simply overload `operator<<(std::stream &out, your_type)` to gain support. Formatting provides basic, but not full, unicode support as well. See [Unicode Support](Unicode-Support) for more information.

All code lives in the namespace `cmd_options` or `co` for short. That is: 

```C++
namespace co = cmd_options
```

## Creating Options and Operands

An option or operand description is simply an properly-outfitted `option_description` structure. You can create a default `option_description` and use it to parse command arguments but it will not do anything. That is, it will not participate in the parsing. 
