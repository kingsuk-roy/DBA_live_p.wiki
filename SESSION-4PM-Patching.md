# 1. If we applied the patch asm is there, patch log will get store inside grid home or oracle home which location.
**: We have to apply patch from both home location so, log will store separately oracale_home/cfglogs oracle related and grid_home/cfglogs grid related.**
 
# 2. If the patched applied successfully binary and sql level can we roll back that patch, if yes what will be the steps.
**: Yes its possible to rollback, for that oracle automatically stored the data regarding rollback related information inside oracle_home/.patch_storage area, as per retention policy based on organization removed, like successfully applied and working fine, no issues receive from application team.**

# 3. Sql level patch menas database level patch where its applied what happend.
**: Its mainly update the data dictionary, sql level changes or update will get reflect.**
 
# 4. In precheck of patching please explain me related hold job.
**: In our db so many automated job is running like oem monitoring related, backup realted and some application related, we have to pause or hold that during patching activity.**

# 5. What is the main difference between opatch and opatchauto please explain.
**: opatch is applied for single instance single oracle_home for patching, opatchauto is applied for if we have rac environment multi instance and multi oracel_home have patch together opatch auto taking come in place.**
 