## Setup Tomcat
```
sudo su ubuntu
/opt/tomcat/bin/catalina.sh stop
sleep 1
cd /opt/
sudo rm -rf tomcat
sudo wget http://apache.imsam.info/tomcat/tomcat-7/v7.0.42/bin/apache-tomcat-7.0.42.tar.gz
sudo tar -xvf apache-tomcat-7.0.42.tar.gz
sudo rm apache-tomcat-7.0.42.tar.gz
sudo mv apache-tomcat-7.0.42 tomcat
sudo mkdir -p /var/log/tomcat
sudo mkdir -p /var/cache/tomcat
sudo chown -Rf ubuntu:ubuntu /var/log/tomcat
sudo chown -Rf ubuntu:ubuntu /var/cache/tomcat
sudo chown -Rf ubuntu:ubuntu /opt/tomcat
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

