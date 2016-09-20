# System Requirements
* Java 8 or later
* Apache Ant 1.9.7 or later
* Apache Tomcat 8.0.15 or later
* Xcode 8 or later
* Android Studio 2.1 or later

# Shell Configuration
    export JDK_8=/Library/Java/JavaVirtualMachines/jdk1.8.0_102.jdk/Contents/Home
    export JAVA_HOME=$JDK_8

    export ANT_HOME=~/apache-ant-1.9.7

    export TOMCAT_8=~/apache-tomcat-8.0.15
    export CATALINA_HOME=$TOMCAT_8
    export CATALINA_OPTS="-server -Xms256m -Xmx1024m -agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n"

    export PATH=$ANT_HOME/bin:$CATALINA_HOME/bin:$PATH

# SSL Configuration
In *$CATALINA_HOME/conf*, run the following (specifying "password" as the password):

    keytool -selfcert -alias tomcat -dname "CN=localhost, OU=<organization>, O=<full name>, L=<city>, ST=<state>, C=<country>" -keyalg RSA -keysize 2048 -validity 3650 -genkey -keystore tomcat.keystore

Uncomment the SSL Connector element in *$CATALINA_HOME/conf/server.xml* and add the following attributes: 

    keystoreFile="${catalina.base}/conf/tomcat.keystore" keyAlias="tomcat" keystorePass="password"

Uncomment role and user information in *$CATALINA_HOME/conf/tomcat-users.xml*.

# Server Configuration
In *$CATALINA_HOME/webapps*, create symbolic links to web archives:

    ln -s /Users/<username>/work/HTTP-RPC/Client/JavaScript ./httprpc-client-test
    ln -s /Users/<username>/work/HTTP-RPC/Server/Java/httprpc-server-demo/httprpc-server-test.war .
    ln -s /Users/<username>/work/HTTP-RPC/Server/Java/httprpc-server-examples/httprpc-server-test.war .
    ln -s /Users/<username>/work/HTTP-RPC/Server/Java/httprpc-server-test/httprpc-server-test.war .
