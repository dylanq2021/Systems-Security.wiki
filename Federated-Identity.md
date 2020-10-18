# Creating an AWS Key Pair
* Open Amazon EC2 console at https://console.aws.amazon.com/ec2/
* In navigation pane, choose **Key Pairs**
* Choose **Create key pair**
* Enter **Name** and description
* For **File Format** choose **pem**
* Click **Create key pair** and the key will automatically be downloaded

# Creating a Security Group
* In navigation panel choose **Security Groups**
* Choose **Create Security Group**
* Enter a name for the security group as well as a description
* In **Inbound Rules** section create rules for **HTTP**, **HTTPS**, and **SSH** and set the **Source** to **Anywhere** (0.0.0.0/0)
* Choose **Create Security Group**


# Creating an Amazon EC2 Instance
* Open Amazon EC2 console at https://console.aws.amazon.com/ec2/
* Choose **Launch Instance**
* Select an **Amazon Machine Image** (I chose RHEL 8)
* Continue to **Configure Instance Details** and select **Network**, **Subnet**, and **File systems** based on your environment
* On **Configure Security Group** select the group we just created
* Click **Review and Launch**

# Install Packages and enable
* sudo yum update -y && sudo yum install mariadb mariadb-server httpd -y && sudo yum install wget -y
* sudo systemctl enable mariadb
* sudo systemctl enable httpd

# Setup PHP 7.3 for Drupal
* sudo yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
* sudo yum -y install https://rpms.remirepo.net/enterprise/remi-release-8.rpm
* sudo dnf -y install dnf-utils
* sudo dnf -y module install php:remi-7.4
* sudo yum -y install php-gd php-pdo

# Start httpd and mariadb
* sudo systemctl start httpd
* sudo systemctl start mariadb

# MariaDB Setup
* sudo mysql_secure_installation

Create a user and answer the prompts, I selected "Yes" for them all

* mysql -u root -p

Setup the Drupal database

* CREATE DATABASE drupal;

* GRANT ALL ON drupal.* TO 'drupal'@'localhost' IDENTIFIED BY 'password';

* FLUSH PRIVILEGES;

* EXIT;

Restart the database

* sudo systemctl restart mariadb