# Wordpress Deployment on LAMP Stack (Amazon Linux )

This project axplains how to deploy a Wordpress website o an AWS EC2 instance using the **LAMP stack** (Linux, Apache, MySQL, PHP). It alos enable Wordpress theme uplods via **vsFTP**.

---

## Architecture 

![](./image/WPD.png)

1. #### Install LAMP Stack 
        Install Apache, MySQL, and PHP on Amazon Linux EC2.
2. #### Install Wordpress Connector
        sido yum install php8.4-mysqlnd.x86_64

3. #### Download and Extract Wordpress 
        cd/var/www/html
        sudo wget https://wordpress.org/latest.tar.qz
        tar -xyzf latest.tar.gz
4. #### Access Wordpress
        Visit:
        https://<Your-Public-IP>/wordpress

    ### Database Setup

5. #### Create MySQL Database 
        mysql -u root -p 

6. #### Inside MySQL:
        CREATE DATABASE wordpressdb;

### Use the following credentials on WordsPress setup screen:

        Database Name: wordpressdb
        Username: root 
        Password: root
        Database Host; localhost 

### Site setup
    Site Title: TechBlog

    Username; root
    Password: root
    Email: a@gmail.com

### Grant Wordpress directory permission 
    sudo chmod -R 777 wordpress
### Complete Wordpress installation and login at:
    http://<Your-Public-IP>/wordpress

### Theme Upload via FTP (vsFTP Stetup)

6. #### Install and Configure vsFTPD
        sudo yum install vsftpd -y
        sudo systemmctl start vsftpd
### Allow ports 20 and 21 in your EC2 Security Group

7. #### Add FTP User and Permission 
        sudo useradd vsftp 
        sudo passwd vsftp
        sudo gpasswd -a vsftp apache
        sudo chown -R vsftp:apache /var/www/html/
        sudo systemctl restart vsftpd
8. #### Wordpress FTP Settings

     #### During theme upload, use:
     Hostname: localhost

     FTP Username: vsftp

    FTP Password: root 

#### Post Deployment
Login to Admin Panel

Add new posts

Install and activate new themes via FTP

## WordPress Deployment Summary (LAMP on AWS EC2)
This guide demonstrates how to deploy a WordPress website on an AWS EC2 instance running Amazon Linux, using the LAMP stack (Linux, Apache, MySQL, PHP). It covers all essential steps including WordPress installation, database configuration, and enabling FTP access via vsFTPD for seamless theme uploads. This deployment ensures a functional and customizable WordPress environment accessible through a web browser and manageable via the WordPress Admin Panel.
