# String

## Constructors:

> `String()`
> ### Visibility:
> **Public**
> ### Purpose:
> Creates an empty string.

> `String(const char* cstr)`
> ### Visibility:
> **Public**
> ### Purpose:
> Creates a string from a zero terminated character string.

> `String(const char* cstr, size_t len)`
> ### Visibility:
> **Public**
> ### Purpose:
> Creates a string from a zero terminated character string with a specific length.

> `String(std::string&& str)`
> ### Visibility:
> **Public**
> ### Purpose:
> Creates a string from `std::string` (value is moved)

> `String(const std::string& str)`
> ### Visibility:
> **Public**
> ### Purpose:
> Creates a string from `std::string` (value is copied)

> `String(const String& str)`
> ### Visibility:
> **Public**
> ### Purpose:
> Copy constructor, creates a copy from another `String` class.

> `String(String&& str)`
> ### Visibility:
> **Public**
> ### Purpose:
> Move constructor, creates a string from another `String` class.

> `String(char c, size_t n)`
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string filled by a specific character with a specific count.
> ### Arguments:
> - c - Character to fill with
> - n - Amount of characters to use

## Members variables:

> `std::string m_sString;`
> ### Visibility:
> **Private**
> ### Purpose:
> Internal string data.

## Member functions:

> `length`
> ### Symbol
> ```cpp
> constexpr size_t length() const noexcept
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get the length (character count) of the string.

> `size`
> ### Symbol
> ```cpp
> constexpr size_t size() const noexcept
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Alternative function to get the string's character count.

> `capacity`
> ### Symbol
> ```cpp
> constexpr size_t capacity() const noexcept
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get the capacity of the allocated buffer.

> `isEmpty`
> ### Symbol
> ```cpp
> constexpr bool isEmpty() const noexcept
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Check if the string is empty.

> `data`
> ### Symbol
> ```cpp
> constexpr char* data()
> constexpr const char* data() const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get the pointer to the internal buffer.

> `cStr`
> ### Symbol
> ```cpp
> constexpr const char* cStr() const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get the string data as null terminated character string.

> `stdStr`
> ### Symbol
> ```cpp
> std::string& stdStr()
> constexpr const std::string& stdStr() const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get the internal string data as `std::string`

> `reserve`
> ### Symbol
> ```cpp
> void reserve(size_t n)
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Request a change in internal buffer capacity.

> `startWith`
> ### Symbol
> ```cpp
> bool startsWith(char c) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Check if the string starts with a character
>
> ---
> ### Overload
> ### Symbol
> ```cpp
> bool startsWith(const String& str) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Check if the string starts with a sub-string


> `endsWith`
> ### Symbol
> ```cpp
> bool endsWith(char c) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Check if the string ends with a character
>
> ---
> ### Overload
> ### Symbol
> ```cpp
> bool endsWith(const String& str) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Check if the string ends with a sub-string

> `find`
> ### Symbol
> ```cpp
> size_type find(char c) const
> size_type find(char c, size_t offset) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Search for the first occurrence of the specific character.
> Offset is optional, defaults to 0.
>
> ---
> ### Overload
> ### Symbol
> ```cpp
> size_type find(const String& str) const
> size_type find(const String& str, size_t offset) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Search for the first occurrence of a sub-string.
> Offset is optional, defaults to 0.

> `findLast`
> ### Symbol
> ```cpp
> size_type findLast(char c) const
> size_type findLast(char c, size_t offset) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Search for the last occurrence of the specific character.
> Offset is optional, defaults to 0.
>
> ---
> ### Overload
> ### Symbol
> ```cpp
> size_type findLast(const String& str) const
> size_type findLast(const String& str, size_t offset) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Search for the last occurrence of a sub-string.
> Offset is optional, defaults to 0.

> `findFirstOf`
> ### Symbol
> ```cpp
> size_type findFirstOf(const String& str) const
> size_type findFirstOf(const String& str, size_t offset) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Search for the first occurrence of any character found in str parameter.
> Offset is optional, defaults to 0.

> `findFirstNotOf`
> ### Symbol
> ```cpp
> size_type findFirstNotOf(const String& str) const
> size_type findFirstNotOf(const String& str, size_t offset) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Search for the first occurrence of a character, that's not match any character found in str parameter.
> Offset is optional, defaults to 0.

