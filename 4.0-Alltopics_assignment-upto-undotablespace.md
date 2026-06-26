
# Parameter
## 1.	Create pfile from spfile to location '/home/oracle/init<sid.ora>

**My sid name is test, so created pfile in different location.**

<img width="940" height="612" alt="image" src="https://github.com/user-attachments/assets/aacde8e4-dd87-44c1-977c-067bb0883324" />

## 2.	Create password file with sys password as oracle1

**As my database is already upon running password file is already there no need to create again, only change sys user password.**

<img width="903" height="348" alt="image" src="https://github.com/user-attachments/assets/f9872423-78da-4eb9-8bfe-f732cdba17bd" />

## 3.	Create parameterfile in different location /u01 & start the DB to up and running condition

**At first will create parameter file in /u01 location.**

<img width="940" height="322" alt="image" src="https://github.com/user-attachments/assets/6b79f668-49d8-40d3-a136-a67cbe344d2b" />

**Now we start the database with this pfile, its working fine.**

<img width="940" height="610" alt="image" src="https://github.com/user-attachments/assets/0408f2e7-99fd-4ab6-906b-b4b592402f40" />

## 4.	How to check all parameters associated with database?

**By ‘show parameter’ we can get to see all the parameter, also we can get to see by view ‘v$parameter’**

<img width="940" height="545" alt="image" src="https://github.com/user-attachments/assets/c78fc5cc-2c3f-441c-8bf4-65883f14ae2c" />

## 5.	How to change specific parameters with Scope=both/spfile/memory?

**We can change any parameter value as per request, but its depends upon criteria ‘issys_modifiable’**

**Immediate: Here ‘open_cursors’ showing as immediate if we change the value like 300 to 350 no need down time we can use scope=Both also we can use spfile/memory any. it will impact immediate basic and current session as well, also change permanent basics.**

<img width="940" height="143" alt="image" src="https://github.com/user-attachments/assets/f4cd1532-e577-43e0-b7b4-17df98a34438" />

**False: If we use scope is spfile for that when database will again startup after down again read the parameter file then changed will be impacted, it will happen when ‘issys_modifiable’ is false.**

**Deferred: If we want to change any parameter for temporary then we will use scope= memory like only for today or any specific day. It will impact new session onwards not impacted current session if session altered then will impact.**

<img width="940" height="117" alt="image" src="https://github.com/user-attachments/assets/eadd368c-4ed4-4ff8-9019-cac444441479" />

## 6.	How to check which parameter files required DB bounce for the changes to get reflected?

**If ‘issys_modifiable’ is showing ‘false’ within the parameter the db need bounce for changes.**

**Here if we want to change ‘target_pdbs’ value 2 to 3/4 any the db need bounce**

<img width="940" height="164" alt="image" src="https://github.com/user-attachments/assets/a29723ad-d5c8-467d-995b-2e22cc95c7f3" />

## 7.	How to check which parameter files which can be change dynamically ?

**By v$parameter view in column ‘issys_modifiable’ value is showing immedite and deferred we can that parameter dynamically.**

## 8.	How to check which parameter files cannot be changed?

**By v$parameter view in column ‘issys_modifiable’ value is showing ‘false’ we cant change DB need to downtime.**

# PROCESS & SESSION:

## 1.How to check total/active/inactive session?

**By v$session view we can check active and inactive session.**
**Here.**

**Total session.**

<img width="940" height="209" alt="image" src="https://github.com/user-attachments/assets/e5022c50-5431-436e-af42-40da593644a5" />

**Total active session.**

<img width="940" height="132" alt="image" src="https://github.com/user-attachments/assets/25d33655-5721-4b86-9e0f-89aea968e9fd" />

**Total inactive session.**

<img width="940" height="139" alt="image" src="https://github.com/user-attachments/assets/562696d8-1861-47ba-a889-65e3d8b19e44" />


<img width="940" height="330" alt="image" src="https://github.com/user-attachments/assets/0c33fe00-cf69-4194-a988-bfd6cbdcca47" />

## 2.How to identify and kill inactive session?

**This is the inactive session.**

<img width="940" height="150" alt="image" src="https://github.com/user-attachments/assets/28c5435c-f848-4fe0-a864-6bc23c79fbca" />

**Now killed the inactive session.**

<img width="940" height="298" alt="image" src="https://github.com/user-attachments/assets/a8fb8dd4-4366-4572-b93f-8e7d945712a0" />

**After delete this its totally gone from v$session.**

<img width="940" height="312" alt="image" src="https://github.com/user-attachments/assets/a4eb8f6f-f8ea-42fc-9070-05a012b2d120" />

## 3. How to kill multiple inactive session via script?

**Have to create one sqlfile, within that write the script. **
**Whatever inactive session are there kill at time when run the script.**

<img width="940" height="192" alt="image" src="https://github.com/user-attachments/assets/ccd0c035-051d-4fc5-88e3-33aba89aa602" />

## 4.	Commands to check blocking session?

**By view v$session we can check the blocking session.**

