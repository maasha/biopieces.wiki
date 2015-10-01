#summary Align sequences in the stream.

# Biopiece: align\_seq

## Description

[align\_seq](align_seq.md) creates an alignment of all sequences in the stream.

[align\_seq](align_seq.md) currently uses Muscle as alignment engine, and Muscle must be installed in
order for [align\_seq](align_seq.md) to work.

For more about Muscle:

http://www.drive5.com/muscle/

## Usage

```
... | align_seq [options]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-I <file!> | --stream_in=<file!>]  #  Read input from stream file -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to stream file -  Default=STDOUT
[-v         | --verbose]            #  Verbose output.
```

## Examples

Consider the following file `test.fna` containing these FASTA entries:

```
>test1
CTAGCTTCGACT
>test2
GAATCGACT
>test3
ACGAAACTAGCATC
>test4
AGCATCGACT
>test5
TAACAGGCACT
```

In order to align these sequences read the file with [read\_fasta](read_fasta.md) and pipe the stream to
[align\_seq](align_seq.md):

```
read_fasta -i test.fna | align_seq 

SEQ: ---TAACAGGCACT
SEQ_LEN: 14
SEQ_NAME: test5
---
SEQ: -----GAATCGACT
SEQ_LEN: 14
SEQ_NAME: test2
---
SEQ: --CTAGCTTCGACT
SEQ_LEN: 14
SEQ_NAME: test1
---
SEQ: ACGAAACTAGCATC
SEQ_LEN: 14
SEQ_NAME: test3
---
SEQ: ----AGCATCGACT
SEQ_LEN: 14
SEQ_NAME: test4
---
```

The resulting alignment can then be written in FASTA format using [write\_fasta](write_fasta.md):

```
read_fasta -i test.fna | align_seq | write_fasta -x

>test5
---TAACAGGCACT
>test2
-----GAATCGACT
>test1
--CTAGCTTCGACT
>test3
ACGAAACTAGCATC
>test4
----AGCATCGACT
```

Or you can write the alignment in pretty text format using [write\_align](write_align.md):

```
read_fasta -i test.fna | align_seq | write_align -x

                          .    
test5            ---TAACAGGCACT
test2            -----GAATCGACT
test1            --CTAGCTTCGACT
test3            ACGAAACTAGCATC
test4            ----AGCATCGACT
Consensus: 50%   ----A-C----ACT
```

If there is only two aligned sequence in the stream, [write\_align](write_align.md) will output
a pairwise alignment in pretty text:

```
read_fasta -i test.fna -n 2 | align_seq | write_align -x

                     .  
test1       CTAGCTTCGACT
               |  ||||||
test2       ---GAATCGACT
```

## See also

[read\_fasta](read_fasta.md)

[write\_fasta](write_fasta.md)

[write\_align](write_align.md)

[invert\_align](invert_align.md)

[tile\_seq](tile_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[align\_seq](align_seq.md) is part of the Biopieces framework.

http://www.biopieces.org