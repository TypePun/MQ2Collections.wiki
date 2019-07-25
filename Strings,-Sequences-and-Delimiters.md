A _String_ is a sequence of zero or more characters. The characters may be of any alphabetic, numeric or graphic value.

A _Sequence_ is a series of _Strings_ separated by a _delimiter_. The default delimiter for sequences is the _comma_ (,) character. Collections that accept sequences have a **Delimiter** method which sets the default separator for a sequence.

Within a sequence a string may be quoted. Quoted strings are enclosed in matching double quote (") or single quote (') characters. Single or double quote characters are simply termed _quotation_ characters. If you want to include a quotation character in a string in a _sequence_ you should _escape_ the character. Characters are escaped by preceding the character with a backslash (\\) character.

String values in a sequence only need to be enclosed in quotation characters when the sequence includes a _delimiter_ character. In other chases, the quotation characters may be omitted.

#### Examples

Append a single string to a list.

```
declare l list
declare result string

/varset result ${l.Append[This is a single string]}
```

Append a single string with a comma. Note: the string is quoted because the default delimiter is a comma.

```
declare l list
declare result string

/varset result ${l.Append["Hello, world"]}
```

Append a single string with a comma, but change the delimiter to a "|" first. Because the delimiter is changed, the comma is not interpreted as a delimiter between strings in a sequence.

```
declare l list
declare old_delim string
declare result string

/varset old_delim ${l.Delimiter[|]}
/varset result ${l.Append[Hello, world]}
```

Append multiple strings, none of which contains a delimiter.

```
declare l list
declare result string

/varset result ${l.Append[First string,Second string,Third string]}
```

Append a multiple strings with a comma. Note: the strings are quoted because the default delimiter is a comma.

```
declare l list
declare result string

/varset result ${l.Append["Hello, world", "Hello, back to you!]}
```

Append a multiple strings with commas, but change the delimiter to a "|" first. Because the delimiter is changed, the comma is not interpreted as a delimiter between strings in a sequence.

```
declare l list
declare old_delim string
declare result string

/varset old_delim ${l.Delimiter[|]}
/varset result ${l.Append[Hello, world|Hello, back to you!]}
```