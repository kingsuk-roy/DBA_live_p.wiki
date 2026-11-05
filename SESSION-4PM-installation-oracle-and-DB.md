# 1. During oracle installation going to run runinstaller no happening, not able to see what is the reason.
**: Its mainly display related issues in putty, so for that we have to install one software excloude have to do some changes then problem will be resolve.**

# 2.	Manual database creation steps.
**:  Mandatory directory path have to check, if its not there we have to create, have to create nominal pfile in home/dbs location, manual entry in /etc/oratab location. Run the DB creation script then, we have to run cataproc.sql and catalog.sql script.**

# 3.	Why we run two script root.sh at the end oracle software installation.
**: Its perform additional os-level setup required by oracle installation. Also set the central oracle inventory directory (/etc/oratab).** 

# 4.	Why we run runinstaller during oracle software installation if we not run what will happen.
**: Creates and configure oracle home , Its install oracle database software binaries.**
**This activity will be missing, central oracle inventory directory will not create.**

# 5. During oracle installation where log get stored, oracle successfully installed or not any error we received or not .
  **: Its get stored inside oraInvetry location logs (/u01/app/oraInventory).**

<img width="876" height="251" alt="image" src="https://github.com/user-attachments/assets/35308252-37d9-4003-96d2-ec13f2c82c69" />

# 6. You logged in one server oracle software installed but ./runInstaller run or not how could you confirm that.
 **: For that i have to check installation related log inside the oraInventory location logs, i have to check install succeeded and config tool succeeded or not like below.**
 
<img width="1146" height="382" alt="image" src="https://github.com/user-attachments/assets/f9e67c52-aa8d-42aa-845a-547c8df7508c" />

# 7. If interviewer ask oracle software installed but root.sh script executed or not how you get to know or confirm.
 **: From oracle_home/install location root_lolaclhost.log file get to see, open that logfile and confirm that, executed successfully or not.**

<img width="1152" height="427" alt="image" src="https://github.com/user-attachments/assets/38f0af51-6588-4ca7-bdd9-17ee57183772" />


 