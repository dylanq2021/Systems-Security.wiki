**Problem 1:** wp-admin was not appearing on the web interface

**Solution 1:** I used setenforce 0 for SELinux to set it to permissive mode

**Problem 2:** MySQL was not accessible using the remote server account

**Solution 2:** Going into MySQL and discovering that I made an error in assigning the remote IP with the correct user account. Reassigning the account to the correct IP and user account solved this issue

**Problem 3:** Keepalived was not functioning between database 1 and database 2 and database 1 was encountering startup issues

**Solution 3:** After rewriting the file over in database 1 I discovered the configuration file was named incorrectly. Setting up proper MASTER and BACKUP configurations enabled redundancy and connectivity between the tow servers.
