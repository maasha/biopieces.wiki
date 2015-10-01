#summary BLAST pairs of sequences in the stream against each other.

# Biopiece: blast\_seq\_pair

## Description

[blast\_seq\_pair](blast_seq_pair.md) uses NCBI's _bl2seq_ to BLAST the pairs of sequences found in the stream
against each other. The sequence type of the sequences is guessed automagically, but can
be specified using the `-p` switch (only necessary for _tblastx_).

Note that for _blastx_ the first sequence should be nucleotide, and for _tblastn_ the second
sequence nucleotide.

[blast\_seq\_pair](blast_seq_pair.md) emit records like the below example:

```
REC_TYPE: BLAST
Q_ID: test1
S_ID: test2
IDENT: 100.0
ALIGN_LEN: 20
MISMATCHES: 0
GAPS: 0
Q_BEG: 7
Q_END: 26
S_BEG: 7
S_END: 26
E_VAL: 5.0e-10
BIT_SCORE: 40.1
STRAND: +
---
```

Read more here:

[ftp://ftp.ncbi.nih.gov/blast/](ftp://ftp.ncbi.nih.gov/blast/)

## Usage

```
... | blast_seq_pair [options]
```

## Options

```
[-?           | --help]               #  Print full usage description.
[-p <string>  | --program=<string>    #  blastn|blastp|tblastn|blastx|tblastx     -  Default=guessed!
[-e <float>   | --e_val=<float>]      #  Expectation value                        -  Default=10
[-f <string>  | --filter=<string>]    #  Filter low complexity sequence (yes|no)  -  Default=no
[-w <uint>    | --word_size=<uint>]   #  BLAST word size.
[-m           | --megablast]          #  Enable megablast.
[-G           | --no_gaps]            #  Disable gapped BLAST.
[-I <file!>   | --stream_in=<file!>]  #  Read input from stream file              -  Default=STDIN
[-O <file>    | --stream_out=<file>]  #  Write output to stream file              -  Default=STDOUT
[-v           | --verbose]            #  Verbose output.
```

## Examples

Consider the following FASTA entries in the file `test.fna`:

```
>test1
CAGCACTAGCATCGACGACAGCACGCATAC
>test2
CAGCgggAGCATCGACGACAGCACGCA
```

In order to BLAST these against each other use [blast\_seq\_pair](blast_seq_pair.md):

```
read_fasta -i test.fna | blast_seq_pair         

SEQ_NAME: test1
SEQ: CAGCACTAGCATCGACGACAGCACGCATAC
SEQ_LEN: 30
---
SEQ_NAME: test2
SEQ: CAGCgggAGCATCGACGACAGCACGCA
SEQ_LEN: 27
---
REC_TYPE: BLAST
Q_ID: test1
S_ID: test2
IDENT: 100.0
ALIGN_LEN: 20
MISMATCHES: 0
GAPS: 0
Q_BEG: 7
Q_END: 26
S_BEG: 7
S_END: 26
E_VAL: 5.0e-10
BIT_SCORE: 40.1
STRAND: +
---
```

## See also

[read\_fasta](read_fasta.md)

[create\_blast\_index](create_blast_index.md)

[blast\_seq](blast_seq.md)

[write\_blast](write_blast.md)

[read\_blast\_tab](read_blast_tab.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

June 2011

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[blast\_seq\_pair](blast_seq_pair.md) is part of the Biopieces framework.

http://www.biopieces.org