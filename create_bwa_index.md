#summary Create a BWA index from sequences in stream for use with [bwa\_seq](bwa_seq.md).

# Biopiece: create\_bwa\_index

## Description

[create\_bwa\_index](create_bwa_index.md) creates a BWA index using ´bwa index´ on sequences found in the stream.

BWA must be installed in order for [create\_bwa\_index](create_bwa_index.md) to work. Read more here:

http://maq.sourceforge.net/bwa-man.shtml

## Usage

```
... | create_bwa_index [options]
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

To create a BWA index from a FASTA file, do:

```
read_fasta -i <FASTA file(s)> | create_bwa_index -d ~/my_dir -i my_index -x
```

You will then get the following files:

```
~/my_dir/my_index.ann
~/my_dir/my_index.bwt
~/my_dir/my_index.pac
~/my_dir/my_index.rbwt
~/my_dir/my_index.rpac
~/my_dir/my_index.rsa
~/my_dir/my_index.sa
```

And finally to use this new index with [bwa\_seq](bwa_seq.md), simply do:

```
read_fasta -i <FASTA file(s)> | bwa_seq -i ~/my_dir/my_index
```

## See also

[read\_fasta](read_fasta.md)

[bwa\_seq](bwa_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

September 2009

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[create\_bwa\_index](create_bwa_index.md) is part of the Biopieces framework.

http://www.biopieces.org