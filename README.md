Step-by-Step Deployment on AWS (Ubuntu Server)
1️⃣ Connect to Your AWS Instance

SSH into your EC2 or Lightsail server:

ssh ubuntu@your-server-ip

2️⃣ Update and Install Packages
sudo apt update && sudo apt upgrade -y


Install Apache, PHP, and MySQL:

sudo apt install apache2 mysql-server php libapache2-mod-php unzip curl -y


Install required PHP extensions:

sudo apt install php-mysql php-xml php-mbstring php-curl php-zip php-gd -y

3️⃣ Secure MySQL (Optional)
sudo mysql_secure_installation


You can choose to set a root password and disable remote access if desired.

4️⃣ Create MySQL Database and User

Log in to MySQL:

sudo mysql -u root


Then run the following commands:

CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'StrongPasswordHere';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;

5️⃣ Install WordPress in Apache Directory
cd /var/www/html
sudo rm index.html
sudo wget https://wordpress.org/latest.zip
sudo unzip latest.zip
sudo mv wordpress/* .
sudo rm -rf wordpress latest.zip


Set correct permissions:

sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html

6️⃣ Configure Apache

Create a virtual host file (optional):

sudo nano /etc/apache2/sites-available/wordpress.conf


Paste this:

<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html
    ServerName your-domain.com

    <Directory /var/www/html>
        AllowOverride All
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>


Enable the site and rewrite module:

sudo a2ensite wordpress
sudo a2enmod rewrite
sudo systemctl restart apache2

7️⃣ Complete WordPress Setup in Browser

Open your server's IP in a browser: http://your-server-ip

Fill in database info:

DB Name: wordpress

User: wpuser

Password: StrongPasswordHere

Finish the setup (create admin user, site title, etc.)

8️⃣ Install All-in-One WP Migration Plugin

Log into WordPress admin: http://your-server-ip/wp-admin

Go to Plugins > Add New

Search for “All-in-One WP Migration”

Click Install and then Activate

9️⃣ Upload and Restore Backup

Go to All-in-One WP Migration > Import

Choose File

Navigate to and select the .wpress backup file

If you're cloning this repo, download the .wpress file from:

git clone https://github.com/your-username/wordpress-aws-migration.git
cp wordpress-aws-migration/backup/*.wpress /home/ubuntu/


Wait for upload to finish, click “Proceed”

After restore, the site will log you out automatically
