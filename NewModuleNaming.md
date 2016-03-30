To better handle dependencies and make fusesoc better scalable to multiple sources for core files, a new naming scheme is designed.

The following properties should be part of a name: `vendor`, `library`, `name` and `version`.

## Core Description File

A core description file can have the the following formats.

* Multiple items

        [main]
        vendor = <vendor>
        library = <library>
        name = <name>
        version = <version>

* Extended name format, where @version is optional

        [main]
        name = <vendor>:<library>:<name>[@<version>]

* Compatibility name format (vendor, library are None then):_I propose using "" (empty string) instead of None //olofk_

        [main]
        name = <name>
        
## Dependency Format

Dependencies can be expressed:

* By name (compatibility), only local directories will be searched: _Why only local directories? //olofk_

        depend = <name>

* As triplet

        depend = <vendor>:<library>:<name>

* As version match

        depend = <vendor>:<library>:<name>@<version>

* As minimum version

        depend = <vendor>:<library>:<name>>=<version>