## Ubuntu 18.04.4 LTS Initial Setup

### Change root password
```
Changing password for root.
(current) UNIX password: 
Enter new UNIX password: 
Retype new UNIX password: 
```

### Add new user and set password
```bash
# adduser xxx
# chgpasswd 
```

### Update the firewall
```bash
$ ufw app list
Available applications:
  OpenSSH
$ sudo ufw allow OpenSSH
Rules updated
Rules updated (v6)
$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere                  
OpenSSH (v6)               ALLOW       Anywhere (v6)             
```

## Install Tomcat Application Server

### Install Java (for Tomcat)
```bash
$ sudo apt-get update
$ sudo apt-get install default-jdk
```

### Install Tomcat
- Create a `tomcat` group
- Create a `tomcat` user
- Download a Tomcat distribution to `/tmp`
- Extract the distribution to `/opt/tomcat`
- Adjust the permissions of `/opt/tomcat`

See: [https://www.digitalocean.com/community/tutorials/install-tomcat-9-ubuntu-1804](https://www.digitalocean.com/community/tutorials/install-tomcat-9-ubuntu-1804)

```bash
$ sudo groupadd tomcat
$ sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
$ cd /tmp
/tmp$ curl -O http://www-us.apache.org/dist/tomcat/tomcat-8/v8.5.33/bin/apache-tomcat-8.5.33.tar.gz
/tmp$ sudo mkdir /opt/tomcat
/tmp$ sudo tar xzvf apache-tomcat-8*tar.gz -C /opt/tomcat --strip-components=1
/tmp$ cd /opt/tomcat/
/opt/tomcat$ sudo chgrp -R tomcat /opt/tomcat
/opt/tomcat$ sudo chmod -R g+r conf
/opt/tomcat$ sudo chmod g+x conf
/opt/tomcat$ sudo chown  -R tomcat webapps/ work/ temp/ logs
```

### Update Tomcat service
- Get location of JAVA 
- Create tomcat.service file
- Update service JAVA_HOME with JAVA location
- Start Tomcat
- Enable Tomcat service at startup
```bash
$ sudo update-java-alternatives -l
java-1.8.0-openjdk-amd64       1081       /usr/lib/jvm/java-1.8.0-openjdk-amd64
$ sudo nano /etc/systemd/system/tomcat.service
$ sudo systemctl daemon-reload
$ sudo systemctl start tomcat
$ sudo systemctl status tomcat
$ sudo systemctl enable tomcat

```
___Example: tomcat.service___ 
```properties
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking

Environment=JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64/jre
Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid
Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINA_BASE=/opt/tomcat
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'
Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

User=tomcat
Group=tomcat
UMask=0007
RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```


### Configure firewall to allow port 8080 (Tomcat)
```bash
$ sudo ufw allow 8080
Rule added
Rule added (v6)
```

### Configure Tomcat users
``` bash
$ sudo nano /opt/tomcat/webapps/host-manager/META-INF/context.xml
$ sudo nano /opt/tomcat/conf/tomcat-users.xml
$ sudo systemctl restart tomcat
$ sudo systemctl status tomcat
```
_tomcat.users_
```
<tomcat-users . . .>
    <user username="admin" password="password" roles="manager-gui,admin-gui"/>
</tomcat-users>
```

### Allow manager app to be run by remote systems
* Edit context.xml
* Comment out default `allow=ip-address` or add remote ip address
 
```
sudo nano /opt/tomcat/webapps/manager/META-INF/context.xml
```
_context.xml_
```
<Context antiResourceLocking="false" privileged="true" >
  <!--
  <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
  -->
  <Manager sessionAttributeValueClassNameFilter="java\.lang\.(?:Boolean|Integer|Long|Number|String)|org\.apache\.catalina\.filters\.CsrfPreventionFilter\$LruCache(?:\$1)?$
</Context>
```

## Apache Web Server

### Install Apache
```bash
$ sudo apt-get update
$ sudo apt-get install apache2
```

### Setting ServerName
```bash
$ sudo nano /etc/apache2/apache2.conf 
$ sudo apache2ctl configtest
$ sudo systemctl restart apache2
```

### Adjust the firewall to allow web traffic
```bash
$ sudo ufw app list
$ sudo ufw app info "Apache Full"
$ sudo ufw allow in "Apache Full"
```

### Setting ServerName
```bash
$ sudo nano /etc/apache2/apache2.conf 
$ sudo apache2ctl configtest
$ sudo systemctl restart apache2
```

### Install Let\'s Encrypt
```bash
$ sudo add-apt-repository ppa:certbot/certbot
$ sudo apt-get update
$ sudo apt-get install python-certbot-apache
```

### Setup the SSL certificate
```bash
$ sudo certbot --apache -d emxsys.net
$ sudo certbot renew --dry-run
```

### Install Apache module for reverse proxy for Tomcat
See: https://www.digitalocean.com/community/tutorials/how-to-encrypt-tomcat-8-connections-with-apache-or-nginx-on-ubuntu-16-04
```bash
$ sudo apt-get update
$ sudo apt-get install libapache2-mod-jk
$ sudo nano /etc/libapache2-mod-jk/workers.properties 
```
_/etc/libapache2-mod-jk/workers.properties_
```
...
workers.tomcat_home=/opt/tomcat
...
```

### Adjust Apache virtual host to proxy with mod_jk
```bash
$ sudo nano /etc/apache2/sites-available/default-ssl.conf 
$ sudo apache2ctl -S
$ sudo nano /etc/apache2/sites-available/000-default-le-ssl.conf 
$ sudo apache2ctl -S
$ sudo systemctl restart apache2
```

### Adding CORS support: Header set Access-Control-Allow-Origin "*"
```bash
$ sudo nano /etc/apache2/sites-available/000-default-le-ssl.conf 
$ sudo nano /etc/apache2/sites-available/000-default.conf 
$ sudo apache2ctl configtest
```

### Enable Apache modules
```shell
$ sudo a2enmod headers
$ sudo a2enmod proxy
$ sudo a2enmod proxy_http
$ sudo a2enmod proxy_html
$ sudo a2enmod rewrite
$ sudo a2enmod deflate
$ sudo a2enmod proxy_connect
$ sudo a2enmod xml2enc
$ sudo systemctl restart apache2
$ sudo systemctl status apache2
```
### Install PostFix for send only
```shell
sudo apt-get update
sudo apt install mailutils
sudo ufw app list
sudo ufw app info 'Postfix'
sudo ufw app info 'Postfix SMTPS'
sudo ufw app info 'Postfix Submission'
sudo ufw allow 'Postfix Submission'
sudo ufw status
```
#### To reconfigure
```shell
sudo dpkg-reconfigure postfix
```
#### To setup 
```shell
sudo nano /etc/postfix/main.cf
sudo systemctl status postfix
```

### Install LogWatch
```shell
sudo apt-get update
sudo apt-get install logwatch
sudo nano /usr/share/logwatch/default.conf/logwatch.conf 
```
#### Review daily report job
```shell
cat /etc/cron.daily/00logwatch 
```
#### Test
```shell
sudo logwatch --detail med --service all --range "since 24 hours ago for those hours" | less  
```
#### Test email report
```shell
sudo /usr/sbin/logwatch --output mail
```

### Install Fail2Ban
```shell
sudo apt-get update
sudo apt-get install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local 
sudo systemctl restart fail2ban
```
