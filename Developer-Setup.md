# System Requirements
* Apache Ant 1.9.4
* Apache Tomcat 8.0.15

# Shell Configuration
    export ANT_HOME=~/apache-ant-1.9.4
    export CATALINA_HOME=~/apache-tomcat-8.0.15
    export CATALINA_OPTS="-agentlib:jdwp=transport=dt_socket,address=8000,server=y,suspend=n"

    export PATH=$ANT_HOME/bin:$CATALINA_HOME/bin:$PATH

# SSL Configuration
In _$CATALINA_HOME/conf_, run the following (specifying "password" as the password):

    keytool -selfcert -alias tomcat -dname "CN=localhost, OU=Vellum, O=<full name>, L=<city>, ST=<state>, C=<country>" -keyalg RSA -keysize 2048 -validity 3650 -genkey -keystore tomcat.keystore

Uncomment the SSL Connector element in _$CATALINA_HOME/conf/server.xml_ and add the following attributes: 

    keystoreFile="${catalina.base}/conf/tomcat.keystore" keyAlias="tomcat" keystorePass="password"

Uncomment role and user information in _$CATALINA_HOME/conf/tomcat-users.xml_.