# Biopiece: shuffle\_seq

## Description

[shuffle\_seq](shuffle_seq.md) shuffles the residue order within each sequence in the stream.
The shuffling is completely random and there is no need for additional piping
of the stream through [shuffle\_seq](shuffle_seq.md).

## Usage

```
... | shuffle_seq [options]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-I <file!> | --stream_in=<file>!]  #  Read input from stream file  -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-v         | --verbose]            #  Verbose output.
```

## Examples

Consider the following FASTA entry in the file `test.fna`:

```
>test
ACGACGCATNNNNNNactgatcga
```

To shuffle the sequence do:

```
read_fasta -i test.fna | shuffle_seq

SEQ: NcNNCAgaCNANGATattNgCGac
SEQ_NAME: test
SEQ_LEN: 24
---
```

## See also

[read\_fasta](read_fasta.md)

[random\_records](random_records.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[shuffle\_seq](shuffle_seq.md) is part of the Biopieces framework.

http://www.biopieces.org