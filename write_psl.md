# Biopiece: write_psl

## Description

[[write_psl]] outputs PSL records from the stream.
The PSL format consists of up to 21 columns:

  1. MATCHES      -  Number of non-repeat matches.
  1. MISMATCHES   -  Number of mismatches.
  1. REPMATCHES   -  Number of repeat matches.
  1. NCOUNT       -  Number of Ns.
  1. QNUMINSERT   -  Number of inserts in query.
  1. QBASEINSERT  -  Number of bases inserted in query.
  1. SNUMINSERT   -  Number of inserts in subject.
  1. SBASEINSERT  -  Number of bases inserted in subject.
  1. STRAND       -  Strand.
  1. Q_ID         -  Query ID.
  1. Q_LEN        -  Query length.
  1. Q_BEG        -  Query begin.
  1. Q_END        -  Query end.
  1. S_ID         -  Subject ID.
  1. S_LEN        -  Subject length.
  1. S_BEG        -  Subject begin.
  1. S_END        -  Subject end.
  1. BLOCKCOUNT   -  Block count.
  1. BLOCKSIZES   -  Block sizes.
  1. Q_BEGS       -  Query sequence blocks begins.
  1. S_BEGS       -  Subject sequence blocks begins.

Records can be written to BED format if the REC_TYPE equals PSL.
[[read_psl]] results in Biopiece records of the PSL type.

For more about the PSL format:

http://genome.ucsc.edu/FAQ/FAQformat#format2

## Usage

```
... | write_psl [[options]]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-x         | --no_stream]          #  Do not emit records.
[-o <file>  | --data_out=<file>]    #  Write result to file.
[-I <file!> | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-Z         | --compress]           #  Compress output using gzip.
[-v         | --verbose]            #  Verbose output.
```

## Examples

```
... | write_psl -x -o table.psl     #  Output data to file 'table.psl'.
... | write_psl -Z -o table.psl.gz  #  Output zipped data to file 'table.psl.gz'.
```

## See also

[[read_psl]]

[[blat_seq]]

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[[write_psl]] is part of the Biopieces framework.

http://www.biopieces.org