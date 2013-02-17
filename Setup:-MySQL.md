## Setup the mysql-server
`sudo apt-get install -y mysql-server`

## Create user
```
mysql -u root -p
create user launchpadUser@localhost identified by 'launchmy5ql';

CREATE DATABASE `launchpad-provisioning_staging`;
CREATE DATABASE `launchpad-security_staging`;
GRANT ALL ON *.* TO launchpadUser;
``` 
