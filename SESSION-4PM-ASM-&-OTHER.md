# 1. What is disk partitioning and how you will do that.
**: Partion or devided the disk into two or more logical part that we can called as disk partitioning, After partitioning we can allocate then in different different disk group like data,fra,backup. by command lsblk we get to see the dik and exact space, by using fdisk and mentioned path we can partition it. again we can check it by lsblk for how many partition is there for that disk.**

# 2. Disk header status canditate menas?
**: Disk is there and redy for adding in a disk group.**

# 3. How many types of header status is there can you expalin.
**: Mainly four types memeber, canditate,provisioned and former.**

**Memeber: Disk is already added in a diskgroup.**

**Canditate: Disk is ready can add in a diskgroup.**

**Proviosioned: Disk has been prepared for diskgroup not yet part.**

**Former: Disk was previously part of a disk group currently removed.**

# 4. After adding new disk in disk group what you will do and what will happen exactly after added the disk.
**: I will do scandisk command, for scanning the disk, then reblancing will happen, oracle will automatically reblanced all the extents with all disks in the disk group**.

# 5. What is the difference between snapshot standby and active dataguard which purpose we used.
**: The main difference is active dataguard is a kind of license we have take it from oracle, for that db status should be like readonly with apply, its mainly reporting purpose used, user can logged in and do only select activity at realtime, and primary load also not impacted.**

**In snapshoot standby its act like a primary, db status is in read and write mode, user can do their select,insert,uodate activity. Mainly its for tseting abd development purpose, redo received from primary but applied stopped at snapshot standby as MRP process stopped. Generally we convert physical standby to snapshot standby for testing and developemnt activity.**

# 6. What is your backup policy in your organization.
**: Always three physical and logical backup available, its redudancy three.**

# 7. What is the difference betweeen cumulative and incremental backup.
**: Cumulative backup always start from last zero level backup whatever block changes it will take backup.**

**: Incremental it will taken from last level one backup to till whatever block changes it will take that that block copy.**

# 8. if you are cloning one pluggable db inside same container, can i do it in open stataus or have to mount the pdb.
**: There is no fix that we have stop or open any stat we can do cloning.**

# 9. What about the pluggable db archive log location.
**: In pdb and cdb architecture there same location for all pdb not separated as all are using same instance, online log file same for all, when its archiving its difficult to separate no ways are there.**

# 10. Why we use pdb and cdb concept.
**: if any company have three different DB, its located in three different server, its mainly costful maintenace cost also high, in pdb cdb, all three db using same instsnce and same server, it very efficient cost also reduced easy to manage and maintenace cost also less for that.**

# 11. My db is no archive log mode can i take rman backup.
**: In open mode of db i cant take rman backup, if db in mount state with no archive then can take backup.**

# 12. Which parameter or which things i have to set must before taking rman backup.
**: As per understanding db should be in archivelog mode, and sufficient space should be there in backup area.**

# 13. How can u set in oem configuration for that you will receive alert via mail.
**: **
# 14. After rac 2node steup which things i have to mendatory that installation need to complete.
**: **
15. Tell me some performance related issues u faced in DB 

# 16. If you have one container 5 pluggable where will be the alert log location of pluggable db
**: Alert log location is only one for container we can get information from there each pdb**.

# 17. What is reblancing power have u ever change it or any idea on that.
**: Reblancing power is, when any new disk added or dropped then happen how fast it will happen denote that power,default value is 1, if we use power limit more so it will impact on i/o, there should be performace issues in production, always we use it nominal in business hour.**
**we can check : show reblacing_power_limit**