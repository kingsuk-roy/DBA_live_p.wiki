# 1. Knowledge of Different Oracle Database Releases
: 
# 2. Installation of Oracle Software, Silent Install, Binary copying from existing server, re-linking of Oracle Home
•	 runInstaller → Installs Oracle software.
•	db_install.rsp → Response file for software installation.
•	root.sh → Performs required root-level configuration.
•	dbca -silent → Creates the database.
•	netca -silent → Configures the listener.
Binary copy and relinking:
First we will take copy through ‘tar’ by below command
cd /u01/app/oracle/product/19c
tar -czpf dbhome_1.tar.gz dbhome_1
transfer that backup to target:
scp dbhome_1.tar.gz [oracle@192.168.56:/u01/app/oracle/product/19c/](mailto:oracle@192.168.56:/u01/app/oracle/product/19c/)
linking: we have to go home location and do that.
cd /u01/app/oracle/product/19c
tar -xzpf dbhome_1.tar.gz

# 3. Database Creation, manual and through Database Configuration Assistant
: Manual creation dba at last run catproc.sql and catalog.sql.
For catproc: all the pl sql packages go created, like stat gathering(DBMS_STATS).
For: catalog: Create data dictionary views, like dba_users,dba_data_files. 
# 4. Create / Alter / Drop database objects viz. Tablespaces,  Schemas , tables, views, indexes, Materialized Views, Procedures , functions, packages.
: Create index comm: create index idx_emp on employees(employee_id)
Rebuild index comm: alter index idx_emp rebuild. 
# 5. Setting Archive log / Noarchivelog mode
: In mount stat we have to do that activity, 
Comm: alter database archivelog/noarchivelog
# 6. Knowledge of different type of Indexes (Normal, Bitmap, Function Based, Composite indexes)
: Normal index means b-tree index where only unique values like (emp_id)
Comm: create index ind_emp on employees(employee_id;
: Bitmap index like where repeated value is mostly like fender M/F and T/F then we create bitmap index
Comm: create bitmap index ind_gender on employees(gender);

# 7. Database Backup / Recovery through Export, Import, RMAN
:
# 8 .Use of utilities like TOAD, SQL Developer,  SQL Loader etc.
:
# 9. Making  Tablespaces / Data Files Online / Offline.
: system and sysaux we need db down and start db in mount for restore and  recover.

: Users tablespace we can do offline in upon running state and we can do restore and recover.

: Undo if active undo is there we cant do offline, we can create new undo and make it default undo. Best on the alert log error we can take the decision.
# 10. Use of Data Dictionaries,  gather different statistics (table / system / dictionary / database)
:
# 11. Startup and Shutting Down database / listener,
: If we change the default port no for that we have to do from listener.ora file and reload the listener.
# 12. Different Open Mode of databases, viz, mount, read only
: 
13.  Database Reorganization
: 
14. Applying Oracle Patches
: 
15. Database Upgrade / Migration
: 
16. Modification of Instance Parameters in Init.ora / spfiles
: 
17. Acquaintance of using Oracle Support , creation of SRs etc.
: 
18. Knowledge of Basic Unix / Linux
: 
19. Knowledge of Windows
: No
20. Performance Tuning  (Query Tuning & Instance Tuning)
: 
21. Generation and Interpretation of AWR and ADDM Reports
: 
22. Must have work experience on Oracle Extended RAC; Oracle ASM (Automatic Storage Management)
: NO
23. Knowledge of Data Guard
: Yes
24. Use of Oracle Advisors
: 
# 25.  Cross platform database migration using transportable tablespaces
: Transportable Tablespaces are used to migrate large amounts of data between Oracle databases efficiently. Instead of exporting and importing all rows, we export the tablespace metadata using Data Pump and physically copy the datafiles to the target database. We then import the metadata using IMPDP. It is particularly useful for large database migrations and tablespace-level data movement.
# 26. Defragmentation of tables
: We will do row movement for specific table and shrink space like here HR user employees table got fragmented 
Some time we use shrink compact for holding the space for future data not release to the tablespace.
When we use only shrink then extra space will be released to tablespace.
Comm: 

ALTER TABLE HR.EMPLOYEES ENABLE ROW MOVEMENT;

ALTER TABLE HR.EMPLOYEES SHRINK SPACE;