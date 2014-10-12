## Setup Tomcat
```
TOMCAT_INSTALL_DIR=/opt/uptake/tomcat/
TOMCAT=apache-tomcat-7.0.56
TOMCAT_URL=http://mirrors.ibiblio.org/apache/tomcat/tomcat-7/v7.0.56/bin/apache-tomcat-7.0.56.zip

mkdir -p $TOMCAT_INSTALL_DIR
cd $TOMCAT_INSTALL_DIR
wget $TOMCAT_URL
unzip $TOMCAT.zip
rm $TOMCAT.zip
chmod +x $TOMCAT_INSTALL_DIR/$TOMCAT/bin/*.sh
rm -rf $TOMCAT_INSTALL_DIR/$TOMCAT/webapps/docs/
rm -rf $TOMCAT_INSTALL_DIR/$TOMCAT/webapps/examples/
rm -rf $TOMCAT_INSTALL_DIR/$TOMCAT/webapps/host-manager/

// rm -rf $TOMCAT_INSTALL_DIR/$TOMCAT/webapps/manager/
// note - necessary for remote deployments
```

- automatically start on startup, via **upstart**: <br/>
`sudo su`
```
(echo 'description "Tomcat Server"' \
&& echo '' \
&& echo 'start on runlevel [2345]' \
&& echo 'stop on runlevel [!2345]' \
&& echo 'expect fork' \
&& echo 'respawn' \
&& echo 'respawn limit 10 5' \
&& echo '' \
&& echo 'env JAVA_HOME=/usr/lib/jvm/java-7-oracle' \
&& echo 'env JAVA_OPTIONS="-Djava.awt.headless=true -Xms512M -Xmx1024M -XX:MaxPermSize=256m -server -XX:+UseParallelGC"' \
&& echo 'env JAVA_OPTS="-Djava.awt.headless=true -Xms512M -Xmx1024M -XX:MaxPermSize=256m -server -XX:+UseParallelGC"' \
&& echo 'env CATALINA_OPTS="-Djava.awt.headless=true -Xms512M -Xmx1024M -XX:MaxPermSize=256m -server -XX:+UseParallelGC"' \
&& echo '' \
&& echo 'script' \
&& echo 'exec sudo -u ubuntu /opt/tomcat/bin/catalina.sh start' \
&& echo 'end script') > /etc/init/tomcat.conf
sudo su ubuntu
```

