#summary Write fixedStep from records in the stream.

# Biopiece: write\_fixedstep

## Description

[write\_fixedstep](write_fixedstep.md) outputs fixedStep format, which is one of three
formats of the wiggle type in the UCSC Genome Browser. The format consists of
entries like this:

```
fixedStep chrom=chr2L start=1 step=1
0.771
0.780
0.772
0.785
0.780
0.761
0.722
0.710
0.716
0.703
```

Which is generated from Biopiece records containing either `CHR` or `S_ID` keys and
either `CHR_BEG` or `S_BEG` keys along with `VALS` and `STEP` keys:

```
STEP: 1
CHR_BEG: 1
VALS: 0.771;0.780;0.772;0.785;0.780;0.761;0.722;0.710;0.716;0.703
CHR: chr2L
---
```

It is possible to specify an alternative key to `VALS` holding the fixedStep values
using the `-k` switch and an alternative step size using the `-s` switch.

For more about the fixedStep wiggle format:

http://genome.ucsc.edu/goldenPath/help/wiggle.html


## Usage

```
... | write_fixedstep [options]
```

## Options

```
[-?          | --help]               #  Print full usage description.
[-x          | --no_stream]          #  Do not emit records.
[-k <string> | --key=<string>]       #  Key holding fixedStep values -  Default=VALS
[-s <uint>   | --step=<uint>]        #  Step size                    -  Default=1
[-o <file>   | --data_out=<file>]    #  Write result to file.
[-I <file!>  | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>   | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-Z          | --compress]           #  Compress output using gzip.
[-v          | --verbose]            #  Verbose output.
```

## Examples

```
... | write_fixedstep
```

Or using speficied values:

```
... | write_fixedstep -k CONTIG
```

## See also

[read\_fixedstep](read_fixedstep.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[write\_fixedstep](write_fixedstep.md) is part of the Biopieces framework.

http://www.biopieces.org
