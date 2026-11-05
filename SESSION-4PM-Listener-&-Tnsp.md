# 1. What is listener?
**: Oracle listener is server side network service, which listens incoming client request on a specific ip address and port no.
It receive the client request and established the connection between client and database instance**

# 2. What is Tnsp?
**: Its is a client side network service which conatin ip address, port no and sid name. Which helps to established the connection.**

# 3. What is sqlnet.ora for which purpose its used.
 **: sqlnet.ora controls oracle net communication settings, authentication and connectionn timedout.**

**: Its used to define how oracle client and server communicate and handle network connection.**

# 4. How an user connection got established please explain.

**: Like user fired king/oracle@roy for connection, oracle check tnsnames.ora file proper ipadddress, port and service name is there. Then client contact with the listener on the database server. Then the listener identifies the requested database and direct to proper database server process. After that database verify username and password and connection got established.**  