> `findLastOf`
> ### Symbol
> ```cpp
> size_type findLastOf(const String& str) const
> size_type findLastOf(const String& str, size_t offset) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Search for the last occurrence of any character found in str parameter.
> Offset is optional, defaults to 0.

> `findLastNotOf`
> ### Symbol
> ```cpp
> size_type findLastNotOf(const String& str) const
> size_type findLastNotOf(const String& str, size_t offset) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Search for the last occurrence of a character, that's not match any character found in str parameter.
> Offset is optional, defaults to 0.

> `contains`
> ### Symbol
> ```cpp
>  bool contains(char c)
>  bool contains(const String& str)
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Check if string contains the specified character or sub-string.

> `substr`
> ### Symbol
> ```cpp
> String substr(size_t start) const
> String substr(size_t start, size_t n) const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get a subsection of this string. If size (parameter `n`) is not specified, it gets a subsection until the end of the original string.

> `trimStart`
> ### Symbol
> ```cpp
> String trimStart(const String& chars = " \t\n\r") const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Remove a specified collection of trailing characters from the beginning of the string.

> `trimEnd`
> ### Symbol
> ```cpp
> String trimEnd(const String& chars = " \t\n\r") const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Remove a specified collection of trailing characters from the ending of the string.

> `trim`
> ### Symbol
> ```cpp
> String trim(const String& chars = " \t\n\r") const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Remove a specified collection of trailing characters from the string.

> `first`
> ### Symbol:
> ```cpp
> char& first()
> char first() const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get the first character.

> `last`
> ### Symbol:
> ```cpp
> char& last()
> char last() const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get the last character.

> `toLowercase`
> ### Symbol:
> ```cpp
> String toLowercase() const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get a copy of this string, with all lowercase letters.

> `toUppercase`
> ### Symbol:
> ```cpp
> String toUppercase() const
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Get a copy of this string, with all uppercase letters.

> `append`
> ### Symbol:
> ```cpp
> String& append(char c)
> String& append(String&& str)
> String& append(const String& str)
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Append a character or string at the end of this string.

> `insert`
> ### Symbol:
> ```cpp
> iterator insert(size_t at, char c);
> iterator insert(size_t at, const String& str);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Insert a character or string into a specific index.
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> iterator insert(const iterator& at, char c);
> iterator insert(const iterator& at, const String& str);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Insert a character or string into a iterator.

> `erase`
> ### Symbol:
> ```cpp
> iterator erase(size_t at);
> iterator erase(size_t at, size_t n);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Erase character at index, if length specified, removes multiple characters.
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> iterator erase(const iterator& at);
> iterator erase(const iterator& beg, const iterator& end);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Erase character at iterator, if end iterator specified, remove all characters from begin to the end iterator.

> `replace`
> ### Symbol:
> ```cpp
> String& replace(size_t at, size_t n, const String& replacement);
> String& replace(const iterator& beg, const iterator& end, const String& replacement);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Replace characters in a specific range with string.
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> String& replace(const String& to_replace, const String& replacement);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Replace a sub-string with another.

> `replaceAll`
> ### Symbol:
> ```cpp
> String& replaceAll(const String& to_replace, const String& replacement);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Replace all occurrences of a sub-string with another.

> `replaceCopy`
> ### Symbol:
> ```cpp
> String replaceCopy(size_t at, size_t n, const String& replacement) const;
> String replaceCopy(const iterator& beg, const iterator& end, const String& replacement) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create copy of this string and replace characters in a range with a specified string.
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> String replaceAllCopy(const String& to_replace, const String& replacement) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create copy of this string and replace a sub-string with another.

> `removePrefix`
> ### Symbol:
> ```cpp
> String& removePrefix(char prefix);
> String& removePrefix(const String& prefix);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Remove a character or sub-string from the beginning of the string.

> `removeSuffix`
> ### Symbol:
> ```cpp
> String& removeSuffix(char suffix);
> String& removeSuffix(const String& suffix);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Remove a character or sub-string from the end of the string.

> `withoutPrefix`
> ### Symbol:
> ```cpp
> String withoutPrefix(char prefix) const;
> String withoutPrefix(const String& prefix) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a copy of the string without the specific prefix.

> `withoutSuffix`
> ### Symbol:
> ```cpp
> String withoutSuffix(char suffix) const;
> String withoutSuffix(const String& suffix) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a copy of the string without the specific suffix.

> `offset`
> ### Symbol:
> ```cpp
> String offset(size_t n) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create an offset copy of this string.

