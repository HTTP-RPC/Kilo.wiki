# System Requirements
* Apache Ant 1.9.4
* Apache Tomcat 8.0.15

# Shell Configuration
    export JDK_7=/Library/Java/JavaVirtualMachines/jdk1.7.0_79.jdk/Contents/Home

    export ANT_HOME=~/apache-ant-1.9.4
    export CATALINA_HOME=~/apache-tomcat-8.0.15
    export CATALINA_OPTS="-agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n"

    export PATH=$ANT_HOME/bin:$CATALINA_HOME/bin:$PATH

# SSL Configuration
In _$CATALINA_HOME/conf_, run the following (specifying "password" as the password):

    keytool -selfcert -alias tomcat -dname "CN=localhost, OU=<organization>, O=<full name>, L=<city>, ST=<state>, C=<country>" -keyalg RSA -keysize 2048 -validity 3650 -genkey -keystore tomcat.keystore

Uncomment the SSL Connector element in _$CATALINA_HOME/conf/server.xml_ and add the following attributes: 

    keystoreFile="${catalina.base}/conf/tomcat.keystore" keyAlias="tomcat" keystorePass="password"

Uncomment role and user information in _$CATALINA_HOME/conf/tomcat-users.xml_.

# Server Configuration
In _$CATALINA_HOME/conf/Catalina/localhost_, create two files:
* _httprpc-test-client.xml_ 
* _httprpc-test-server.xml_

Add the following to the first file:

    <Context docBase="/Users/<username>/work/HTTP-RPC/Client/JavaScript"/>

Add the following to the second file:

    <Context docBase="/Users/<username>/work/HTTP-RPC/Server/Java/httprpc-server-test/httprpc-server-test-1.0.war"/>
