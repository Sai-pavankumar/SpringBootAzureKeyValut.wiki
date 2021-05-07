Welcome to the SpringBootAzureKeyValut wiki!

User should have account (http://portal.azure.com) for access azure storage details like storage accountname,client Id,tenant id,client key etc..

API information:
 
1.http://localhost:8085/secret/key
  requestbody : 
       [{"key":"dbusername","value","password"},{"key":"dbusername1","value","password1"}]

   response : {"status" : "success"}

2.http://localhost:8085/secret?key=dbusername
   response : {"key":"dbusername","value","password"}