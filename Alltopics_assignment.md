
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

1.	## How to check total/active/inactive session?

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

