#summary Create a sequence logo from an alignment in the stream.

# Biopiece: plot\_seqlogo

## Description

[plot\_seqlogo](plot_seqlogo.md) generates a sequence logo from aligned sequences in the stream.
The bit scores are calculated using Shannon's famous general formula for uncertainty
as documentet:

http://www.ccrnp.ncifcrf.gov/~toms/paper/hawaii/latex/node5.html

The maximum bit score is 2 and 4 for nucleotide and protein sequences, respectively.

The sequence logo is output in SVG (Scalable Vector Graphics) and you need a SVG viewer
to see the plot such as Firefox or Inskape (Inkscape can also be used to modify the resulting image).

Read more about Inkscape here:

http://www.inkscape.org

## Usage

```
... | plot_seqlogo [options]
```

## Options

```
[-?         | --help]               #  Print full usage description.
[-x         | --no_stream]          #  Do not emit records.
[-o <file>  | --data_out=<file>]    #  Write result to file.
[-I <file!> | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>  | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-v         | --verbose]            #  Verbose output.
```

## Examples

To read an alignment from file in FASTA format, use [read\_fasta](read_fasta.md) and to create a
sequence logo pipe the stream to [plot\_seqlogo](plot_seqlogo.md):

```
read_fasta -i align.fna | plot_seqlogo -xo seqlogo.svg
```

And the result will look like this:

![http://biopieces.googlecode.com/svn/wiki/seqlogo.png](http://biopieces.googlecode.com/svn/wiki/seqlogo.png)

## See also

[read\_fasta](read_fasta.md)

[calc\_bit\_scores](calc_bit_scores.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[plot\_seqlogo](plot_seqlogo.md) is part of the Biopieces framework.

http://www.biopieces.org