## 1. During oracle installation going to run runinstaller no happening, not able to see what is the reason.
**: Its mainly display related issues in putty, so for that we have to install one software excloude have to do some changes then problem will be resolve.**

## 2.	Manual database creation steps.
**:  Mandatory directory path have to check, if its not there we have to create, have to create nominal pfile in home/dbs location, manual entry in /etc/oratab location. Run the DB creation script then, we have to run cataproc.sql and catalog.sql script.**

## 3.	Why we run two script root.sh at the end oracle software installation.
**: Its perform additional os-level setup required by oracle installation. Also set the central oracle inventory directory (/etc/oratab).** 

## 4.	Why we run runinstaller during oracle software installation if we not run what will happen.
**: Creates and configure oracle home , Its install oracle database software binaries.**
**This activity will be missing, central oracle inventory directory will not create.**
