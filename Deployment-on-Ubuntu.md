# Create a new EC2 instance
- from: http://cloud-images.ubuntu.com/releases/precise/release/
- Ubuntu 64-bit AMI: ami-137bcf7a


# Setup the new instance

## Initial Instance setup
```
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y vim htop git libtool autoconf automake curl iotop sysstat nmap build-essential nethogs s3cmd htop
sudo chown -Rf ubuntu:ubuntu /opt/
```

## Set up the Oracle JDK

```
sudo apt-get purge openjdk* --assume-yes
cd ~/
wget https://github.com/flexiondotorg/oab-java6/raw/0.3.0/oab-java.sh -O oab-java.sh
chmod +x oab-java.sh
```
- **note**: this may be a fixed alternative: `https://raw.github.com/helterscelter/oab-java6/master/oab-java.sh`


### JDK 7
```
sudo chown ubuntu:ubuntu /home/charlie/oab-java.sh.log
sudo echo "" > /home/charlie/oab-java.sh.log
sudo ./oab-java.sh -c -7
sudo apt-get install oracle-java7-jdk
```


### JDK 6
```
sudo ./oab-java.sh
sudo apt-get install sun-java6-jdk
```
