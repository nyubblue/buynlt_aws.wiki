💯 
sudo yum install java-1.8.0

💯 
1. Go to Home of Tomcat, then choose a version
2. click copy links with file .tar.gz
3. at ssh console AWS enter:

sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.60/bin/apache-tomcat-9.0.60.tar.gz 

4.  sudo tar xvf apache-tomcat-9.0.60.tar.gz -C /usr/share

5. Create a shorter name and will create a symbolic link

sudo ln -s /usr/share/

6. add group to tomcat

sudo groupadd --system tomcat

7. create group

sudo useradd -d /usr/share/tomcat9 -r -s /bin/false -g tomcat tomcat

8. add user to group : 

sudo chown -R tomcat:tomcat /usr/share/tomcat9


