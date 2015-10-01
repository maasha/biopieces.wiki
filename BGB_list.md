#summary List Biopieces Genome Browser tracks.

# Biopiece: BGB\_list

## Description

[BGB\_list](BGB_list.md) lists Biopieces Genome Browser (BGB) tracks in a local installation of
the BGB for a given user.

## Usage

```
... | BGB_list <-u user> [options]
```

## Options

```
[-?          | --help]               #  Print full usage description.
[-u <string> | --user=<string>]      #  User to list tracks for        -  Default=<from ~/.biopiecesrc>
[-I <file!>  | --stream_in=<file!>]  #  Read input from stream file    -  Default=STDIN
[-O <file>   | --stream_out=<file>]  #  Write output to stream file    -  Default=STDOUT
[-v          | --verbose]            #  Verbose output.
```

## Examples

```
BGB_list -u maasha

ASSEMBLY: 2006-02-21
GENOME: S.aureus_COL
CLADE: Bacteria
TRACK: 05_GenBank_Annotation
USER: maasha
---
```

## See also

[BGB\_upload](BGB_upload.md)

[BGB\_intersect](BGB_intersect.md)

[BGB\_read\_track](BGB_read_track.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

December 2009

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[BGB\_list](BGB_list.md) is part of the Biopieces framework.

http://www.biopieces.org
