Welcome to the SpringBootAzureKeyValut wiki!

AzurekeyValut used for one of the secured Authentication mechanism for your Application. The Secrets are stored as keyVault and we can restrict to disable or modify username, password based privilege's. As we have different options using AWS,HashiCorp,CryptographyUtils. 
User should have account (http://portal.azure.com) for access azure storage details like storage accountname,client Id,tenant id,client key etc..

Navigation to keyVault : Login into Azure portal --> Search Microsoft Azure type Key Valut --> Choose Key Vault name --> click on Secrets.

Note : AzureConfig.java,DatabaseListener.java files, applicationproperties file (line 10,11) required for specific application.
       2. For Jenkins piple line and docker file for docker based deployments.
API information:
 
1.http://localhost:8085/secret/key
  requestbody : 
       [{"key":"dbusername","value","password"},{"key":"dbusername1","value","password1"}]

   response : {"status" : "success"}

2.http://localhost:8085/secret?key=dbusername
   response : {"key":"dbusername","value","password"}