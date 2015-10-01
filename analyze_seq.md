#summary Analyzes the sequence composition of sequences in the stream.

# Biopiece: analyze\_seq

## Description

[analyze\_seq](analyze_seq.md) analyzes the sequence specified by the SEQ key in each record. The
frequency of all residues and indels is output for each record. Futhermore, GC%,
SOFT\_MASK% (soft masked sequence is indicated by lower case letters), and  HARD\_MASK%
(hard masked sequence consists of N's) are reported (even for protein sequences,
where this is non-sense).

## Usage

```
... | analyze_seq [options]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-I <file!> | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to file         -  Default=STDOUT
[-v         | --verbose]            #  Verbose output.
```

## Examples

Consider the file `test.fna` containing the single entry:

```
>test
ATCGNatcgn-._~
```

To analyze this sequence, read the file using [read\_fasta](read_fasta.md) and then pipe the stream through [analyze\_seq](analyze_seq.md):

```
read_fasta -i test.fna | analyze_seq

SEQ_NAME: test1
SEQ: ATCGNatcgn-._~
SEQ_LEN: 14
RES[A]: 2
RES[T]: 2
RES[C]: 2
RES[G]: 2
RES[N]: 2
RES[-]: 1
RES[.]: 1
RES[_]: 1
RES[~]: 1
SOFT_MASK%: 50.0
HARD_MASK%: 20.0
GC%: 40.0
---
```

If you have a stack of sequences in one file and you want to determine the mean GC content
of all the sequences, you can do it using the [mean\_vals](mean_vals.md) biopiece:

```
read_fasta -i test.fna | analyze_seq | mean_vals -k GC% -x

GC%_MEAN: 40.00
---
```

Similarly, if you want the total count of Ns in all sequences use the biopiece [sum\_vals](sum_vals.md):

```
read_fasta -i test.fna | analyze_seq | sum_vals -k RES[N]

RES[N]_SUM: 2
---
```

## See also

[read\_fasta](read_fasta.md)

[analyze\_gc](analyze_gc.md)

[mean\_vals](mean_vals.md)

[sum\_vals](sum_vals.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[analyze\_seq](analyze_seq.md) is part of the Biopieces framework.

http://www.biopieces.org
