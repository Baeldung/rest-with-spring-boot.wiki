Setup: MySQL

## Setup the mysql-server
`sudo apt-get install -y mysql-server`


## Create user
```
mysql -u root -p

create user stackUser@localhost identified by 'stackmy5ql';

CREATE schema if not exists stackexchange_prod;

GRANT ALL ON *.* TO stackUser;
``` 
