#summary Use Bowtie to map sequences in the stream against a specified index.

# Biopiece: bowtie2\_seq

## Description

[bowtie2\_seq](bowtie2_seq.md) uses bowtie2 to map sequences in the stream against a specified index
created with [create\_bowtie2\_index](create_bowtie2_index.md). The resulting records are SAM type:

```
MAPQ: 42
STRAND: -
Q_ID: M01168:16:000000000-A1R9L:1:1101:16679:1790
S_ID: NODE_99_length_50022_cov_15.716165
REC_TYPE: SAM
TLEN: 498
S_BEG2: 32803
S_BEG: 32555
SEQ: TGGGAA (...)
CIGAR: 213M
Q_ID2: =
S_END: 32767
---
```

Bowtie2 must be installed for [bowtie2\_seq](bowtie2_seq.md) to work. Read more about bowtie2 here:

http://bowtie-bio.sourceforge.net/bowtie2/index.shtml

## Usage

```
... | bowtie2_seq [options] <-i index>
```

## Options

```
[-?           | --help]                 #  Print full usage description.
[-i <string>  | --index_name=<string>]  #  Choose target index (instead of genome).
[-t <string>  | --type=<string>]        #  Library type <paired|single> -  Default=single
[-m <uint>    | --mismatches=<uint>]    #  Mismatches allowed (0-3)     -  Default=0
[-c <uint>    | --cpus=<uint>]          #  Number of CPUs to use        -  Default=1
[-I <file!>   | --stream_in=<file!>]    #  Read input from stream file  -  Default=STDIN
[-O <file>    | --stream_out=<file>]    #  Write output to stream file  -  Default=STDOUT
[-v           | --verbose]              #  Verbose output.
```

## Examples

In order to use [bowtie2\_seq](bowtie2_seq.md) to map a stack of query sequences from a FASTA file to a
specified genome previously formatted with [create\_bowtie2\_index](create_bowtie2_index.md), do:

```
read_fasta -i query_sequences.fna | bowtie2_seq -i Bowtie/hg19
```

To determine the distribution of template length from a paired-end library you need to
make sure that the pairs are interleaved in the stream (use [order\_pairs), and then do:

```
... | order_pairs | bowtie2_seq -i Bowtie/hg19 -t paired | plot_distribution -k TLEN -x 
```

## See also

[read\_fasta](read_fasta.md)

[create\_bowtie2\_index](create_bowtie2_index.md)

[order\_pairs](order_pairs.md)

[plot\_distribution](plot_distribution.md)

[bowtie\_seq](bowtie_seq.md)

[bwa\_seq](bwa_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

January 2013

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[bowtie2\_seq](bowtie2_seq.md) is part of the Biopieces framework.

http://www.biopieces.org