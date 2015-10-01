#summary List Biopieces Genome Browser tracks.

# Biopiece: BGB_list

## Description

[[BGB_list]] lists Biopieces Genome Browser (BGB) tracks in a local installation of
the BGB for a given user.

## Usage

```
... | BGB_list <-u user> [[options]]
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

[[BGB_upload]]

[[BGB_intersect]]

[[BGB_read_track]]

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

December 2009

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[[BGB_list]] is part of the Biopieces framework.

http://www.biopieces.org
