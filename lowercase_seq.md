# Biopiece: lowercase\_seq

## Description

[lowercase\_seq] changes all uppercase letter in sequences to lowercase letters.

## Usage

```
... | lowercase_seq [options]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-I <file!> | --stream_in=<file!>]  #  Read input from stream file   -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to stream file   -  Default=STDOUT
[-v         | --verbose]            #  Verbose output.
```

## Examples

Consider the following sequence entry in FASTA format in the file `test.fna`:

```
>test
ACGACGCATNNNNNNactgatcga
```

To read in this sequence use [read\_fasta] to lowercase all letters:

```
read_fasta -i test.fna | lowercase_seq

SEQ: ACGACGCATNNNNNNACTGATCGA
SEQ_NAME: test
SEQ_LEN: 24
---
```

## See also

[read\_fasta]

[uppercase\_seq]

[swapcase\_seq]

[transliterate\_seq]

[transliterate\_vals]

## Author

Chol-Hee JUNG - Copyright (C) - All rights reserved.

jung.cholhee@gmail.com

November 2008

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[lowercase\_seq] is part of the Biopieces framework.

http://www.biopieces.org