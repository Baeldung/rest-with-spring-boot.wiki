
# Create a new EC2 instance
- from: http://cloud-images.ubuntu.com/releases/precise/release/
- Ubuntu 64-bit AMI: ami-137bcf7a


# Setup the new instance

## Initial Instance setup
```
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y vim htop git curl iotop
sudo apt-get install -y libtool autoconf automake
sudo chown -Rf ubuntu:ubuntu /opt/
```

## Set up JAVA

```
sudo apt-get purge openjdk* --assume-yes
cd ~/

wget https://github.com/flexiondotorg/oab-java6/raw/0.2.6/oab-java.sh -O oab-java.sh
chmod +x oab-java.sh
sudo ./oab-java.sh -7
sudo apt-get install oracle-java7-jdk
```
