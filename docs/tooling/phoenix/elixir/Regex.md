# `Regex`
[🔗](https://github.com/elixir-lang/elixir/blob/v1.20.5/lib/elixir/lib/regex.ex#L5)

Provides regular expressions for Elixir.

Regex is based on PCRE (Perl Compatible Regular Expressions) and
built on top of Erlang's `:re` module. More information can be found
in the [`:re` module documentation](`:re`).

Regular expressions in Elixir can be created using the sigils
`~r` (see `sigil_r/2`):

    # A simple regular expression that matches foo anywhere in the string
    ~r/foo/

    # A regular expression with case insensitive and Unicode options
    ~r/foo/iu

A Regex is represented internally as the `Regex` struct. Therefore,
`%Regex{}` can be used whenever there is a need to match on them.
Keep in mind that all of the structs fields are private. And since
regexes are compiled, there is no guarantee two regular expressions
from the same source are equal, for example:

    ~r/(?<foo>.)(?<bar>.)/ == ~r/(?<foo>.)(?<bar>.)/

may return `true` or `false` depending on your machine, endianness,
available optimizations and others. You can, however, retrieve the source
of a compiled regular expression by accessing the `source` field, and then
compare those directly:

    ~r/(?<foo>.)(?<bar>.)/.source == ~r/(?<foo>.)(?<bar>.)/.source

## Escapes

Escape sequences are split into two categories.

### Non-printing characters

  * `\a` - Alarm, that is, the BEL character (hex 07)
  * `\e` - Escape (hex 1B)
  * `\f` - Form feed (hex 0C)
  * `\n` - Line feed (hex 0A)
  * `\r` - Carriage return (hex 0D)
  * `\t` - Tab (hex 09)
  * `\xhh` - Character with hex code hh
  * `\x{hhh..}` - Character with hex code hhh..

`\u` and `\U` are not supported. Other escape sequences, such as `\ddd`
for octals, are supported but discouraged.

### Generic character types

  * `\d` - Any decimal digit
  * `\D` - Any character that is not a decimal digit
  * `\h` - Any horizontal whitespace character
  * `\H` - Any character that is not a horizontal whitespace character
  * `\s` - Any whitespace character
  * `\S` - Any character that is not a whitespace character
  * `\v` - Any vertical whitespace character
  * `\V` - Any character that is not a vertical whitespace character
  * `\w` - Any "word" character
  * `\W` - Any "non-word" character

## Modifiers

The modifiers available when creating a Regex are:

  * `:unicode` (u) - enables Unicode specific patterns like `\p` and causes
    character classes like `\w`, `\W`, `\s`, and the like to also match on Unicode
    (see examples below in "Character classes"). It expects valid Unicode
    strings to be given on match

  * `:caseless` (i) - adds case insensitivity

  * `:dotall` (s) - causes dot to match newlines and also sets newline to `(*ANYCRLF)`.
    The new line setting, as described in the [`:re` documentation](`:re`),
    can be overridden by starting the regular expression pattern with:
    * `(*CR)` - carriage return
    * `(*LF)` - line feed
    * `(*CRLF)` - carriage return, followed by line feed
    * `(*ANYCRLF)` - any of the three above
    * `(*ANY)` - all Unicode newline sequences
    * `(*NUL)` - the NUL character (binary zero) (from Erlang/OTP 28)

  * `:multiline` (m) - causes `^` and `$` to mark the beginning and end of
    each line; use `\A` and `\z` to match the end or beginning of the string

  * `:extended` (x) - whitespace characters are ignored except when escaped
    or within `[..]`, and allow `#` to delimit comments

  * `:firstline` (f) - forces the unanchored pattern to match before or at the
    first newline, though the matched text may continue over the newline

  * `:ungreedy` (U) - inverts the "greediness" of the regexp
    (the previous `r` option is deprecated in favor of `U`)

  * `:export` (E) (since Elixir 1.19.3) - uses an exported pattern
    which can be shared across nodes or passed through config, at the cost of a runtime
    overhead to re-import it every time it is executed.
    This modifier only has an effect starting on Erlang/OTP 28, and it is ignored
    on older versions (i.e. `~r/foo/E == ~r/foo/`). This is because patterns cannot
    and do not need to be exported in order to be shared in these versions.

## Captures

Many functions in this module handle what to capture in a regex
match via the `:capture` option. The supported values are:

  * `:all` - all captured subpatterns including the complete matching string
    (this is the default)

  * `:first` - only the first captured subpattern, which is always the
    complete matching part of the string; all explicitly captured subpatterns
    are discarded

  * `:all_but_first` - all but the first matching subpattern, i.e. all
    explicitly captured subpatterns, but not the complete matching part of
    the string

  * `:none` - does not return matching subpatterns at all

  * `:all_names` - captures all named subpattern matches in the Regex as a list
    ordered **alphabetically** by the names of the subpatterns

  * `list(binary | atom)` - a list of named captures to capture

## Character classes

Regex supports several built in named character classes. These are used by
enclosing the class name in `[: :]` inside a group. For example:

    iex> String.match?("123", ~r/^[[:alnum:]]+$/)
    true
    iex> String.match?("123 456", ~r/^[[:alnum:][:blank:]]+$/)
    true

The supported class names are:

  * alnum - Letters and digits
  * alpha - Letters
  * blank - Space or tab only
  * cntrl - Control characters
  * digit - Decimal digits (same as \\d)
  * graph - Printing characters, excluding space
  * lower - Lowercase letters
  * print - Printing characters, including space
  * punct - Printing characters, excluding letters, digits, and space
  * space - Whitespace (the same as \s from PCRE 8.34)
  * upper - Uppercase letters
  * word  - "Word" characters (same as \w)
  * xdigit - Hexadecimal digits

There is another character class, `ascii`, that erroneously matches
Latin-1 characters instead of the 0-127 range specified by POSIX. This
cannot be fixed without altering the behavior of other classes, so we
recommend matching the range with `[\\0-\x7f]` instead.

Note the behavior of those classes may change according to the Unicode
and other modifiers:

    iex> String.match?("josé", ~r/^[[:lower:]]+$/)
    false
    iex> String.match?("josé", ~r/^[[:lower:]]+$/u)
    true
    iex> Regex.replace(~r/\s/, "Unicode\u00A0spaces", "-")
    "Unicode spaces"
    iex> Regex.replace(~r/\s/u, "Unicode\u00A0spaces", "-")
    "Unicode-spaces"

## Match limits

The underlying regex engine limits how much backtracking a single match
may perform. Patterns with nested quantifiers, such as `~r/(a+)+$/`, may
reach this limit on certain inputs (known as catastrophic backtracking).
When that happens, the functions in this module raise `SystemLimitError`
(since Elixir v1.21) instead of returning no match, since the outcome of
the match is unknown.

# `capture_opts`

```elixir
@type capture_opts() :: [
  return: :binary | :index,
  capture:
    :all | :first | :all_but_first | :none | :all_names | [binary() | atom()],
  offset: non_neg_integer()
]
```

Options for regex functions that capture matches.

# `named_captures_opts`

```elixir
@type named_captures_opts() :: [return: :binary | :index, offset: non_neg_integer()]
```

# `split_opts`

```elixir
@type split_opts() :: [
  parts: pos_integer() | :infinity,
  trim: boolean(),
  on:
    :first | :all | :all_but_first | :none | :all_names | [atom() | integer()],
  include_captures: boolean()
]
```

Options for `split/3`.

# `t`

```elixir
@type t() :: %Regex{opts: [term()], re_pattern: term(), source: binary()}
```

# `compile`

```elixir
@spec compile(binary(), binary() | [term()]) :: {:ok, t()} | {:error, term()}
```

Compiles the regular expression.

The given options can either be a binary with the characters
representing the same regex options given to the
`~r` (see `sigil_r/2`) sigil, or a list of options, as
expected by the Erlang's [`:re`](`:re`) module.

It returns `{:ok, regex}` in case of success,
`{:error, reason}` otherwise.

## Examples

    Regex.compile("foo")
    #=> {:ok, ~r/foo/}

    Regex.compile("foo", "i")
    #=> {:ok, ~r/foo/i}

    Regex.compile("*foo")
    #=> {:error, {~c"quantifier does not follow a repeatable item", 0}}

# `compile!`

```elixir
@spec compile!(binary(), binary() | [term()]) :: t()
```

Compiles the regular expression and raises `Regex.CompileError` in case of errors.

# `escape`

```elixir
@spec escape(String.t()) :: String.t()
```

Escapes a string to be literally matched in a regex.

## Examples

    iex> Regex.escape(".")
    "\\."

    iex> Regex.escape("\\what if")
    "\\\\what\\ if"

# `import`
*since 1.20.0* 

```elixir
@spec import(t()) :: t()
```

Imports a `regex` that has been exported, otherwise returns the `regex` unchanged.

This means it will lose the ability to be sent across nodes or passed through config,
but will be faster since it won't need to be imported on the fly every time it is executed.

Exported regexes only exist on OTP 28, so this has no effect on older versions.

## Examples

    Regex.import(~r/foo/E)
    ~r/foo/

    Regex.import(~r/foo/)
    ~r/foo/

# `match?`

```elixir
@spec match?(t(), String.t()) :: boolean()
```

Returns a boolean indicating whether there was a match or not.

## Examples

    iex> Regex.match?(~r/foo/, "foo")
    true

    iex> Regex.match?(~r/foo/, "bar")
    false

Elixir also provides text-based match operator `=~/2` and function `String.match?/2` as
an alternative to test strings against regular expressions and
strings.

# `named_captures`

```elixir
@spec named_captures(t(), String.t(), named_captures_opts()) :: map() | nil
```

Returns the given captures as a map or `nil` if no captures are found.

## Options

  * `:return` - when set to `:index`, returns byte index and match length.
    Defaults to `:binary`.
  * `:offset` - (since v1.12.0) specifies the starting offset to match in the given string.
    Defaults to `0`.

## Examples

    iex> Regex.named_captures(~r/c(?<foo>d)/, "abcd")
    %{"foo" => "d"}

    iex> Regex.named_captures(~r/a(?<foo>b)c(?<bar>d)/, "abcd")
    %{"bar" => "d", "foo" => "b"}

    iex> Regex.named_captures(~r/a(?<foo>b)c(?<bar>d)/, "efgh")
    nil

You can also retrieve indexes from the named captures. This is particularly
useful if you want to know if a named capture matched or not:

    iex> Regex.named_captures(~r/a(?<foo>b)c(?<bar>d)?/, "abc", return: :index)
    %{"bar" => {-1, 0}, "foo" => {1, 1}}

You can then use `binary_part/3` to fetch the relevant part from the given string.

# `names`

```elixir
@spec names(t()) :: [String.t()]
```

Returns a list of names in the regex.

## Examples

    iex> Regex.names(~r/(?<foo>bar)/)
    ["foo"]

# `opts`

```elixir
@spec opts(t()) :: [term()]
```

Returns the regex options.

See the documentation of `Regex.compile/2` for more information.

## Examples

    iex> Regex.opts(~r/foo/m)
    [:multiline]

    iex> Regex.opts(Regex.compile!("foo", [:caseless]))
    [:caseless]

# `re_pattern`

```elixir
@spec re_pattern(t()) :: term()
```

Returns the underlying `re_pattern` in the regular expression.

# `recompile`
*since 1.4.0* 

> This function is deprecated. It can be removed and it has no effect.

Recompiles the existing regular expression if necessary.

This checks the version stored in the regular expression
and recompiles the regex in case of version mismatch.

# `recompile!`
*since 1.4.0* 

> This function is deprecated. It can be removed and it has no effect.

Recompiles the existing regular expression and raises `Regex.CompileError` in case of errors.

# `replace`

```elixir
@spec replace(t(), String.t(), String.t() | (... -&gt; String.t()), [
  {:global, boolean()}
]) :: String.t()
```

Receives a regex, a binary and a replacement, returns a new
binary where all matches are replaced by the replacement.

The replacement can be either a string or a function that returns a string.
The resulting string is used as a replacement for every match.

When the replacement is a string, it allows specific captures of the match
using brackets at the regex expression and accessing them in the replacement
via `\N` or `\g{N}`, where `N` is the number of the capture. In case `\0` is
used, the whole match is inserted. Note that in regexes the backslash needs
to be escaped, hence in practice you'll need to use `\\N` and `\\g{N}`.

When the replacement is a function, it allows specific captures too.
The function may have arity N where each argument maps to a capture,
with the first argument being the whole match. If the function expects more
arguments than captures found, the remaining arguments will receive `""`.

## Options

  * `:global` - when `false`, replaces only the first occurrence
    (defaults to `true`)

## Examples

    iex> Regex.replace(~r/d/, "abc", "d")
    "abc"

    iex> Regex.replace(~r/b/, "abc", "d")
    "adc"

    iex> Regex.replace(~r/b/, "abc", "[\\0]")
    "a[b]c"

    iex> Regex.replace(~r/a(b|d)c/, "abcadc", "[\\1]")
    "[b][d]"

    iex> Regex.replace(~r/\.(\d)$/, "500.5", ".\\g{1}0")
    "500.50"

    iex> Regex.replace(~r/a(b|d)c/, "abcadc", fn _, x -> "[#{x}]" end)
    "[b][d]"

    iex> Regex.replace(~r/(\w+)@(\w+).(\w+)/, "abc@def.com", fn _full, _c1, _c2, c3 -> "TLD: #{c3}" end)
    "TLD: com"

    iex> Regex.replace(~r/a/, "abcadc", "A", global: false)
    "Abcadc"

# `run`

```elixir
@spec run(t(), binary(), capture_opts()) ::
  nil | [binary()] | [{integer(), integer()}]
```

Runs the regular expression against the given string until the first match.
It returns a list with all captures or `nil` if no match occurred.

## Options

  * `:return` - when set to `:index`, returns byte index and match length.
    Defaults to `:binary`.
  * `:capture` - what to capture in the result. See the ["Captures" section](#module-captures)
    to see the possible capture values.
  * `:offset` - (since v1.12.0) specifies the starting offset to match in the given string.
    Defaults to `0`.

## Examples

    iex> Regex.run(~r/c(d)/, "abcd")
    ["cd", "d"]

    iex> Regex.run(~r/e/, "abcd")
    nil

    iex> Regex.run(~r/c(d)/, "abcd", return: :index)
    [{2, 2}, {3, 1}]

    iex> Regex.run(~r/c(d)/, "abcd", capture: :first)
    ["cd"]

    iex> Regex.run(~r/c(?<foo>d)/, "abcd", capture: ["foo", "bar"])
    ["d", ""]

# `scan`

```elixir
@spec scan(t(), String.t(), capture_opts()) ::
  [[String.t()]] | [[{integer(), integer()}]]
```

Same as `run/3` but returns all non-overlapping matches of the regular expression.

A list of lists is returned, where each entry in the primary list represents a
match and each entry in the secondary list represents the captured contents.

## Options

  * `:return` - when set to `:index`, returns byte index and match length.
    Defaults to `:binary`.
  * `:capture` - what to capture in the result. See the ["Captures" section](#module-captures)
    to see the possible capture values.
  * `:offset` - (since v1.12.0) specifies the starting offset to match in the given string.
    Defaults to `0`.

## Examples

    iex> Regex.scan(~r/c(d|e)/, "abcd abce")
    [["cd", "d"], ["ce", "e"]]

    iex> Regex.scan(~r/c(?:d|e)/, "abcd abce")
    [["cd"], ["ce"]]

    iex> Regex.scan(~r/e/, "abcd")
    []

    iex> Regex.scan(~r/ab|bc|cd/, "abcd")
    [["ab"], ["cd"]]

    iex> Regex.scan(~r/ab|bc|cd/, "abbccd")
    [["ab"], ["bc"], ["cd"]]

    iex> Regex.scan(~r/\p{Sc}/u, "$, £, and €")
    [["$"], ["£"], ["€"]]

    iex> Regex.scan(~r/=+/, "=ü†ƒ8===", return: :index)
    [[{0, 1}], [{9, 3}]]

    iex> Regex.scan(~r/c(d|e)/, "abcd abce", capture: :first)
    [["cd"], ["ce"]]

# `source`

```elixir
@spec source(t()) :: String.t()
```

Returns the regex source as a binary.

## Examples

    iex> Regex.source(~r/foo/)
    "foo"

# `split`

```elixir
@spec split(t(), String.t(), split_opts()) :: [String.t()]
```

Splits the given target based on the given pattern and in the given number of
parts.

## Options

  * `:parts` - when specified, splits the string into the given number of
    parts. If not specified, `:parts` defaults to `:infinity`, which will
    split the string into the maximum number of parts possible based on the
    given pattern.

  * `:trim` - when `true`, removes empty strings (`""`) from the result.
    Defaults to `false`.

  * `:on` - specifies which captures to split the string on, and in what
    order. Defaults to `:first` which means captures inside the regex do not
    affect the splitting process. See the ["Captures" section](#module-captures)
    to see the possible capture values.

  * `:include_captures` - when `true`, includes in the result the matches of
    the regular expression. The matches are not counted towards the maximum
    number of parts if combined with the `:parts` option. Defaults to `false`.

## Examples

    iex> Regex.split(~r/-/, "a-b-c")
    ["a", "b", "c"]

    iex> Regex.split(~r/-/, "a-b-c", parts: 2)
    ["a", "b-c"]

    iex> Regex.split(~r/-/, "abc")
    ["abc"]

    iex> Regex.split(~r//, "abc")
    ["", "a", "b", "c", ""]

    iex> Regex.split(~r/a(?<second>b)c/, "abc")
    ["", ""]

    iex> Regex.split(~r/a(?<second>b)c/, "abc", on: [:second])
    ["a", "c"]

    iex> Regex.split(~r/(x)/, "Elixir", include_captures: true)
    ["Eli", "x", "ir"]

    iex> Regex.split(~r/a(?<second>b)c/, "abc", on: [:second], include_captures: true)
    ["a", "b", "c"]

    iex> Regex.split(~r/-/, "-a-b--c", trim: true)
    ["a", "b", "c"]

# `to_embed`
*since 1.19.0* 

```elixir
@spec to_embed(t(), [{:strict, boolean()}]) :: String.t()
```

Returns the pattern as an embeddable string.

If the pattern was compiled with an option which cannot be represented
as an embeddable modifier in the current version of PCRE and strict is true
(the default) then an ArgumentError exception will be raised.

When the `:strict` option is false the pattern will be returned as though
any offending options had not be used and the function will not raise any
exceptions.

Embeddable modifiers/options are currently:

  * 'i' - `:caseless`
  * 'm' - `:multiline`
  * 's' - `:dotall, {:newline, :anycrlf}`
  * 'x' - `:extended`

Unembeddable modifiers are:

  * 'f' - `:firstline`
  * 'U' - `:ungreedy`
  * 'u' - `:unicode, :ucp`

Any other regex compilation option not listed here is considered unembeddable
and will raise an exception unless the `:strict` option is false.

## Examples
    iex> Regex.to_embed(~r/foo/)
    "(?-imsx:foo)"

    iex> Regex.to_embed(~r/^foo/m)
    "(?m-isx:^foo)"

    iex> Regex.to_embed(~r/foo # comment/ix)
    "(?ix-ms:foo # comment\n)"

    iex> Regex.to_embed(~r/foo/iu)
    ** (ArgumentError) regex compiled with options [:ucp, :unicode] which cannot be represented as an embedded pattern in this version of PCRE

    iex> Regex.to_embed(~r/foo/imsxu, strict: false)
    "(?imsx:foo\n)"

# `version`
*since 1.4.0* 

> This function is deprecated. Use :re.version() instead.

Returns the version of the underlying Regex engine.

---

*Consult [api-reference.md](api-reference.md) for complete listing*
