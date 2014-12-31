This section contains all the scripts to fix the problems when install hadoop, Java JDK,etc

# Setup Password Less SSH Login
```sh
#!/bin/sh
ssh-keygen
cat ~/.ssh/id_rsa.pub | ssh root@beta0 'cat >> ~/.ssh/authorized_keys'
```
# Fix bad ownership of .ssh
```sh
#!/bin/sh
ssh ritchie@beta0
cd /home/ritchie
chmod go-w ~/
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

# Install Java JDK
```sh
#!/bin/sh

clear
javaLink="http://download.oracle.com/otn-pub/java/jdk/7u72-b14/jdk-7u72-linux-x64.tar.gz"
javaTar="jdk-7u72-linux-x64.tar.gz"
javaFolder="jdk1.7.0_72"
yum install wget
cd /opt/
wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "$javaLink"
tar xzf $javaTar

cd /opt/$javaFoler/

alternatives --install /usr/bin/java java /opt/$javaFolder/bin/java 2
alternatives --config java
alternatives --install /usr/bin/jar jar /opt/$javaFoler/bin/jar 2
alternatives --install /usr/bin/javac javac /opt/$javaFoler/bin/javac 2
alternatives --set jar /opt/$javaFoler/bin/jar
alternatives --set javac /opt/$javaFoler/bin/javac 
```

# Configure JAVA_HOME
```sh
#!/bin/sh
export JAVA_HOME=/opt/jdk1.7.0_72
export JRE_HOME=/opt/jdk1.7.0_72/jre
export PATH=$PATH:/opt/jdk1.7.0_72/bin:/opt/jdk1.7.0_72/jre/bin
```
# Enable swap on nodes
```sh
#!/bin/sh
free
cd /var
touch swap.img
chmod 600 swap.img
dd if=/dev/zero of=/var/swap.img bs=1024k count=1000
mkswap /var/swap.img
swapon /var/swap.img
free
```
# Disable iptables
```sh
#!/bin/sh
/etc/init.d/iptables save
/etc/init.d/iptables stop
chkconfig iptables off
```

# Disable thp
```sh
ssh root@beta0 'echo never > /sys/kernel/mm/redhat_transparent_hugepage/enabled'
```

# Install Ambari
```sh
#!/bin/sh
cd /etc/yum.repos.d/
wget http://public-repo-1.hortonworks.com/ambari/centos6/1.x/updates/1.7.0/ambari.repo
yum install ambari-server
ambari-server setup
ambari-server start
```
