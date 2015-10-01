#summary Analyzes the GC composition of sequences in the stream.

# Biopiece: analyze\_gc

## Description

[analyze\_gc](analyze_gc.md) analyzes the sequence specified by the SEQ key in each record and adds a
`GC%` key with the percentage GC composition of that particular sequence.

For more complex sequence analysis use [analyze\_seq](analyze_seq.md).

## Usage

```
... | analyze_gc [options]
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
ACGACGCATNNNNNNactgatcga
```

To analyze this sequence, read the file using [read\_fasta](read_fasta.md) and then pipe the stream through [analyze\_gc](analyze_gc.md):

```
SEQ_NAME: test
GC%: 37.50
SEQ: ACGACGCATNNNNNNactgatcga
SEQ_LEN: 24
---
```

If you have a stack of sequences in one file and you want to determine the mean GC content
of all the sequences, you can do it using the [mean\_vals](mean_vals.md) biopiece:

```
read_fasta -i test.fna | analyze_gc | mean_vals -k GC% -x

GC%_MEAN: 37.50
---
```

## See also

[read\_fasta](read_fasta.md)

[analyze\_seq](analyze_seq.md)

[mean\_vals](mean_vals.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2009

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[analyze\_gc](analyze_gc.md) is part of the Biopieces framework.

http://www.biopieces.org