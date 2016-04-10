# System Requirements
* Java 8 or later
* Apache Ant 1.9.4 or later
* Apache Tomcat 8.0.15 or later
* Xcode 7.3 or later
* Android Studio 1.3.1 or later

# Shell Configuration
    export JDK_8=/Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home
    export JAVA_HOME=$JDK_8

    export ANT_HOME=~/apache-ant-1.9.4

    export TOMCAT_8=~/apache-tomcat-8.0.15
    export CATALINA_HOME=$TOMCAT_8
    export CATALINA_OPTS="-server -Xms256m -Xmx1024m -agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n"

    export PATH=$ANT_HOME/bin:$CATALINA_HOME/bin:$PATH

# SSL Configuration
In _$CATALINA_HOME/conf_, run the following (specifying "password" as the password):

    keytool -selfcert -alias tomcat -dname "CN=localhost, OU=<organization>, O=<full name>, L=<city>, ST=<state>, C=<country>" -keyalg RSA -keysize 2048 -validity 3650 -genkey -keystore tomcat.keystore

Uncomment the SSL Connector element in _$CATALINA_HOME/conf/server.xml_ and add the following attributes: 

    keystoreFile="${catalina.base}/conf/tomcat.keystore" keyAlias="tomcat" keystorePass="password"

Uncomment role and user information in _$CATALINA_HOME/conf/tomcat-users.xml_.

# Server Configuration
In _$CATALINA_HOME/webapps_, create symbolic links to web archives:

    ln -s /Users/<username>/work/HTTP-RPC/Client/JavaScript ./httprpc-client-test
    ln -s /Users/<username>/work/HTTP-RPC/Server/Java/httprpc-server-test/httprpc-server-test.war .

In _$CATALINA_HOME/conf/server.xml_, set `unpackWARs="true"` for "localhost".