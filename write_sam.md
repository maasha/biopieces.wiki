#summary Write sequences from stream in SAM format.

# Biopiece: write\_sam

## Description

[write\_sam](write_sam.md) writes sequence from the data stream in SAM format if the stream
contains the following keys:

  * Q\_ID
  * S\_ID
  * S\_BEG
  * MAPQ
  * CIGAR
  * SEQ

possibly including these optional keys:

  * Q\_ID2
  * S\_BEG2
  * TLEN
  * SCORES
  * NM
  * MD

[write\_sam](write_sam.md) is provisional only - no header section is output.

For more about the SAM format:

http://samtools.sourceforge.net/SAM1.pdf

## Usage

```
... | write_sam [options]
```

## Options

```
[-?          | --help]               #  Print full usage description.
[-x          | --no_stream]          #  Do not emit records.
[-o <file>   | --data_out=<file>]    #  Write result to file.
[-I <file!>  | --stream_in=<file!>]  #  Read input from stream file  -  Default=STDIN
[-O <file>   | --stream_out=<file>]  #  Write output to stream file  -  Default=STDOUT
[-Z          | --compress]           #  Compress output using gzip.
[-v          | --verbose]            #  Verbose output.
```

## Examples

Writing entries to file 'test.sam'.

```
... | write_sam -o test.sam -x
```

Write zipped entries to file 'test.sam.gz'.

```
... | write_sam -Z -o test.sam.gz -x
```

## See also

[read\_sam](read_sam.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

February 2013

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[write\_sam](write_sam.md) is part of the Biopieces framework.

http://www.biopieces.org
