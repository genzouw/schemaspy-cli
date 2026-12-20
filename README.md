# schemaspy-cli

schemaspy commandline interface

_Please contact me anytime if you have a problem or request! My information is posted at the bottom of this document._

# Install

Clone this repository, and add the cloned directory to `$PATH`.

```bash
git clone https://github.com/genzouw/schemaspy-cli.git ~/local/src/schemaspy-cli
export PATH="$PATH:$HOME/local/src/schemaspy-cli"
```

Add the `export` line to your shell profile (e.g. `~/.bashrc`) to keep it in new shells.

# Required

_Notice: Your OS is Redhat Family, Libraries will be installed automatically._

- Java (JRE)
- JDBC Driver (for your database)

# Usage

```bash
schemaspy [-h DB_HOST] [-u DB_USER] [-p DB_PASSWORD] -t DB_TYPE -d DB_NAME
```

## DB_TYPE

The following database types are supported.
The script tries to download SchemaSpy and the JDBC driver into `~/local/lib` when they are missing.
If the download fails, put the files into `~/local/lib` yourself: `schemaSpy_5.0.0.jar`, plus `postgresql-9.4.1212.jar` for pgsql, or both `mysql-connector-java-5.1.40-bin.jar` and `mysql-connector-java-5.1.40.tar.gz` for mysql.

- pgsql (PostgreSQL)
- mysql (MySQL)

Other database types of SchemaSpy may work if you put the JDBC driver jar into `~/local/lib` yourself.
`-t sqlite` is not supported: the driver class named in SchemaSpy 5.0.0's definition (`SQLite.JDBCDriver`) does not exist in sqlite-jdbc (`org.sqlite.JDBC`), so the script exits with a non-zero status.
Note that the script always passes `-s public` and has no option for the port.
For details, refer to [this page](http://schemaspy.sourceforge.net/).

## License

This software is released under the MIT License, see LICENSE.

## Author Information

[genzouw](https://genzouw.com)

- Twitter : @genzouw ( <https://twitter.com/genzouw> )
- Facebook : genzouw ( <https://www.facebook.com/genzouw> )
- Gmail : <genzouw@gmail.com>
