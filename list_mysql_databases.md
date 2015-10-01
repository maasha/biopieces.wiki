#summary Display all MySQL databases.

# Biopiece: list\_mysql\_databases

## Description

List all MySQL databases available by using [list\_mysql\_databases](list_mysql_databases.md), which uses
the system's ´mysqlshow´. Each database is output as a Biopiece record.

See how to setup default MySQL username and password here:
http://code.google.com/p/biopieces/wiki/HowTo#Howto_setup_default_MySQL_username_and_password

## Usage

```
list_genomes [options]
```

## Options

```

[-?          | --help]               #  Print full usage description.
[-u <string> | --user=<string>]      #  MySQL user           -  Default=<from ~/.biopiecesrc>
[-p <string> | --password=<string>]  #  MySQL user password  -  Default=<from ~/.biopiecesrc>
[-v          | --verbose]            #  Verbose output.
```

## Examples

To list all MySQL databases use [list\_mysql\_databases](list_mysql_databases.md):

```
list_mysql_databases                                

DATABASE: information_schema
---
DATABASE: mysql
---
DATABASE: test
---
```

## See also

[list\_mysql\_databases](list_mysql_databases.md)

[read\_mysql](read_mysql.md)

[remove\_mysql\_tables](remove_mysql_tables.md)

[write\_mysql](write_mysql.md)

## Author

Martin Asser Hansen - Copyright (C) - All rights reserved.

mail@maasha.dk

July 2009

## License

GNU General Public License version 2

http://www.gnu.org/copyleft/gpl.html

## Help

[list\_mysql\_databases](list_mysql_databases.md) is part of the Biopieces framework.

http://www.biopieces.org
