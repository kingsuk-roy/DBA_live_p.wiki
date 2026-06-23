# Upgradation:

**For upgradation we use the utility tool “autoupgrade.jar” is faster process also upgrade multiple db at a time.**

**Autoupgrade processing mode:**

**Analyze:** It performs a read only pre-upgrade analysis of databases before upgrade and detects any issues which may prevent the successful completion of upgradation.it should be run in the source database like normal operations.

**Fixups:** In Fixup Mode, the AutoUpgrade utility detects and identifies both fixes that require manual intervention and AutoUpgrade utility can clear the fix during upgrade.

**Deploy:** In deploy mode it confirms that our database has been successfully upgraded and it copies the sqlnet.ora, listener.ora, tnsnames.ora from source to target home.

**Upgrade:** An upgrade completes with either deploy or upgrade, after this we can run our post upgrade checks.in this we can run our custom scripts on the upgraded databases in accordance with the configuration file that we have created. After this the upgraded oracle database starts with a new oracle home.

## Pre upgradtation check:

•	**Os compatibility(minimum 7.7 or more for linux)**

•	**ASM also should be greater or equal with DB version.**

•	**19c binaries should be available.**

•	**12c DB upon running.**

•	**Full DB backup.**

•	**Invalid objects.**

•	**UTLRP**

•	**FRA space utilization.**

•	**Modes of upgradation (Anayze and fixups)**

•	**Important parameter(shared pool, db cache, large pool etc)**

•	**Raise a CR/SR to oracle for upgradation time available one engineer if any issues come during upgradation.**

## Upgradation:

•	**Long running transection check (LRT)**

•	**Stop application.**

•	**Use the mode (Deploy or upgrade)**

## Post upgradation:

•	**Run utlrp for invalid objects.**

•	**Purge recycle bin.**

•	**Change compatible parameter.**

•	**Validate location of listener.ora,tns and sqlnet.**
