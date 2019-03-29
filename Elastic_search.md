
## URls
https://www.liquidweb.com/kb/how-to-install-oracle-java-8-in-ubuntu-16-04/  <br>
https://medium.freecodecamp.org/elasticsearch-with-django-the-easy-way-909375bc16cb
https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-ubuntu-16-04

### Java installation
sudo add-apt-repository ppa:webupd8team/java <br>
sudo apt-get update <br>
sudo apt-get install oracle-java8-installer  <br>

### Set Java Home Environment
#### hit these command
update-alternatives --config java <br>
You will get two paths. Copy the highlighted path from the second row. <br>
#### Open file
vim /etc/environment
#### Set Java Path
JAVA_HOME="{{ path from the second row }}"  for ex: JAVA_HOME="/usr/lib/jvm/java-8-oracle/jre/bin/java"
#### Save the file by hitting ESC button and type :wq to execute the command below to recognize the changes to the file
source /etc/environment
#### You should now see the path of installation when using the $Java_Home variable
echo $JAVA_HOME

### Install Elastic search locally
wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/deb/elasticsearch/2.3.1/elasticsearch-2.3.1.deb  <br>
sudo dpkg -i elasticsearch-2.3.1.deb <br>
sudo systemctl enable elasticsearch.service
