# Column Names

The column headers in the TSV - i.e. the names of the attributes in your data - cannot start with "sys_" and must only contain letters, numbers, spaces, dashes or underscores.

# Primary Key

_the following will only be true once #142 merges_

# Relations

To create a relation from one record to another, represent that relation as a string URI within your TSV. The syntax for a relation is:
```
terra-wds:/${target-type}/${target-id}
```
For instance, to create a relation to a record of type "participant" with an id of "user-123":
```
terra-wds:/participant/user-123
```

# Arrays

To create an array value, represent that array using JSON syntax. That is, include all array values as a comma-delimited list inside square brackets `[]`. 

For instance, to create an array value containing the numbers 2, 4, and 6:
```
[2,4,6]
```

# Numbers

Unquoted numbers in your TSV will be created as numbers in WDS. `2`, `3.14`, and `-999` will all be created as numbers.

`"123"` will be created as a string, not a number, because it is in quotes.

WDS does NOT allow leading zeros in numbers. A value of 00045 will be created as a string.

# Booleans

All unquoted casings of "true" and "false" will be created as booleans in WDS. `True`, `true`, `tRuE`, and `TRUE` will all be booleans.

`"true"` will be created as a string, not a number, because it is in quotes.

Only "true" and "false" variants will become booleans. Other values which indicate booleans in some programming languages such as `0`, `1`, `Yes`, or `No` will be created as strings.

# Special Characters

To include most special characters inside a string value inside your TSV, simply wrap your string in double quotes. For instance, to include the tab character inside a string: `"hello   world"`. Without the quotes, the tab character would be treated as a delimiter.

To include the double-quote character itself inside a string value, escape it with a backslash: `"I said \"hello\""`.


