Welcome to the dotBind wiki!

## Deployment to AWS

dotBind is deployed on an AWS EC2 instance. 

### Install Node
I used the following tutorial for installing node, but **make sure** you install node v5.10.1 or above, clone from the latest node repo (https://github.com/nodejs/node.git) **not** the one shown on tutorial. 
http://adndevblog.typepad.com/cloud_and_mobile/2014/12/setup-nodejs-enviroment-on-amazon-ec2-linux-1.html

### configuring Node
If you run into the following error message when configuring read-only files in the tutorial above
```E45: 'readonly' option is set (add ! to override)```

See the following stackoverflow post

http://stackoverflow.com/questions/28635647/how-can-i-save-a-file-i-opened-in-vim-as-the-wrong-user

I also used the following terminal commands

```:w !sudo tee %``` sudo save without exiting

```:q!``` to quit without saving (short for :quit!)

### Install Postgres
Follow the following wiki to set up the Postgres database
https://github.com/snowplow/snowplow/wiki/Setting-up-PostgreSQL#ec2

### Configure Postgres
```sudo vim /var/lib/pgsql9/data/pg_hba.conf```
configure postgres change method to trust

```sudo service postgresql start```
starts a postgresql server, make sure you restart the server every time you reconfigure

### Prosgres Terminal Commands
```sudo su - postgres```
log into postgres

```psql -U postgres``` 
log into psql as user postgres

```\list or \l```
list all databases

```\c someDatabase```
connect to the database named someDatabase

```\dt ```
show tables within someDatabase

