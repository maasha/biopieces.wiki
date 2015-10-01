# Biopiece: write\_bed

## Description

[write\_bed](write_bed.md) outputs BED (Browser Extensible Data) records from the stream.
The BED format consists of up to 12 columns, where the first three are mandatory.

  1. CHR - the name of the chromosome.
  1. CHR\_BEG  - the chromosome begin position.
  1. CHR\_END  - the chromosome end position.
  1. Q\_ID - the name of the feature.
  1. SCORE - a score between 0 and 1000.
  1. STRAND - the orientation of the feature.
  1. THICK\_BEG - begin position of 'thick' drawing used for UTRs.
  1. THICK\_END - end position of 'thick' drawing used for UTRs.
  1. ITEMRGB - RGB color code for feature.
  1. BLOCKCOUNT - number of exon blocks.
  1. BLOCKSIZES - list of block sizes.
  1. Q\_BEGS - list of block begins.

Records can be written to BED format if the REC\_TYPE is either:

  * BED - from [read\_bed](read_bed.md)
  * PSL - from [read\_psl](read_psl.md) or [blat\_seq](blat_seq.md)
  * PATSCAN - from [patscan\_seq](patscan_seq.md)
  * BLAST - from [read\_blast\_tab](read_blast_tab.md) or [blast\_seq](blast_seq.md)
  * VMATCH - from [vmatch\_seq](vmatch_seq.md)

... and if S\_ID key begins with 'chr'.

Also, generic records may be output as BED format if the record contains
CHR, CHR\_BEG, and CHR\_END keys and if the CHR value begins with 'chr'.

The number of columns output can be specified with the `-c` switch.
For more about the BED format:

http://genome.ucsc.edu/FAQ/FAQformat#format1

## Usage

```
... | write_bed [options]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-c <uint>  | --cols=<uint!>]       #  Number of columns to output.
[-C         | --check]              #  Check integrety of BED entries.
[-x         | --no_stream]          #  Do not emit records.
[-o <file>  | --data_out=<file>]    #  Write result to file.
[-I <file!> | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-Z         | --compress]           #  Compress output using gzip.
[-v         | --verbose]            #  Verbose output.
```

## Examples

```
... | write_bed -xo test.bed
```

To write a 3 column BED file:

```
... | write_bed -c 3 -xo test.bed
```

To check the integrity of the BED entries use the `-C` switch, which will raise
an error if the BED record is malformatted. This is useful if the Biopiece records
have been modified:

```
... | write_bed -xCo test.bed
```

## See also

[read\_bed](read_bed.md)

[read\_psl](read_psl.md)

[blat\_seq](blat_seq.md)

[patscan\_seq](patscan_seq.md)

[read\_blast\_tab](read_blast_tab.md)

[blast\_seq](blast_seq.md)

[vmatch\_seq](vmatch_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[write\_bed](write_bed.md) is part of the Biopieces framework.

http://www.biopieces.org