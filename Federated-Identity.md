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
* Select an **Amazon Machine Image** (I chose Ubuntu 18.04)
* Continue to **Configure Instance Details** and select **Network**, **Subnet**, and **File systems** based on your environment
* On **Configure Security Group** select the group we just created
* Click **Review and Launch**

Connecting to the instance is a simple as opening a windows command prompt and SSH into it using the .pem key downloaded from earlier
* ssh -i "dquirk.pem" ubuntu@ec2-54-89-207-245.compute-1.amazonaws.com

# Install LAMP
* sudo apt-get install tasksel
* sudo tasksel
* Untick all preselected options and then Tick LAMP Server
* There is no default password for MySQL

You can test the LAMP stack by creating a phpinfo file inside the Apache root directory
* cd /var/www/html
* sudo echo `"<?php echo phpinfo();?>" > info.php`

Go to a browser and enter http://IP_ADDRESS/info.php to confirm a successful installation

# Create a Wordpress Database
First log into MySQL as a root user
* mysql -u root -p

Create the database
* CREATE DATABASE wordpress;

Create a user and grant privileges to the database
* CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'password';
* GRANT ALL ON wordpress.* TO 'wpuser'@'localhost' IDENTIFIED BY 'password';
* FLUSH PRIVILEGES;
* EXIT;

# Install additional PHP Extensions
* sudo apt update
* sudo apt install php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip
* sudo systemctl restart apache2

# Download WordPress
* cd /var/www/html
* sudo rm index.html
* wget https://wordpress.org/latest.tar.gz
* sudo tar xvf latest.tar.gz
* sudo cp -R /var/www/html/wordpress/* /var/www/html/
* sudo rm -rf wordpress
* sudo chown -R www-data:www-data /var/www/html

# Configure HTTPS for Apache
* sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt
* sudo nano /etc/apache2/sites-available/default-ssl.conf (Found [here](https://github.com/dylanq2021/Systems-Security/blob/master/default-ssl.conf))
* sudo nano /etc/apache2/conf-available/ssl-params.conf (Found [here](https://github.com/dylanq2021/Systems-Security/blob/master/ssl-params.conf))
* sudo nano /etc/apache2/sites-available/000-default.conf (Found [here](https://github.com/dylanq2021/Systems-Security/blob/master/000-default.conf))

Enable the changes made in Apache
* sudo a2enmod ssl
* sudo a2enmod headers
* sudo a2ensite default-ssl
* sudo a2enconf ssl-params
* sudo apache2ctl configtest
* sudo systemctl restart apache2

You should now be able to access your site using HTTPS

# Setting up OAuth Authentication on WordPress using Discord
* Under **Plugins** select 'Add New'
* Search for 'SSO' and select the OAuth client by miniOrange and install it
* Go to https://discord.com/developers/applications and create an application

Note the Client ID and Secret as these will be needed later

* In the OAuth configuration under **Configure OAuth** select 'Discord'
* Input the Client ID and Secret from earlier
* Copy the redirect address
* Select **Test Configuration** and confirm it works

Proceed to **Attribute/Role Mapping**
* Select 'username' under the **Username** attribute (Note: All the options here worked for me, username just makes it look nicer)
* Logout and a Discord banner will now appear on the login screen

# Configuration Files
[Redirect Configuration File](https://github.com/dylanq2021/Systems-Security/blob/master/000-default.conf)

[SSL Configuration](https://github.com/dylanq2021/Systems-Security/blob/master/default-ssl.conf)

[SSL Paramters](https://github.com/dylanq2021/Systems-Security/blob/master/ssl-params.conf)
***
[Project 4 Reflections](https://github.com/dylanq2021/Systems-Security/wiki/Project-4-Reflections)
***
[Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=e8383c94-cc19-48ad-8f21-ac5801685b45)
***

# References
https://blog.ssdnodes.com/blog/install-a-lamp-stack-on-your-vps-tutorial/

https://blog.ssdnodes.com/blog/how-to-install-wordpress-on-ubuntu-18-04-with-lamp-tutorial/#:~:text=How%20to%20install%20WordPress%20on%20Ubuntu%2018.04%20using,5%20Step%205%3A%20Modify%20Apache%20configuration.%20More%20items

https://cyberwarzone.com/how-to-install-wordpress-on-ubuntu-18-04/

https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-16-04