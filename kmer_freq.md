#summary Determine the frequencies for k-mers in sequences in the stream.

# Biopiece: kmer\_freq

## Description

[kmer\_freq](kmer_freq.md) can be used to determine the frequencies of k-mers of sequences in the stream.
The resulting records look like this:

```
REC_TYPE: KMER_FREQ
KMER: GTAG
COUNT: 1
FREQ: 0.0204
---
```

## Usage

```
... | kmer_freq [options]
```

## Options

```
[-?          | --help]               #  Print full usage description.
[-s <uint>   | --size=<uint>]        #  K-mer size                      -  Default=4
[-I <file!>  | --stream_in=<file!>]  #  Read input from stream file     -  Default=STDIN
[-O <file>   | --stream_out=<file>]  #  Write output to stream file     -  Default=STDOUT
[-v          | --verbose]            #  Verbose output.
```

## Examples

Consider the following FASTA entry in the file `test.fna`:

```
>test
ATGCACATTGATGCACATTGATGCACATTGATGCACATTGATGCACATTG
```

To find k-mer frequencies read in the sequence with [read\_fasta](read_fasta.md) and then pipe to [kmer\_freq](kmer_freq.md):

```
read_fasta -i test.fna | kmer_freq -s 8
SEQ_NAME: test
SEQ: ATGCACATTGATGCACATTGATGCACATTGATGCACATTGATGCACATTG
SEQ_LEN: 50
---
REC_TYPE: KMER_FREQ
KMER: ATGCACAT
COUNT: 5
FREQ: 0.5
---
REC_TYPE: KMER_FREQ
KMER: TGCACATT
COUNT: 5
FREQ: 0.5
---
REC_TYPE: KMER_FREQ
KMER: GCACATTG
COUNT: 5
FREQ: 0.5
---
REC_TYPE: KMER_FREQ
KMER: CACATTGA
COUNT: 4
FREQ: 0.4
---
REC_TYPE: KMER_FREQ
KMER: ACATTGAT
COUNT: 4
FREQ: 0.4
---
REC_TYPE: KMER_FREQ
KMER: CATTGATG
COUNT: 4
FREQ: 0.4
---
REC_TYPE: KMER_FREQ
KMER: ATTGATGC
COUNT: 4
FREQ: 0.4
---
REC_TYPE: KMER_FREQ
KMER: TTGATGCA
COUNT: 4
FREQ: 0.4
---
REC_TYPE: KMER_FREQ
KMER: TGATGCAC
COUNT: 4
FREQ: 0.4
---
REC_TYPE: KMER_FREQ
KMER: GATGCACA
COUNT: 4
FREQ: 0.4
---
```

## See also

[read\_fasta](read_fasta.md)

[split\_seq](split_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

January 2011

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[kmer\_freq](kmer_freq.md) is part of the Biopieces framework.

http://www.biopieces.org
