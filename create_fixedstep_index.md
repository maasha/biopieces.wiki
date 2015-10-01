#summary Create an index from fixedstep entries in the stream for use with [get\_fixedstep](get_fixedstep.md).

# Biopiece: create\_fixedstep\_index

## Description

[create\_fixedstep\_index](create_fixedstep_index.md) creates a index of fixedstep entries in the stream.

The resulting index will be:

```
index_dir/index_name.index
index_dir/index_name.wig
```

## Usage

```
... | create_fixedstep_index [options]
```

## Options

```
[-?          | --help]                  #  Print full usage description.
[-x          | --no_stream]             #  Do not emit records.
[-d <dir>    | --directory=<dir>]       #  Directory to cantain index files.
[-i <string> | --index_name=<string>]   #  Index name.
[-I <file!>  | --stream_in=<file!>]     #  Read input from stream file  -  Default=STDIN
[-O <file>   | --stream_out=<file>]     #  Write output to stream file  -  Default=STDOUT
[-v          | --verbose]               #  Verbose output.
```

## Examples

To create a sequence index from a fixedstep file, do:

```
read_fixedstep -i <fixedstep file(s)> | create_fixedstep_index -d ~/my_dir -i my_index -x
```

You will then get the following files:

```
~/my_dir/my_index.wig
~/my_dir/my_index.index
```

## See also

[read\_fixedstep](read_fixedstep.md)

[get\_fixedstep](get_fixedstep.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

June 2010

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[create\_fixedstep\_index](create_fixedstep_index.md) is part of the Biopieces framework.

http://www.biopieces.org