## 5.	How to increase process parameters?

**Here process value is showing 300 and its false, if we want to change the parameter have to do in spfile, also change will reflect again DB restart.**

<img width="940" height="243" alt="image" src="https://github.com/user-attachments/assets/7ff4546f-6f92-45c1-952b-7a53bd34b3fb" />

**Now I going for change, but its through the error as I was logged inside the pluggable, if any parameter related change have to logged in from main DB means container DB.**

**After change it to 300 to 350 its not reflecting value till remain same.**

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/63226410-e8a3-4bfb-9c5e-33136a7a9102" />


**Shutdown the DB and again start now the value is showing 350.**

<img width="940" height="356" alt="image" src="https://github.com/user-attachments/assets/288c5874-0b2d-465a-8ac9-8537e5d3c05f" />


# ARCHIVELOG:

## 1.How to set recovery file destination to '/u01/app/oracle/FRA'

**My current location +FRA as I am using ASM environment, for change the location.**

<img width="940" height="210" alt="image" src="https://github.com/user-attachments/assets/58d76268-4b01-44b9-b932-91ab7c51d8cb" />

## 2.How to set recovery file destination Size to 8900MB

**My current recovery file size 12732 MB, have to change it to 8900M**

<img width="940" height="230" alt="image" src="https://github.com/user-attachments/assets/4d6c91f0-c2a5-49cd-9295-0f25e58bd8d1" />

## 3.How to enable and disable archivelog?

**By archive log list get to know my archivelog status, here its enable. If we want to change archive to noarchive database need to be in mount state. After change alter to open.**
**We can change by query ‘alter database noarchivelog’.**

<img width="940" height="247" alt="image" src="https://github.com/user-attachments/assets/c0661512-5983-45c1-ba58-4371de6981d0" />

## 4.How to Check size of archive generation per day

**We will check by view v$archived_log, here we will check only ‘completion_time’ and size like blocks * block_size. We will use trunc(completion_time) to get each day each data else like single day 28th it will come two or three times.**

<img width="940" height="302" alt="image" src="https://github.com/user-attachments/assets/e04d4349-07bc-4fd8-a2cd-b423fc4893f0" />

## 5.How to check FRA Usage?

**We check by view v$recovery_file_dest, here limit 12732 MB already used 10006MB.**

<img width="940" height="151" alt="image" src="https://github.com/user-attachments/assets/8d79fd85-3180-46f8-a678-1d814b19c9e9" />

# DB CREATE/DROP & MULTIPLEXING:

## 2. Multiplexing of Controlfile to location '/u02/app/control03.ctl'

**Currently I have only two control files ‘control01’ and ‘control02’.**

<img width="940" height="194" alt="image" src="https://github.com/user-attachments/assets/b5784ea9-0ca8-414a-bc8f-e46df1c46345" />

**Now we have to set another control another location /u02/app, already we have to create that path and set the control file.**

<img width="940" height="139" alt="image" src="https://github.com/user-attachments/assets/bd665735-9d39-4f91-b087-7a2fa6bdddc1" />

**After shutdown we have to copy any control file and pasted the same content inside ‘control03.ctl’**

<img width="940" height="249" alt="image" src="https://github.com/user-attachments/assets/5ed91f69-da94-4370-9ab2-98b285ea3e8b" />

**Again start the database and check the control files ‘control03.ctl’ also reflecting.**

<img width="940" height="468" alt="image" src="https://github.com/user-attachments/assets/316604a5-e56d-47bf-9092-363c8fd103b4" />

## 3.Multiplexing of Group & Member of Redologfile to different location.

Currently I have three groups and each group has only one member and location also same.

<img width="940" height="234" alt="image" src="https://github.com/user-attachments/assets/6a584e88-d4f5-4127-a8fd-8322db718cb4" />

**Now I will create another one member for group 1 in different location.**
**Inside /u02/app created.**

**Now showing for group 1 two members two different logfile location.**

<img width="940" height="301" alt="image" src="https://github.com/user-attachments/assets/7556a59b-0fdb-4954-b9ac-ede2abdc4a32" />

## 4.How to resize relogfile

**We cant resize the existing online logs, we have to create another group and provide the size accordingly like current size is for each group 200MB if we want to size 300MB the have to create another group 4.**

# Startup & Shutdown Stages:

## 1.How to start DB in restricted mode.

**If our database is upon running, then we have to shu immediate and again start in restrict, prior we can check which user have ‘restricted session’ privilege. Only sys and dba user have ‘restrict session’ privilege**

<img width="940" height="112" alt="image" src="https://github.com/user-attachments/assets/54c552c2-d79f-49e1-9030-074754e9a8fa" />

Now start with restrict mode, and try to logged in with ‘kingsuk’ user its through error as Kingsuk don’t have ‘restrict session’ privilege.

<img width="940" height="407" alt="image" src="https://github.com/user-attachments/assets/8b68a8bd-d68e-47c4-9786-1e60c5fd8e97" />

**Also we can check from v$instance logins as now restricted mode or not.**

