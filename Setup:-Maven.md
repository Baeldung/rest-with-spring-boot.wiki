## Set up Maven

```
MAVEN=apache-maven-3.2.3
MAVEN_URL=http://apache.mirrors.hoobly.com/maven/maven-3/3.2.3/binaries/apache-maven-3.2.3-bin.tar.gz
sudo su ubuntu
cd /opt
rm -rf maven
rm $MAVEN-bin.tar.gz
rm -rf $MAVEN-bin
rm -rf maven
wget $MAVEN_URL
tar -zxf $MAVEN-bin.tar.gz
rm $MAVEN-bin.tar.gz
mv $MAVEN/ maven/
sudo sh -c "echo 'export PATH=$PATH:/opt/maven/bin' >> /etc/profile.d/add_maven_to_path.sh"
export PATH=$PATH:/opt/maven/bin
chown ubuntu:ubuntu /opt/maven
```