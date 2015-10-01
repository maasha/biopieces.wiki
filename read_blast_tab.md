# Biopiece: read\_blast\_tab

## Description

[read\_blast\_tab](read_blast_tab.md) read tabular BLAST format created with [blast\_seq](blast_seq.md) and written
to file with [write\_blast](write_blast.md) - or with `blastall` and the `-m 8` or `-m 9` switch.
Each column in the table corresponds to the following keys:

  1. Q\_ID        -  Query ID.
  1. S\_ID        -  Subject ID.
  1. IDENT       -  Identity (%).
  1. ALIGN\_LEN   -  Alignment length.
  1. MISMATCHES  -  Number of mismatches.
  1. GAPS        -  Number of gaps.
  1. Q\_BEG       -  Query begin.
  1. Q\_END       -  Query end.
  1. S\_BEG       -  Subject begin.
  1. S\_END       -  Subject end.
  1. E\_VAL       -  Expect value.
  1. BIT\_SCORE   -  Bit score.

Furthermore, two extra keys are added to the record:

  * STRAND      -  Strand.
  * REC\_TYPE    -  Record type.

## Usage

```
read_blast_tab [options] -i <BLAST tabular file(s)>
```

## Options

```
[-?          | --help]               #  Print full usage description.
[-i <files!> | --data_in=<files!>]   #  Comma separated list of files or glob expression to read.
[-n <uint>   | --num=<uint>]         #  Limit number of records to read.
[-I <file!>  | --stream_in=<file!>]  #  Read input stream from file  -  Default=STDIN
[-O <file>   | --stream_out=<file>]  #  Write output stream to file  -  Default=STDOUT
[-v          | --verbose]            #  Verbose output.
```

## Examples

To read all BLAST entries from a file:

```
read_blast_tab -i test.blast
```

To read in only 10 records from a BLAST file:

```
read_blast_tab -n 10 -i test.blast
```

To read all BLAST entries from multiple files:

```
read_blast_tab -i test1.blast,test2.blast
```

To read BLAST entries from multiple files using a glob expression:

```
read_blast_tab -i '*.blast'
```


## See also

[create\_blast\_index](create_blast_index.md)

[blast\_seq](blast_seq.md)

[write\_blast](write_blast.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[read\_blast\_tab](read_blast_tab.md) is part of the Biopieces framework.

http://www.biopieces.org