<img width="721" height="295" alt="image" src="https://github.com/user-attachments/assets/a81d8c8a-2fb1-45a2-99ec-de755cda8adc" />

## 2.How to bring DB to no restricted mode.

**As my db currently running as restricted mode.**

**Query: alter system disable restricted session;**

<img width="940" height="609" alt="image" src="https://github.com/user-attachments/assets/1010089e-a257-4d25-9601-8cd1af8caa51" />

**From restricted to it become allowed and ‘kingsuk’ user able to logged in.**

# Listener & TNSnames:

## 1.Create listener with port 1721 via netmgr.

**Create a listener with 1721 port same process, only have to change both place listener and tnsp.**

<img width="940" height="530" alt="image" src="https://github.com/user-attachments/assets/25ce4ca6-a273-4d62-9ae3-3816b030df3d" />

## 2.Create TNSnames file with manual method.

**For manually create tnsnames we have go tns location $ORACLE_HOME/network/admin location have to open the file by vi editor and inserted the details.**

## 3.Perform DB connectivity using service name:

**Its connect through tnsp name ‘tnstest’ as currently my listener is upon running.**

<img width="940" height="386" alt="image" src="https://github.com/user-attachments/assets/92cb17c7-e710-4636-b18b-edf2139c1bbe" />

<img width="703" height="201" alt="image" src="https://github.com/user-attachments/assets/4da6400c-69f3-44b4-ac4c-ac3f86ee2730" />

**Now stop the listener then have to connect normally.**

<img width="940" height="442" alt="image" src="https://github.com/user-attachments/assets/eb31718b-12d7-4197-9c37-a3556a89a5e8" />

## 4.List out some ORA error if user is not able to do connectivity  using service name due to listener issues?

**No listener: 12541**

<img width="896" height="246" alt="image" src="https://github.com/user-attachments/assets/14e5bb75-44ae-48cf-b995-1aa746d26c10" />

**Tns not found, its not registered. 12154**

<img width="940" height="161" alt="image" src="https://github.com/user-attachments/assets/ef9861df-5fcc-4e58-a86e-e3793aa837d7" />

## 5.How to stop, start the Listener Process?

**Lsnrctl start name(listener name)/ Lsnrctl stop name(listener name)**

## 6.How to check status of listener?

**Lsnrctl status name(listener name)**

## 7.What command you will use to reload listener?

**Comm: lsnrctl reload name(listener name)**

<img width="940" height="204" alt="image" src="https://github.com/user-attachments/assets/b1cc64eb-9471-4b50-ab62-30d3a35cef80" />

## 8.How to check listener status from OS prompt?

**Comm: ps -ef|grep tns **

**Currently listener running.**

<img width="940" height="90" alt="image" src="https://github.com/user-attachments/assets/611c3cbe-1c05-4ad7-9a5e-64e4247639c6" />

## 9.How to kill listener process(PID) from OS prompt?

**I have checked from os prompt listener is running and pid is 10273, will kill by comm ‘kill -9 pid’ from root user.**

<img width="940" height="173" alt="image" src="https://github.com/user-attachments/assets/e042ea05-4007-4b72-ab5a-75c26db6d12f" />

## 10.How to check listener logs?

**If we check listener status there we get to know the listener log location.**

/u01/app/oracle/diag/tnslsnr/localhost/listest/alert/log.xml

<img width="940" height="347" alt="image" src="https://github.com/user-attachments/assets/465fd142-55a7-4047-8094-9dd4e78840ce" />


# Tablespace and datafiles

## 1.Create a tablespace sha_tb01.

<img width="940" height="308" alt="image" src="https://github.com/user-attachments/assets/03836d55-ec5f-4cf8-9f41-2799201b0f1e" />


## 2.Create a datafile named as shadb01.dbf in '/opt/stage/shadb01.dbf' with size 2GB

**If want to create datafile at first I have to create tablespace within that same path else it will through error.**

## 3.How to resize datafile sha_tb01.dbf to 4GB

**By : alter database datafile ‘path’ resize 4G**

<img width="940" height="153" alt="image" src="https://github.com/user-attachments/assets/cac69d2b-ad27-4366-af3a-9afbd7ac3347" />


## 4.How to check list of datafiles and tablespaces in database.

**By view dba_data_files**

<img width="940" height="433" alt="image" src="https://github.com/user-attachments/assets/23954b73-df87-4bf3-b15c-d6c920af6eea" />


## 5.Command to check tablespace utilization (%free,%used)

**We can check by view ‘dba_tablespace_usage_metrics’**

<img width="940" height="447" alt="image" src="https://github.com/user-attachments/assets/363459c3-d338-4aa9-8c47-584057afe922" />


## 6.How will you check the number of datafile & its size which belongs to spcific tablespace.

**By view ‘dba_data_files’ view we can check all those.**

## 7.How to Drop non default datafile?

**By query: alter tablespace users(tablespace name) drop datafile ‘(path of df)**

**No default means within tablespace there should be more than 1 datafile.**