> `split`
> ### Symbol:
> ```cpp
> std::vector<String> split(char delim) const;
> std::vector<String> split(const String& delim) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Split string at a delimiter, which either a character, or string.

> `compare`
> ### Symbol:
> ```cpp
> int compare(const String& other) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Compare two strings and return the difference.
> ### Returns:
> |     |                                                                      |
> |:---:|----------------------------------------------------------------------|
> | < 0 | If the first character in this string less then in the other string. |
> | = 0 | If the two strings are the same.                                     |
> | > 0 | If the first character in this string more then in the other string. |
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> int compare(const String& other, size_t n) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Compare a slice of two strings and return the difference.
> ### Returns:
> |     |                                                                      |
> |:---:|----------------------------------------------------------------------|
> | < 0 | If the first character in this string less then in the other string. |
> | = 0 | If the two strings are the same.                                     |
> | > 0 | If the first character in this string more then in the other string. |
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> int compare(const String& other, size_t offset, size_t n) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Compare a slice of two strings with an offset to the "other" and return the difference.
> ### Returns:
> |     |                                                                      |
> |:---:|----------------------------------------------------------------------|
> | < 0 | If the first character in this string less then in the other string. |
> | = 0 | If the two strings are the same.                                     |
> | > 0 | If the first character in this string more then in the other string. |
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> int compare(const String& other, size_t this_offset, size_t offset, size_t n) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Compare a slice of two strings with an offset to the "other" and offset to "this" string and return the difference.
> ### Returns:
> |     |                                                                      |
> |:---:|----------------------------------------------------------------------|
> | < 0 | If the first character in this string less then in the other string. |
> | = 0 | If the two strings are the same.                                     |
> | > 0 | If the first character in this string more then in the other string. |

> `compareNoCase`
> ### Symbol:
> ```cpp
> int compareNoCase(const String& other) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Compare two strings ignoring case and return the difference.
> ### Returns:
> |     |                                                                      |
> |:---:|----------------------------------------------------------------------|
> | < 0 | If the first character in this string less then in the other string. |
> | = 0 | If the two strings are the same.                                     |
> | > 0 | If the first character in this string more then in the other string. |
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> int compareNoCase(const String& other, size_t n) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Compare a slice of two strings, ignoring case and return the difference.
> ### Returns:
> |     |                                                                      |
> |:---:|----------------------------------------------------------------------|
> | < 0 | If the first character in this string less then in the other string. |
> | = 0 | If the two strings are the same.                                     |
> | > 0 | If the first character in this string more then in the other string. |
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> int compareNoCase(const String& other, size_t offset, size_t n) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Compare a slice of two strings, ignoring case with an offset to the "other" and return the difference.
> ### Returns:
> |     |                                                                      |
> |:---:|----------------------------------------------------------------------|
> | < 0 | If the first character in this string less then in the other string. |
> | = 0 | If the two strings are the same.                                     |
> | > 0 | If the first character in this string more then in the other string. |
>
> ---
> ### Overload
> ```cpp
> int compareNoCase(const String& other, size_t this_offset, size_t offset, size_t n) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Compare a slice of two strings, ignoring case with an offset to the "other" and offset to "this" string and return the difference.
> ### Returns:
> |     |                                                                      |
> |:---:|----------------------------------------------------------------------|
> | < 0 | If the first character in this string less then in the other string. |
> | = 0 | If the two strings are the same.                                     |
> | > 0 | If the first character in this string more then in the other string. |

> `parse`
> ### Symbol:
> ```cpp
> bool parse(bool& value) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Parse string into a boolean.
> ### Returns:
> Returns whether the parsing was successful or not.
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> bool parse(signed char& value, int base = 10) const;
> bool parse(short& value, int base = 10) const;
> bool parse(int& value, int base = 10) const;
> bool parse(long& value, int base = 10) const;
> bool parse(long long& value, int base = 10) const;
> bool parse(unsigned char& value, int base = 10) const;
> bool parse(unsigned short& value, int base = 10) const;
> bool parse(unsigned int& value, int base = 10) const;
> bool parse(unsigned long& value, int base = 10) const;
> bool parse(unsigned long long& value, int base = 10) const;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Parse string into an integer value. You can specify the number base, it's defaults to 10.
> 
> Valid values:
> - 2
> - 8
> - 10
> - 16
> ### Returns:
> Returns whether the parsing was successful or not.

## Static members:

> `NoFind`
> ### Symbol:
> ```cpp
> const size_t NoFind;
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Value used for indicate if find function failed.

