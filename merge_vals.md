#summary Merge values of keys in a record.

# Biopiece: merge\_vals

## Description

[merge\_vals](merge_vals.md) merges the values of a list of keys using a delimiter and saves the new value
as value of the first key.

## Usage

```
... | merge_vals [options]
```

## Options

```
[-?          | --help]               #  Print full usage description.
[-k <list>   | --keys=<list>]        #  List of values to merge.
[-d <string> | --delimit=<string>]   #  Merge delimiter              -  Default='_'
[-I <file!>  | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>   | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-v          | --verbose]            #  Verbose output.
```

## Examples

Consider the following record:

```
STRAND: +
Q_ID: test
CHR_END: 24515
SCORE: 78
CHR_BEG: 24477
BED_LEN: 39
REC_TYPE: BED
CHR: chr4
BED_COLS: 6
---
```

To merge the values so that the Q\_ID is joined with CHR, CHR\_BEG and CHR\_END, do:

```
... | merge_vals -k Q_ID,CHR,CHR_BEG,CHR_END

STRAND: +
CHR_END: 24515
Q_ID: test_chr4_24477_24515
CHR_BEG: 24477
SCORE: 78
REC_TYPE: BED
BED_LEN: 39
BED_COLS: 6
CHR: chr4
---
```

## See also

[rename\_keys](rename_keys.md)

[remove\_keys](remove_keys.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[merge\_vals](merge_vals.md) is part of the Biopieces framework.

http://www.biopieces.org