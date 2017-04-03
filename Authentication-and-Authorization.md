# Jwala Authentication and Authorization framework

Jwala uses Spring Security framework for authentication and authorization. 
Jwala Authorization features will be based on a FLAG in the vars.properties file, this will be defaulted to true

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