### String Output

Formatted help messages are supported by the EZ interface through the `to_string` method. It accepts two parameters, a `basic_options_group<>` and a `basic_description_formatter<>` returning a formatted `std::basic_string<>`. Recall that `basic_options_group<>` is simply a typedef'd `std::vector<basic_option_description<> >`.

```C++
template<typename CharT>
std::basic_string<CharT>
to_string(const std::vector<basic_option_description<CharT> > &grp,
  const basic_description_formatter<CharT> &fmt = basic_default_formatter<CharT>());
```

For example:

```C++
int main (int argc, char *argv[])
{
  namespace co = cmd_options;

  co::option_group gap{
    co::make_option("help,h","Display a help message"),
    ...
  };

 co::variable_map vm = co::parse_arguments(argv+1,argv+argc,grp);

 if(vm.count("help")) {
   std::cout << co::to_string(grp) << "\n";
   return 0;
 }
```

Actual formatting of each `basic_option_description<>` is handled by the `basic_description_formatter <>` through the `typeset_description` method. Additionally, if the `compare` method returns a non-empty `compare_type`, then `to_string` will sort the `basic_options_group<>` according to the comparison function prior to formatting. The `basic_default_formatter<>` (see below) is the default formatter but the user is free to supply a custom formatter if the default is insufficient.

```C++
template<typename CharT>
class basic_description_formatter {
  public:
    typedef std::basic_string<CharT> string_type;
    typedef basic_option_description<CharT> description_type;

    typedef std::function<bool(const description_type &,
      const description_type &)> compare_type;

    virtual ~basic_description_formatter(void) {}

    virtual string_type
      typeset_description(const description_type &desc) const = 0;

    virtual compare_type compare(void) const {
      return compare_type();
    }
};
```


### Default Formatter

The default description formatter typesets each option only in familiar and customizable two column output while providing rudimentary support for internationalized contents. Operands are ignored. The default formatter assumes the output will be a monospaced font. For example:

```bash
> ./co_real --help
Usage: regex [options]
  --help                  produce help message
  --output,-o <arg>       pathname for output
  --macrofile,-m <arg>    full pathname of macro.h
  --two,-t <arg>          preprocess both header and body
  --body,-b <arg>         preprocess body in the header context
  --libmakfile,-l <arg>   write include makefile for library
  --mainpackage,-p <arg>  output dependency information
  --depends,-d <arg>      write dependencies to <pathname>
  --sources,-s <arg>      write source package list to <pathname>
  --root,-r <arg>         treat <dirname> as project root directory
```

N.B. The "Usage..." is not part of the automatic help message.

#### Synopsis

```C++
template<typename CharT>
class basic_default_formatter : public basic_description_formatter<CharT> {
  public:
    using typename basic_description_formatter<CharT>::string_type;
    using typename basic_description_formatter<CharT>::description_type;
    using typename basic_description_formatter<CharT>::compare_type;

    string_type typeset_description(const description_type &desc) const;

    // if val is true, sort entries by their key_description, default is true
    void sort_entries(bool val);
    bool sort_entries(void) const;

    // return a non-empty compare_type if sort_entries is true
    compare_type compare(void) const;

    // Left column indent. Default is 2 ASCII spaces
    virtual void key_column_indent(std::size_t n);
    virtual std::size_t key_column_indent(void) const;

    // The maximum width of the first column before the
    // second column will wrap. Default is 24.
    virtual void key_column_width(std::size_t n);
    virtual std::size_t key_column_width(void) const;

    // The padding between the first and second column.
    // Default is 2
    virtual void column_pad(std::size_t n);
    virtual std::size_t column_pad(void) const;

    // The maximum width of the output. That is, content
    // will wrap if it extended beyond this value.
    // Default is 72
    virtual void max_width(std::size_t n);
    virtual std::size_t max_width(void) const;

    // Function to wrap the given string to 'width' 
    virtual string_type wrap(const string_type &str,
      std::size_t width) const;
```

Each customization parameter can be adjusted to suit the application style. For example, to remove the initial indent, simply set the `key_column_indent` parameter to zero. Each parameter is declared `virtual` so that a derived class can be created to replace a particular functionality. For example, the `max_width` function could be overridden to dynamically set the value to be the current width of the terminal.

