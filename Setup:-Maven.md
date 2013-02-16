## Set up Maven

```
sudo su ubuntu
cd /opt
sudo rm -rf maven
sudo rm apache-maven-3.0.4-bin.tar.gz
sudo rm -rf apache-maven-3.0.4-bin
sudo rm -rf maven
sudo wget http://mirrors.hostingromania.ro/apache.org/maven/maven-3/3.0.4/binaries/apache-maven-3.0.4-bin.tar.gz
sudo tar -zxf apache-maven-3.0.4-bin.tar.gz
sudo rm apache-maven-3.0.4-bin.tar.gz
sudo mv apache-maven-3.0.4/ maven/
sudo sh -c "echo 'export PATH=$PATH:/opt/maven/bin' >> /etc/profile.d/add_maven_to_path.sh"
export PATH=$PATH:/opt/maven/bin
sudo chown ubuntu:ubuntu /opt/maven
```