#summary Create a Vmatch index from sequences in stream for use with [vmatch\_seq](vmatch_seq.md).

# Biopiece: create\_vmatch\_index

## Description

[create\_vmatch\_index](create_vmatch_index.md) creates a Vmatch index using mkvtree from the Vmatch packaged
using sequences found in the stream.

The Vmatch package must be installed in order for [create\_vmatch\_seq](create_vmatch_seq.md) to work.

Read more here:

http://www.vmatch.de/

## Usage

```
... | create_vmatch_index [options]
```

## Options

```
[-?          | --help]                  #  Print full usage description.
[-x          | --no_stream]             #  Do not emit records.
[-i <string> | --index_name=<string>]   #  Directory name to contain index files.
[-p <uint>   | --prefix_length=<uint>]  #  Minimum prefix that can be matched  -  Default=guessed
[-I <file!>  | --stream_in=<file!>]     #  Read input from stream file         -  Default=STDIN
[-O <file>   | --stream_out=<file>]     #  Write output to stream file         -  Default=STDOUT
[-v          | --verbose]               #  Verbose output.
```

## Examples

To create the Vmatch index from a FASTA file, do:

```
read_fasta -i <FASTA file(s)> | create_vmatch_index -i ~/my_vmatch_dir/my_vmatch_index -x
```

You will then get the following files:

```
~/my_vmatch_dir/my_vmatch_index.al1
~/my_vmatch_dir/my_vmatch_index.bck
~/my_vmatch_dir/my_vmatch_index.des
~/my_vmatch_dir/my_vmatch_index.lcp
~/my_vmatch_dir/my_vmatch_index.llv
~/my_vmatch_dir/my_vmatch_index.prj
~/my_vmatch_dir/my_vmatch_index.sds
~/my_vmatch_dir/my_vmatch_index.suf
~/my_vmatch_dir/my_vmatch_index.tis
```

And finally to use this new index with [vmatch\_seq](vmatch_seq.md), simply do:

```
read_fasta -i <FASTA file(s)> | vmatch_seq -i ~/my_vmatch_dir/my_vmatch_index
```

## See also

[read\_fasta](read_fasta.md)

[vmatch\_seq](vmatch_seq.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

August 2007

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[create\_vmatch\_index](create_vmatch_index.md) is part of the Biopieces framework.

http://www.biopieces.org