> `Empty`
> ### Symbol:
> ```cpp
> const String Empty
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> A constant value, that holds an empty string.

## Static function:

> `Format`
> ### Symbol:
> ```cpp
> template<typename ...T>
> String Format(const String& format, T&&... args)
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Format string using fmt lib
> ```cpp
> return { fmt::vformat(format.m_sString, fmt::make_format_args(args...)) };
> ```
> Example:
> ```cpp
> String::Format("Hello, {}!", "world"); // Value: "Hello, world!"
> String::Format("{}, {:02d}", 1, 2);    // Value: "1, 02"
> ```

> `FromChar`
> ### Symbol:
> ```cpp
> String FromChar(char value);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from a single character.

> `From`
> ### Symbol:
> ```cpp
> String From(uint8_t value, int base = 10);
> String From(uint16_t value, int base = 10);
> String From(uint32_t value, int base = 10);
> String From(uint64_t value, int base = 10);
> String From(int8_t value, int base = 10);
> String From(int16_t value, int base = 10);
> String From(int32_t value, int base = 10);
> String From(int64_t value, int base = 10);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from an integer value. You can specify a base, if not specified, defaults to 10.
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> String From(float value);
> String From(double value);
> String From(long double value);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from a float value.
>
> ---
> ### Overload
> ### Symbol:
> ```cpp
> String From(bool value);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from a boolean value.

> `Date`
> ### Symbol:
> ```cpp
>  String Date(const String& format);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string representing a date.
>
> Date formats:
> | Format text | Displayed data                                      |
> | ----------  | --------------------------------------------------- |
> | yyyy        | Displays the year with 4 characters                 |
> | YYYY        | Displays the year with 4 characters                 |
> | yy          | Displays the year with the last 2 characters        |
> | YY          | Displays the year with the last 2 characters        |
> | MMMM        | Display month with full name (english only)         |
> | MMM         | Display month with abbreviated name (english only)  |
> | MM          | Display month with at least 2 digits                |
> | M           | Display month with 1 or 2 digits                    |
> | DDDD        | Display day with full name (english only)           |
> | dddd        | Display day with full name (english only)           |
> | DDD         | Display day with abbreviated name (english only)    |
> | ddd         | Display day with abbreviated name (english only)    |
> | DD          | Display day with at least 2 digits                  |
> | dd          | Display day with at least 2 digits                  |
> | D           | Display day with 1 or 2 digits                      |
> | d           | Display day with 1 or 2 digits                      |
> | HH          | Display hours with at least 2 digits in 24h         |
> | H           | Display hours with 1 or 2 digits in 24h             |
> | hh          | Display hours with at least 2 digits in 12h         |
> | h           | Display hours with 1 or 2 digits in 12h             |
> | mm          | Display minutes with at least 2 digits              |
> | m           | Display minutes with 1 or 2 digits                  |
> | ss          | Display seconds with at least 2 digits              |
> | s           | Display seconds with 1 or 2 digits                  |
> | T           | Display the time of day (AM/PM)                     |

## Deprecated functions since C++ 20
### Member functions
> `stdWStr`
> ### Symbol:
> ```cpp
> std::wstring stdWStr() const;
> ```
> ### Purpose:
> Convert this string to wide string (std::wstring).

> `asUtf8`
> ### Symbol:
> ```cpp
> std::u8string asUtf8() const;
> ```
> ### Purpose:
> Convert this string to utf8 string (std::u8string).

> `asUtf16`
> ### Symbol:
> ```cpp
> std::u16string asUtf16() const;
> ```
> ### Purpose:
> Convert this string to utf16 string (std::u16string).

> `asUtf32`
> ### Symbol:
> ```cpp
> std::u16string asUtf32() const;
> ```
> ### Purpose:
> Convert this string to utf32 string (std::u32string).

### Static functions

> `FromWChar`
> ### Symbol:
> ```cpp
> String FromWChar(wchar_t value);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from a single wide character.

> `FromWString`
> ### Symbol:
> ```cpp
> String FromWString(const std::wstring& str);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from a wide string (std::wstring).

> `FromUtf8`
> ### Symbol:
> ```cpp
> String FromUtf8(const std::u8string& str);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from an utf8 string (std::u8string).

> `FromUtf16`
> ### Symbol:
> ```cpp
> String FromUtf16(const std::u16string& str);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from an utf16 string (std::u16string).

> `FromUtf32`
> ### Symbol:
> ```cpp
> String FromUtf32(const std::u32string& str);
> ```
> ### Visibility:
> **Public**
> ### Purpose:
> Create a string from an utf32 string (std::u32string).