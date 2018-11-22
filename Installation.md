# Installation

## Database
- lemlat_db.sql: MySQL database dump used by LEMLAT 3.0 to process wordforms. All tables are released under CC-BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/)
- lemlat_documentation.pdf: description of the tables of lemlat_db and of the overall process of wordform analysis


## Build environment

Source code and build enviroments are in the folder 'lemlat_workspace':
- Makefiles and packeging scripts for GNU/Linux and OSX are in sub-folder 'lemlat_workspace/Lemlat_client'
- A Visual C solution is in sub-folder 'lemlat_workspace/winBuild'

Mysql binaries are needed to build up the embedded databases


## Binaries

In the bin directory we provide a CLI implementation of the wordform analysis for Linux, OSX an Windows operation systems.
Two versions are made available:
- a client version, which requires a working MySQL server containing the provided database
- a stand alone version, which uses an embedded version of the database

### Client installation

#### Prerequisite
In order to use this version you need a working copy of MySQL Server in which the provided dump of the database is restored.
 
- download the archive containing the client version for your operation system
- extract the archive and open a console in the extracted directory
- edit the configuration file `my.cnf.sample` providing the information needed to access the database and save it as `my.cnf`

### Standalone installation
- download the archive containing the embedded version for your operation system
- extract the archive and open a console in the extracted directory

