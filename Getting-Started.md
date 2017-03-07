# Build Jwala

1. [Install Git](https://git-scm.com/) 
2. [Install JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
3. [Install Gradle](https://docs.gradle.org/current/userguide/installation.html)
4. 	Clone jwala as follows
git clone https://github.cerner.com/malvern-hs/jwala.git jwala
5. Build jwala bundle using gradle
      `gradle clean zipJwalaTomcat`
6. Set JAVA_HOME and run apache tomcat
set JAVA_HOME=jdk1.7.0_45
7. Run jwala on tomcat

cd /jwala/jwala-tomcat/build/apache-tomcat-7.0.55/bin

Start Tomcat as follows

`catalina.bat run`



# Run Jwala
Jwala can run by using the war file build in the the above step 

OR 

By downloading the binary from git hub
https://github.cerner.com/malvern-hs/jwala/releases/download/${RELEASE_NO}/jwala-tomcat-0.0.22.zip

Example:
https://github.cerner.com/malvern-hs/jwala/releases/download/JWALA-0.0.21/jwala-tomcat-0.0.22.zip

unzip jwala-tomcat-0.0.22.zip to a location

Example
c:/apache-tomcat-7.0.55

Run tomcat

c:/apache-tomcat-7.0.55/bin/catalina.bat start

Jwala will be accessible from 

[Jwala](https://localhost:8001/jwala/) https://localhost:8001/jwala/

You can login using default credentials as, 

username: jwala 

password: jwala 
