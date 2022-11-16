# Column Names

The column headers in the TSV - i.e. the names of the attributes in your data - cannot start with "sys_" and must only contain letters, numbers, spaces, dashes or underscores.

# Record Id (Primary Key)

The record id is the primary key of the record. Its value must be specified when retrieving or updating individual records. Any rows in a TSV that have the same value for the record id will be combined into the same record.

_the following will only be true once [#142](https://github.com/DataBiosphere/terra-workspace-data-service/pull/142) merges_

During TSV upload, you can specify (how??) which column in the TSV represents the record id.

If you do not specify a column, WDS will default to using the first column of the TSV. 

# Relations

To create a relation from one record to another, represent that relation as a string URI within your TSV. The syntax for a relation is:
```
terra-wds:/${target-type}/${target-id}
```
For instance, to create a relation to a record of type "participant" with an id of "user-123":
```
terra-wds:/participant/user-123
```

# Numbers

Unquoted numbers in your TSV will be created as numbers in WDS. `2`, `3.14`, and `-999` will all be created as numbers.

`"123"` will be created as a string, not a number, because it is in quotes.

WDS does NOT allow leading zeros in numbers. A value of 00045 will be created as a string.

# Booleans

All unquoted casings of "true" and "false" will be created as booleans in WDS. `True`, `true`, `tRuE`, and `TRUE` will all be booleans.

`"true"` will be created as a string, not a number, because it is in quotes.

Only "true" and "false" variants will become booleans. Other values which indicate booleans in some programming languages such as `0`, `1`, `Yes`, or `No` will be created as strings.

# Dates

To create a Date in WDS, specify a date value using ISO-8601 format of `YYYY-MM-DD`, for instance `2011-12-03`.

# Datetimes

To create a Datetime in WDS, specify a date value using ISO-8601 format of `YYYY-MM-DDTHH:MM:SS`, for instance `2011-12-03T10:15:30`.

Datetimes support nanoseconds as well, for example `2011-12-03T10:15:30.123456789`.

# Strings

Any values in your TSV that do not resolve to a relation, number, boolean, date, or datetime will be created as strings.

To explicitly create a string in WDS with a value that would otherwise resolve to a relation, number, boolean, date, or datetime, wrap your string in double quotes. For instance: `"123"` or `"true"`.

# Special Characters

To include most special characters inside a string value inside your TSV, simply wrap your string in double quotes. For instance, to include the tab character inside a string: `"hello   world"`. Without the quotes, the tab character would be treated as a delimiter.

To include the double-quote character itself inside a string value, escape it with a backslash: `"I said \"hello\""`.

# Arrays

To create an array value, represent that array using JSON syntax. That is, include all array values as a comma-delimited list inside square brackets `[]`. Values inside an array can be any of the datatypes above: relation, number, boolean, date, datetime, string.

_arrays of relations will only be supported once AJ-653 merges_

For instance, to create an array value containing the numbers 2, 4, and 6:
```
[2,4,6]
```

To create an array value containing strings:
```
[foo,bar,"\"baz\" is the best"]
```