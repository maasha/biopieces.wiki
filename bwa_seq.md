#summary Use BWA to map sequences in the stream against a specified or genome or index.

# Biopiece: bwa\_seq

## Description

[bwa\_seq](bwa_seq.md) uses BWA to map sequences in the stream against a
specified index created with [format\_genome](format_genome.md) or [create\_bwa\_index](create_bwa_index.md).
Sequences can originate from Solexa or FASTQ type entries only (no FASTA).
[bwa\_seq](bwa_seq.md) allows mapping of reads with indels as opposed to [bowtie\_seq](bowtie_seq.md).

The resulting records are based on the SAM format (http://samtools.sourceforge.net/) and
look like this:

```
MAPQ: 37
FLAG: 0
SCORES: a```aa_a]aa^^`a]a`]`_`_]^a_S[_\R^]^YUYU[[[X^
Q_ID: 1_pZnOjxwXsN1
S_ID: M1_c29
REC_TYPE: SAM
S_BEG2: 6062
S_BEG: 6060
ISIZE: 0
SEQ: TATCAGCGTATGTCGTTACGTTACCGGCATGTGTATTCACTGTT
CIGAR: 44M
MRNM: =
---
```

BWA must be installed for [bwa\_seq](bwa_seq.md) to work. Read more about BWA here:

http://maq.sourceforge.net/

## Usage

```
... | bwa_seq [options] -g <genome>

or

... | bwa_seq [options] -i <index>
```

## Options

```
[-?           | --help]                 #  Print full usage description.
[-g <genome!> | --genome=<genome!>]     #  Choose target genome (instead of index).
[-i <string>  | --index_name=<string>]  #  Choose target index (instead of genome).
[-h <uint>    | --max_hits=<uint>]      #  Max hits to report           -  Default=all
[-c <uint>    | --cpus=<uint>]          #  Number of CPUs to use        -  Default=1
[-I <file!>   | --stream_in=<file!>]    #  Read input from stream file  -  Default=STDIN
[-O <file>    | --stream_out=<file>]    #  Write output to stream file  -  Default=STDOUT
[-v           | --verbose]              #  Verbose output.
```

## Examples

In order to use [bwa\_seq](bwa_seq.md) to map a stack of query sequences from a FASTQ file to a
specified index previously created with [create\_bwa\_index](create_bwa_index.md), do:

```
read_fastq -i query_sequences.fq | bwa_seq -i ~/my_dir/myindex
```

## See also

[format\_genome](format_genome.md)

[list\_genomes](list_genomes.md)

[create\_bwa\_index](create_bwa_index.md)

[read\_fastq](read_fastq.md)

[read\_solexa](read_solexa.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

September 2009

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[bwa\_seq](bwa_seq.md) is part of the Biopieces framework.

http://www.biopieces.org