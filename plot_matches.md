#summary Generate a dotplot of matches in the stream.

# Biopiece: plot\_matches

## Description

[plot\_matches](plot_matches.md) is used to create dotplots of matches in the stream. The matches are found using
[match\_seq](match_seq.md). Default graphics are crufty ASCII and you probably want high resolution postscript
or SVG output instead with is easy using the `-t` switch. Plotting is done using GNUplot which
allows for different types of output the default one being crufty ASCII graphics.

[plot\_matches](plot_matches.md) uses `Q_BEG`, `Q_END`, `S_BEG`, `S_END`, and `STRAND` keys from the stream.

GNUplot must be installed for [plot\_chrdist](plot_chrdist.md) to work. Read more here:

http://www.gnuplot.info/

## Usage

```
... | plot_matches [options]
```

## Options

```
[-?          | --help]               #  Print full usage description.
[-x          | --no_stream]          #  Do not emit records.
[-o <file>   | --data_out=<file>]    #  Write result to file.
[-t <string> | --terminal=<string>   #  Terminal for output: dumb|x11|aqua|post|svg|png     -  Default=dumb
[-d <string> | --direction=<string>  #  Direction of matches to plot: both|forward|reverse  -  Default=both
[-T <string> | --title=<string>]     #  Set plot title               -  Default=plot_matches
[-X <string> | --xlabel=<string>]    #  Set x-axis label.
[-Y <string> | --ylabel=<string>]    #  Set y-axis label.
[-I <file!>  | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>   | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-v          | --verbose]            #  Verbose output.
```

## Examples

To create a dotplot of two _Helicobactor_ _pylori_ genomes first read in the sequence with [read\_fasta](read_fasta.md),
then find all matches between the genomes using [match\_seq](match_seq.md), and finally create the dotplot with [plot\_matches](plot_matches.md):

```
read_fasta -i H.pyl_26695.fna,H.pyl_j99.fna | match_seq | plot_matches -xt post -o dotplot.ps
```

And the result will look like this:

![http://biopieces.googlecode.com/svn/wiki/dotplot.png](http://biopieces.googlecode.com/svn/wiki/dotplot.png)

If you choose `-t svg` instead of `-t post` the output will be in SVG which is
neat since it can easily be modified using e.g. Inkscape to apply labels and such.

Read more about Inkscape here:

http://www.inkscape.org/

## See also

[read\_fasta](read_fasta.md)

[match\_seq](match_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[plot\_matches](plot_matches.md) is part of the Biopieces framework.

http://www.biopieces.org