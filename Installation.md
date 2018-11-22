# Database
- `lemlat_db.sql`: MySQL database dump used by LEMLAT 3.0 to process word-forms. All database tables are released under a [CC-BY-NC-SA 4.0 License](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- `lemlat_documentation.pdf`: description of the tables of `lemlat_db` and of the overall process of word-form analysis.


# Build environment

Source code and build environments are in the folder `lemlat_workspace`:

- Makefiles and packaging scripts for GNU/Linux and OSX are stored in the `lemlat_workspace/Lemlat_client` sub-folder.
- A Visual C solution is in the `lemlat_workspace/winBuild` sub-folder.

MySQL binaries are needed to build up the embedded databases.

# Binaries

In the `bin` directory we provide a CLI implementation of the word-form analysis for Linux, OSX and Windows operating systems. Two versions are available:
- a client version, which requires a [working MySQL Server containing the provided database](https://www.mysql.com/downloads/).
- a standalone version, which uses an embedded version of the database.

## Client installation

### Prerequisites
In order to use this version you need a working copy of [MySQL Server](https://www.mysql.com/downloads/), in which the provided dump of the database can be stored. Once the MySQL is installed and running:
 
- download the archive containing the client version for your operation system.
- extract the archive and open a console in the extracted directory.
- edit the configuration file `my.cnf.sample` providing the information needed to access the database and save it as `my.cnf`.

## Standalone installation

- download the archive containing the embedded version for your operation system.
- extract the archive and open a console in the extracted directory.