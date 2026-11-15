# 1. What is disk partitioning and how you will do that.
**: Partion or devided the the disk space into two part that we can called as disk partitioning, generally partion the disk space for allocationg it to different disk group. by command fdisk and mentiong disk path.**

# 2. Disk header status canditate menas?
**: Disk is there and redy for adding in disk group.**

# 3. How many types of header status is there can you expalin.
**: Generally three types memeber, canditate and former.**

# 4. After adding new disk in disk group what you will do and what will happen exactly after added the disk.
**: I will do scandisk command, for scanning the disk, then reblancing will happen, oracle will automatically reblanced all the extents with all disks in the disk group**.

# 5. What is the difference between snapshot standby and active dataguard which purpose we used.
**: The main difference is active dataguard is a kind of license we have take it from oracle, for that db status should be like readonly with apply, its mainly reporting purpose used, user can logged in and do only select activity at realtime, and primary load also not impacted.**

**In snapshoot standby its act like a primary, db status is in read and write mode, user can do their select,insert,uodate activity. Mainly its for tseting abd development purpose, redo received from primary but applied stopped at snapshot standby as MRP process stopped. Generally we convert physical standby to snapshot standby for testing and developemnt activity.**

6. What is your backup policy in your organization.
: Always three physical and logical backup available, its redudancy three.

7. What is the difference betweeen cumulative and incremental backup.
: 
8. if you are cloning one pluggable db inside same container, can i do it in open stataus or have to dismount the pdb.
9. What about the pluggable db archive log location.
10. Why we use pdb and cdb concept.
11. My db is no archive log mode can i take rman backup.
12. Which parameter or which things i have to set must before taking rman backup.
13. How can u set in oem configuration for that you will receive alert via mail.
14. After rac 2node steup which things i have to mendatory that installation need to complete.
15. Tell me some performance related issues u faced in DB 
16. If you have one container 5 pluggable where will be the alert log location of pluggable db
17. What is reblancing power have u ever change it or any idea on that.