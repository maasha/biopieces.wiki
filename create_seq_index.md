#summary Create an index from sequences in stream for use with [get\_seq](get_seq.md).

# Biopiece: create\_seq\_index

## Description

[create\_seq\_index](create_seq_index.md) creates a sequence index using sequences in the stream.

Identical sequence names will raise an error.

The resulting index will be:

```
index_dir/index_name.seq
index_dir/index_name.index
```

## Usage

```
... | create_seq_index [options]
```

## Options

```
[-?          | --help]                  #  Print full usage description.
[-x          | --no_stream]             #  Do not emit records.
[-d <dir>    | --directory=<dir>]       #  Directory to contain index files.
[-i <string> | --index_name=<string>]   #  Index name.
[-I <file!>  | --stream_in=<file!>]     #  Read input from stream file  -  Default=STDIN
[-O <file>   | --stream_out=<file>]     #  Write output to stream file  -  Default=STDOUT
[-v          | --verbose]               #  Verbose output.
```

## Examples

To create a sequence index from a FASTA file, do:

```
read_fasta -i <FASTA file(s)> | create_seq_index -d ~/my_dir -i my_index -x
```

You will then get the following files:

```
~/my_dir/my_index.index
~/my_dir/my_index.seq
```

## See also

[read\_fasta](read_fasta.md)

[get\_seq](get_seq.md)

[get\_genome\_seq](get_genome_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

September 2009

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[create\_seq\_index](create_seq_index.md) is part of the Biopieces framework.

http://www.biopieces.org