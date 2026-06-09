# Daily activity as an oracle DBA

**1)	Monitor the filesystem.**

**2)	Monitor the Tablespaces.**

**3)	Monitor the FRA.**

**4)	Monitor the ASM**

## Monitor the filesystem: 

**For checking all the files physically from OS level have to type the command ‘df -h’ we get all the list of files and where its mounted, like below.**

<img width="940" height="337" alt="image" src="https://github.com/user-attachments/assets/25bafcad-73c9-4eab-a975-af3b295c0aa0" />

**Mainly we have to check where our database mounted, as I am using ASM here its installed root mount point, somewhere its in /u01. Any of files like root mount point or /u01 or maybe /u02 not able to reach use percentage 80% or more than that.**

**Here my mount point (/) reach 62% have to check that proactively, if anything can delete we have to do that.**

**Now we have to go inside through the path like /u01/app…… where mainly space occupied and which file we can delete.**

**Inside the grid home location and oracle home location we can’t delete anything for that database or asm got crashed it will be a very big problem.**

**Only we can delete unnecessary file like trc and trm files.**

**Right now will go inside the oracle directories and check which one how much space occupied.**

<img width="991" height="805" alt="image" src="https://github.com/user-attachments/assets/7df75cd0-90c3-4e0c-87cb-fe6388dda51e" />

**Here inside the oracle directories i reached up to oracle home we can't delete anywhere no un necessary files found, also we can't delete anything from oracle home else database will crash.**

## Now switched to grid user and have to monitor inside all the directories.
 
Now inside grid this location there trace file and alert log also there, we have have clean accordingly.

<img width="1055" height="816" alt="image" src="https://github.com/user-attachments/assets/a7ba32de-cf02-476b-8f5e-afec5b3a8b32" />

**For deleting the trc and trm files command below.**

command:
```
find /u01/app/grid/rdbms/test/test/trace -name ‘*.trc’ -mtime +2 -exec rm {} \ ;
```

Now trace file size is 47M.

<img width="600" height="555" alt="image" src="https://github.com/user-attachments/assets/94936ff0-823b-4452-968e-6d24931c92b4" />

**after delete file size got changed to 27M**

<img width="940" height="583" alt="image" src="https://github.com/user-attachments/assets/bc3f22e9-7b5c-4046-b08c-09033434d382" />

**Now inside the alert I have only one .xml file so cant delete that.**

<img width="940" height="269" alt="image" src="https://github.com/user-attachments/assets/d493c155-9618-4242-85f0-e4c778a04983" />

**Like that way we can monitor filesystem.**

## Monitoring the FRA

**For monitoring the fra at first we have the check the location and size etc for that we have to type**

**Show parameter recovery; we will get all the details.**

<img width="940" height="289" alt="image" src="https://github.com/user-attachments/assets/8c9522d2-a8e0-40fa-8c55-136a659ae6fc" />

**For monitoring the FRA we have to go more details by view v$recovery_file_dest we get to know total space of fra how much used and how much remain.**

**One more view foe flashback related recovery v$flashabck_database_log**

<img width="940" height="104" alt="image" src="https://github.com/user-attachments/assets/141651de-55d9-4ee8-baa3-83550d88aeaa" />

**As example our total space is now 12.43gb but used space came nearabout 10gb we have to delete data, so mainly we will delete olde archive log as per policy, from rman we have to delete that.**

<img width="940" height="525" alt="image" src="https://github.com/user-attachments/assets/d6b4cf88-60aa-4120-a1db-37636e0f3f7b" />

**I have deleted here sysdate -2 means two days archive log will be available.**

**It also can monitoring from asm as well, got deleted.**

<img width="940" height="484" alt="image" src="https://github.com/user-attachments/assets/71862d31-9e42-4b18-8b37-78d8f9bc79a4" />

**Now we will check again how much space increase in fra area.**

<img width="940" height="118" alt="image" src="https://github.com/user-attachments/assets/3e59a6be-0f56-43d0-aadf-9cf738479028" />

**Used space got decrease prior it was 3.79 gb now 3.29 gb**

**Now again I deleted archivelog ‘sysdate -1’**

<img width="940" height="630" alt="image" src="https://github.com/user-attachments/assets/d034ddc1-6715-4559-9af3-a7c0fa8df8a3" />

**Now only one days archivelog available.**

<img width="940" height="527" alt="image" src="https://github.com/user-attachments/assets/01415794-92a8-47dc-8edc-296ecab61733" />

**Like that way we will monitor FRA.**

## If we want to know where is my alert log location and trace file all those for that one view is there.

**v$diag_info**

<img width="940" height="433" alt="image" src="https://github.com/user-attachments/assets/c644d80a-4208-477a-b0b7-efeaa4b56615" />

**Else we can search by : find /u01 -name (diag or any name)**

<img width="940" height="392" alt="image" src="https://github.com/user-attachments/assets/fe571fcf-ca3e-4f29-8474-7690f106b15b" />

## Monitoring Tablespace 

**For monitoring tablespace view is “dba_tablespace_usage_metrics”**

<img width="940" height="170" alt="image" src="https://github.com/user-attachments/assets/2acdd5e5-674e-405d-aad7-c713d22fcaa3" />

**One more view “dba_data_files”**

<img width="940" height="485" alt="image" src="https://github.com/user-attachments/assets/aead41cf-6b5b-477f-b928-f478bf45a6ed" />
