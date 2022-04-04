💯 
sudo yum install java-1.8.0

💯 
1. Go to Home of Tomcat, then choose a version
2. click copy links with file .tar.gz
3. at ssh console AWS enter:

sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.60/bin/apache-tomcat-9.0.60.tar.gz 

4.  sudo tar xvf apache-tomcat-9.0.60.tar.gz -C /usr/share

check : ls -lrt /user/share    
-> check apache-tomcat-9.0.60 to using for step 5

5. Create a shorter name and will create a symbolic link

sudo ln -s /usr/share/apache-tomcat-9.0.60 /usr/share/tomcat9

6. create group to tomcat

sudo groupadd --system tomcat

7. create user

sudo useradd -d /usr/share/tomcat9 -r -s /bin/false -g tomcat tomcat

8. set permission : 

sudo chown -R tomcat:tomcat /usr/share/tomcat9

9. create file .service

sudo vi /etc/systemd/system/tomcat9.service

----- content -----------

[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment=JAVA_HOME=/usr/lib/jvm/jre
Environment='JAVA_OPTS=-Djava.awt.headless=true'
Environment=CATALINA_PID=/usr/share/tomcat9/temp/tomcat.pid
Environment=CATALINA_HOME=/usr/share/tomcat9
Environment=CATALINA_BASE=/usr/share/tomcat9
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'

ExecStart=/usr/share/tomcat9/bin/startup.sh start
ExecStop=/usr/share/tomcat9/bin/shutdown.sh stop

[Install]
WantedBy=multi-user.target


----- content -----------


sudo systemctl daemon-reload
sudo systemctl enable tomcat9.service
sudo systemctl start tomcat9
sudo systemctl stop tomcat9

check status :
sudo systemctl status tomcat












NOTE


[Unit]
Description=Tomcat Server
After=syslog.target network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment=JAVA_HOME=/usr/lib/jvm/jre
Environment='JAVA_OPTS=-Djava.awt.headless=true'
Environment=CATALINA_HOME=/usr/share/tomcat9
Environment=CATALINA_BASE=/usr/share/tomcat9
Environment=CATALINA_PID=/usr/share/tomcat9/temp/tomcat.pid
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M'
ExecStart=/usr/share/tomcat9/bin/catalina.sh start
ExecStop=/usr/share/tomcat9/bin/catalina.sh stop

[Install]
WantedBy=multi-user.target
![MicrosoftTeams-image (1)](https://user-images.githubusercontent.com/43179688/161570684-4d3bd48c-b53b-4f1a-9518-9f101ad8d06f.png)
