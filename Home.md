Welcome to the springboot-java-poject wiki!
Installing and changing the port for Jenkins

cd /etc/default
nano jenkins

# port for HTTP connector (default 8080; disable with -1)
HTTP_PORT=8080

save and close the file

navigate to

cd /usr/lib/systemd/system/
nano jenkins.service

search for "Environment="JENKINS_PORT=8080" and change the port number to the desired one. 