# Database Setup
This is my guide for how I setup and configured MySQL and WordPress to work with redundancy on both web and database servers. The first step was to setup my databases.

u1-dylan - **IP**: 10.0.5.121, **Gateway**: 10.0.5.1, **DNS**: 10.0.5.1, .2, .3

u2-dylan - **IP**: 10.0.5.122, **Gateway**: 10.0.5.1, **DNS**: 10.0.5.1, .2, .3

u3-dylan - **IP**: 10.0.5.123, **Gateway**: 10.0.5.1, **DNS**: 10.0.5.1, .2, .3

### Create User Account:
* _adduser dylan_
* _usermod -aG sudo dylan_

### Setup MySQL
* _sudo apt install mysql-server_
* sudo mysql_secure_installation
* Answered Yes (Y) for all prompts
***
# Web Server Setup
### Installing Remi Repository
* _sudo yum install https://rpms.remirepo.net/enterprise/remi-release-7.rpm_
* _yum --disablerepo="*' --enablerepo="remi-safe" list php[7-9][0-9].x86_64_
### Installing PHP 7.4
* _sudo yum-config-manager --enable remi-php74_
* _sudo yum install php php-mysqlnd php-fpm_

Navigate to /etc/php-fpm.d and edit **_www.conf_** file by changing **listen** to /var/run/php-fpm/php-fpm.sock;

* _sudo systemctl start php-fpm_
***
# Configure MySQL Database
Navigate to /etc/mysql/mysql.conf.d and open **_mysql.cnf_** and change **bind-address** to the database IP

Run _sudo netstat -plunt | grep mysqld_ to test
***
# WordPress Setup
* Connect to MySQL using _sudo mysql -u root -p_
* Type **CREATE DATABSE wordpress;** to create the wordpress database

Next create users for the local and remote servers

* CREATE USER 'dylan'@'localhost' IDENTIFIED BY 'password';
* GRANT ALL PRIVILEGES ON wordpress.* to 'dylan'@'localhost';
* CREATE USER 'rmdylan'@'web_server_ip_here' IDENTIFED BY 'password';
* GRANT ALL PRIVILEGES ON wordpress.* to 'rmdylan'@'web_server_ip_here';
* FLUSH PRIVILEGES;
***
# Installing WordPress on Web Server
* _curl -O https://wordpress.org/latest.tar.gz_
* Extract using _tar xzvf latest.tar.gz_
* _cp /wordpress/wp-config-sample.php /wordpress/wp-config.php_
* _sudo setenforce 0_ (allows access to wp-admin)

Open **wp-config.php** and change DB_NAME, DB_USER, DB_PASSWORD, and DB_HOST to fit your information

* _sudo cp -a /wordpress/* /var/www/html_
* _sudo chown -R apache:apache /var/www/html_

WordPress can now be accessed at http://web-server-ip/wp-admin
***
# MySQL Replication
* Open /etc/mysql/mysql.conf.d/mysqld.cnf with a text editor
* Uncomment server-id and log_bin
* Replace binlog_do_db vlaue with wordpress

Login to MySQL as root

* CREATE USER 'replica'@'10.0.5.122' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON * .* TO 'replica'@'10.0.5.152';
* SHOW MASTER STATUS;

Record the information given here for later

* _sudo mysqldump -u root -p --opt wordpress > wordpress.sql_
* Copy the SQL dump to the second server

Create another wordpress database on the second MySQL server

* Open **mysqld.cnf** and uncomment **server-id** and **log_bin** while also changing server-id to 2
* Change **binlog_do_db** value to wordpress

Login as root to second MySQL server and run _STOP SLAVE;_

Enter the information as shown below
* CHANGE MASTER TO
* MASTER_HOST='10.0.5.121',
* MASTER_USER='replica',
* MASTER_PASSWORD='password',
* MASTER_LOG_FILE='mysql-bin.xxxxxx'.
* MASTER_LOG_POS=XXX;

**MASTER_LOG_FILE** and **MASTER_LOG_POS** are the values recorded from earlier
* Run _START SLAVE;_
* Check using _SHOW SLAVE STATUS;_
***
# Keepalived for Database Servers
* Edit /etc/sysctl.conf
* Add **net.ipv4.ip_nonlocal_bind=1** to the end
* _sudo sysctl -p_ 

Install keepalived
* _sudo apt-get -y install keepalived_
* _sudo nano /etc/keepalived/keepalived.conf_

Create keepalived file

* _sudo systemctl start keepalived_
* _sudo systemctl status keepalived_
***
[Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=10be916d-14c2-472d-b68b-ac4b00236dda)
***
# Configuration Files
[Keepalived Config File](https://github.com/dylanq2021/Systems-Security/blob/master/keepalived.conf)

[MySQLd Config File](https://github.com/dylanq2021/Systems-Security/blob/master/mysqld.cnf)

[WordPress Config File](https://github.com/dylanq2021/Systems-Security/blob/master/wp-config.php)
***
# References
https://blog.k.io/atech/mysql-mariadb-replication-redundancy

https://dev.mysql.com/doc/refman/8.0/en/

https://www.digitalocean.com/community/tutorials/how-to-optimize-wordpress-performance-with-mysql-replication-on-ubuntu-14-04

https://wordpress.org/support/article/how-to-install-wordpress/