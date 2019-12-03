**OS** - Redhat linux

**Reference** 

https://github.com/ValaxyTech/DevOpsDemos/blob/master/Jenkins/Installation.MD

https://github.com/ValaxyTech/DevOpsDemos/blob/master/Jenkins/maven_install.MD


--------------------------------------------------------------------------------------------

**Steps:**

yum install java-1.8* wget unzip -y

java -version

wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo

rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key

cd /opt

wget  http://apachemirror.wuchna.com/maven/maven-3/3.6.2/binaries/apache-maven-3.6.2-bin.zip

unzip apache-maven-3.6.2-bin.zip

mv apache-maven-3.6.2-bin /opt/maven

vi /root/.bash_profile

echo $PATH

yum install jenkins git -y

service jenkins start

service jenkins status

cat /var/lib/jenkins/secrets/initialAdminPassword


 Manage Jenkins > Global Tool Configuration > JDK and maven
 

 Manage Jenkins > Jenkins Plugins > available > Maven Invoker and Maven integration
 

 Manage Jenkins > Jenkins Plugins > available > github and ssh


-------------------------------------------------------------------------------------------

bash_profile

# .bash_profile

# Get the aliases and functions

if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

# User specific environment and startup programs

JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.232.b09-2.el8_1.x86_64/bin/javac

M2_HOME=/opt/maven/

M2=$M2_HOME/bin

PATH=$PATH:$JAVA_HOME:$HOME/bin:$M2_HOME:$M2

export PATH







