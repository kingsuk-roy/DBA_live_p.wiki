# 1. What is the profile.
**: Profile is a collection of resource limit, and password management policies assisgned to a database user.**
# 2. What is default role and restricted role.
# 3. If any user have assigned any role but user not able to access object what is the reason behind what have to do for that.
# 4. If managemt ask please set the strongest password policy for all how u do that.
**: For that we have to run 'utlpwdmg.sql' script from oracle_home/rdbms/admin location, so in profile  password_verify_function limit should reflect some password function, when user going to change password it will ask for strongest password.**

**In default profile it will reflect after run, but for other profile i have to set manually,**

**like  ALTER PROFILE APP_PROFILE LIMIT PASSWORD_VERIFY_FUNCTION ORA12C_VERIFY_FUNCTION;**

<img width="912" height="501" alt="image" src="https://github.com/user-attachments/assets/31172fd6-9ffe-4821-bac8-a9b99377cef5" />