When formatting a particular `option_description`, if the contents of the first column extend beyond the value of `key_column_width`, the contents of the second column begin on the next line. For example:

```bash
> ./example --help
  --help                  produce help message
  --option_with_a_really_really_long_name
                          This option has a really really long name and
                          a really really long description that must be
                          wrapped.
```

#### Substitution Engine

The default formatter includes a simple substitution engine designed to work with the EZ Interface and enables a basic level of internationalization. For each of the `key_description`, `extended_description`, `value_description`, and `implicit_value_description` the substitution engine looks for specific replacement keystrings in the content obtained from the subject `option_description` and replaces them with accordingly. Given the `option_description` 'desc', the key strings are:

* '%K' : replace with the contents of `desc.key_description()`

* '%E' : replace with the contents of `desc.extended_description()`

* '%V' : replace with the contents of `desc.value_description()`

* '%I' : replace with the contents of `desc.implicit_value_description()`

If the `desc.XXX_description()` function is empty, the replacement is the empty string.

For example:

```C++
desc.value_description = [](void) { return std::string("integer"); };
desc.extended_description = [](void) {
  return std::string(
    "The foo option expects an %V argument.");
};
```

Then, the replacement text would be: "The foo option expects an integer argument."

The substitution engine also supports conditionals of the form `%?[*]{true_clause}{false_clause}` where '*' is replaced by one of 'K','E','V', or 'I'. If the `desc.XXX_description()` function is not empty for the given 'K','E','V', or 'I', then replace the entire sequence with the contents of the 'true_clause' otherwise replace it with the contents of the 'false_clause`. There can be no space between the 'true_clause' and the 'false_clause'. 

Replacement keystrings can be arbitrarily nested and the EZ Interface uses them extensively to create the default formatted help output. For example, given:

```C++
co::option_description desc = 
  co::make_option("bar,b",
  co::value<int>().description("percent").implicit(42), // argument optional
  "This option takes an optional %V argument with a "
  "%?I{default value of %I\%}{unspecified value} if not provided}");
```

In terms of formatted output, is equivalent to:

```C++
desc.key_description = [](void) {
    return std::string("--bar,b%?V{ <%V%?I{=%I}{}>}{}");
  };
desc.value_description = [](void) {
    return std::string("percent");
  };
desc.implicit_value_description = [](void) {
    return std::string("42");
  };
desc.extended_description = [](void) {
    return std::string(
      "This option takes an optional %V argument with a "
      "%?I{default value of %I\%}{unspecified value} if "
      "not provided}");
  };
```

This enables local-depenant substitution to include support for languages with different ordering of various values. For example, suppose the function `translate(const std::string &msg)` replaces the given message argument with the local language equivalent version at runtime. Then given:

```C++
co::option_description desc = 
  co::make_option("bar,b",
  co::value<int>().description(translate(percent)).implicit(42), // argument optional
  translate("This option takes an optional %V argument with a "
  "%?I{default value of %I\%}{unspecified value} if not provided}"));
```

Executing in a German locale could produce:

```bash
  --bar,b <Prozent=[42]>    Diese Option verwendet ein optionales 
                            Prozent-Argument mit einem Standardwert 
                            von 42
```

#### Text Wrapping

The `extended_description()` field and any expanded contents are wrapped to produce a second column in the formatted help output. The wrapping engine assumes that each character represents a printed glyph and considers ASCII whitespace (one of `0x20,0x0c,0x0a,0x0d,0x09,0x0b`) as a break opportunity. A 'character' here is not a byte and therefore includes variable-width characters by widening each character to a `char32_t`. This method is not foolproof however and there is opportunity to make this area more robust.

While the default formatter wrapping engine is fairly simple, it is possible to acceptably wrap a fairly large amount of different dialects. This is because help-message language translation is an application developer function and is not something that receives unrestricted user input. For example, in many languages, not all whitespace represents a break opportunity. A language translator can replace a non-ASCII whitespace glyph that is a break opportunity with an ASCII space character and the default formatter will likely handle the wrapping acceptably as long as the output is a monospaced font--which is usually the case for terminal output.

More robust text wrapping can be achieved by using an full-fledged external internationalization support library such as the [International Components for Unicode Library](site.icu-project.org).

[Previous: Custom Type Support](EZ-Interface-Custom-Type-Support) | [Next: Error Handling](EZ-Interface-Error-Handling)