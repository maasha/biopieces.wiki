# Biopiece: fold\_seq

## Description

[fold\_seq](fold_seq.md) fold nucleotide sequence into secodary structure, which is useful to illustrate
e.g. miRNA hairpins. The resulting folding information may be uploaded to a custom UCSC Genome
Browser track (see [upload\_to\_ucsc](upload_to_ucsc.md)).

[fold\_seq](fold_seq.md) currently uses RNAfold from the Vienna package as folding engine. RNAfold must be
installed for [fold\_seq](fold_seq.md) to work. Read more about RNAfold here:

http://www.tbi.univie.ac.at/RNA/

## Usage

```
... | fold_seq [options]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-I <file!> | --stream_in=<file!>]  #  Read input from stream file   -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to stream file   -  Default=STDOUT
[-v         | --verbose]            #  Verbose output.
```

## Examples

Consider the following RNA sequence entry in FASTA format from the file `test.fna`:

```
>MI0000116
UUCAGCCUUUGAGAGUUCCAUGCUUCCUUGCAUUCAAUAGUUAUAUUCAAGCAUAUGGAAUGUAAAGAAGUAUGGAGCGAAAUCUGGCGAG
```

We can read that file with [read\_fasta](read_fasta.md) and then fold the sequence with [fold\_seq](fold_seq.md):

```
read_fasta -i test.fna | fold_seq

SIZE: 91
FREE_ENERGY: -36.20
SCORE: 36
SEQ: UUCAGCCUUUGAGAGUUCCAUGCUUCCUUGCAUUCAAUAGUUAUAUUCAAGCAUAUGGAAUGUAAAGAAGUAUGGAGCGAAAUCUGGCGAG
SEQ_NAME: MI0000116
SEQ_LEN: 91
SEC_STRUCT: ....(((...((..((((((((((((.((((((((.((((((.......))).))).)))))))).))))))))))))....)).)))...
CONF: 1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1 <truncated>
---
```

The resulting record contains the secondary structure in Stockholm format as the value to SEC\_STRUCT.
Also, the FREE\_ENERGY key is useful for selecting good structures. [grab](grab.md) is your friend. The CONF key
holds confidence information for the folding at any given position (not used, so set to 1s).

Now, if you have a fully configure UCSC Genome Browser system installed, it is possible to upload secondary
structure information. To do this, you must have a BED entry, and the folded sequence. The reasonable way to
do this is to have a BED file with the coordinates of the sequence you wish to fold and display and then the
magic:

```
read_bed -i <BED file> | get_genome_seq -g <genome> | fold_seq | upload_to_ucsc -d <genome> -t <my_table_rnaSecStr> -x
```

Notice that the table name _must_ contain the string 'rnaSecStr' to display the folding information in the
Genome Browser.

## See also

[read\_fasta](read_fasta.md)

[upload\_to\_ucsc](upload_to_ucsc.md)

[grab](grab.md)

[read\_bed](read_bed.md)

[get\_genome\_seq](get_genome_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[fold\_seq](fold_seq.md) is part of the Biopieces framework.

http://www.biopieces.org