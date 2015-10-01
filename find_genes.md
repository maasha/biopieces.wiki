#summary Find genes in prokaryotic genomic sequences in the stream.

# Biopiece: find\_genes

## Description

[find\_genes](find_genes.md) locates genes in genomes and draft genomes.

[find\_genes](find_genes.md) output records like this:

```
REC_TYPE: GENE
S_ID: gi|48994873|gb|U00096.2|_4313
S_BEG: 4637612
S_END: 4638328
S_LEN: 717
STRAND: -
SEQ: MQTPHILIVED (...)
SEQ_LEN: 239
---
```

[find\_genes](find_genes.md) currently uses Prodigal as engine, and Prodigal 2.6 must be installed.

Read more here:

http://prodigal.ornl.gov/

## Usage

```
... | find_genes [options]
```

## Options

```
[-?          | --help]                #  Print full usage description.
[-f          | --full]                #  Only report full length genes.
[-p <string> | --procedure=<string>]  #  Procedure to use: single|meta  -  Default='single'
[-I <file!>  | --stream_in=<file!>]   #  Read input from stream file    -  Default=STDIN
[-O <file>   | --stream_out=<file>]   #  Write output to stream file    -  Default=STDOUT
[-v          | --verbose]             #  Verbose output.
```

## Examples

Here is how you find genes in a genome read in with [read\_fasta](read_fasta.md) and the result is written to KISS
format with [write\_kiss](write_kiss.md):

```
read_fasta -i genome.fna | find_genes | write_kiss -x
```

Or for a meta-genome use `-p meta`:

```
read_fasta -i genome.fna | find_genes -p meta | write_kiss -x
```

## See also

[read\_fasta](read_fasta.md)

[write\_kiss](write_kiss.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

December 2009

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[find\_genes](find_genes.md) is part of the Biopieces framework.

http://www.biopieces.org