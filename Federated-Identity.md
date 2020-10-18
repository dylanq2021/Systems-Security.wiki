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
