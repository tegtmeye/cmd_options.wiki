### String Output

Formatted help messages are supported by the EZ interface through the `to_string` method. It accepts two parameters, a `basic_options_group<>` and a `basic_description_formatter<>` returning a formatted `std::basic_string<>`. Recall that `basic_options_group<>` is simply a typedef'd `std::vector<basic_option_description<> >`.

```C++
template<typename CharT>
std::basic_string<CharT>
to_string(const std::vector<basic_option_description<CharT> > &grp,
  const basic_description_formatter<CharT> &fmt = basic_default_formatter<CharT>());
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

The default description formatter typesets each description in familiar and customizable two column output while providing rudimentary support for internationalized contents. The default formatter assumes the output will be a monospaced font. For example:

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


[Previous: Custom Type Support](Custom-Type-Support) | [Next: Error Handling](Error-Handling)