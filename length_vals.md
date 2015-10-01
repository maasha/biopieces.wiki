# Biopiece: length\_vals

## Description

[length\_vals](length_vals.md) appends the length of the value for specified keys for each record.
For each specified key, key of the type `<key>_LEN` with the value length is added
to the record.

## Usage

```
... | length_vals [options]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-k <list>  | --keys=<list>]        #  Comma separated list of keys.
[-I <file!> | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-v         | --verbose]            #  Verbose output.
```

## Examples

Consider the following table in the file `test.tab`:

```
Human   123
Dog     45
Mouse   6
```

To find the length of all values in both columns, read in the table with [read\_tab](read_tab.md) and then pipe
to [length\_vals](length_vals.md):

```
read_tab -i test.tab | length_vals -k V0,V1   

V1_LEN: 3
V0_LEN: 5
V0: Human
V1: 123
---
V1_LEN: 2
V0_LEN: 3
V0: Dog
V1: 45
---
V1_LEN: 1
V0_LEN: 5
V0: Mouse
V1: 6
---
```

## See also

[sum\_vals](sum_vals.md)

[min\_vals](min_vals.md)

[max\_vals](max_vals.md)

[mean\_vals](mean_vals.md)

[analyze\_vals](analyze_vals.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[length\_vals](length_vals.md) is part of the Biopieces framework.

http://www.biopieces.org