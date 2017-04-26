# Jwala Authentication and Authorization framework

Jwala uses Spring Security framework for authentication and authorization. 
Jwala Authorization features will be based on a flag in the vars.properties file, this will be defaulted to true

### vars.properties
~~~~properties
jwala.authorization=true
jwala.role.admin=Jwala Administration 
~~~~
Jwala, is configured to use Tomcat realms. Jwala authentication and authorization can be configured using Tomcat Realms. 

Here is an example for using tomcat-users.xml and realms in server.xml

add the following realm in **server.xml**
~~~~xml
<Realm className="org.apache.catalina.realm.CombinedRealm">  
<Realm className="org.apache.catalina.realm.UserDatabaseRealm" resourceName="UserDatabase" />  
</Realm>
~~~~
Add the following to **tomcat-users.xml**
~~~~xml
<tomcat-users>

<role rolename="tomcat"/>

<role rolename="role1"/>  
<user username="tomcat" password="tomcat" roles="tomcat, Jwala Administrator"/>  
<user username="jwala" password="jwala" roles="tomcat, Jwala Administrator, manager"/>  
<user username="both" password="tomcat" roles="tomcat,role1"/>  
<user username="role1" password="tomcat" roles="role1"/>

</tomcat-users>
~~~~

## Authorization
Jwala UI allows 2 levels of authorization based on the assigned roles, viz. non-admin regular user and admin user. If there is no roles assigned and jwala.authorization is set to true. Then, the user will be considered as a non-admin user and will see a disabled "Configuration" tab. Also, delete and generate buttons on the Operations tabs are disabled. An authenticated user without any roles will be abe to do basic operations on JVM like Start, Stop, Thread dump, Heap dump. User will not be able to delete, deploy & generate and delete the JVM. Similar operations apply for web servers. An Authenticated user with the role specified in vars.properties. "Jwala Administrator" in this instance will be able to do all the operations disabled for non-admin users.
