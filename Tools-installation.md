sudo yum install git

sudo yum install gcc-c++

yum search java|grep -i --color JDK

yum install java-1.8.0-openjdk-devel

http://www.scala-sbt.org/

Scala rpm

http://downloads.lightbend.com/scala/2.11.8/scala-2.11.8.rpm
rpm -ivh scala-2.11.8.rpm

install sbt 

curl https://bintray.com/sbt/rpm/rpm | sudo tee /etc/yum.repos.d/bintray-sbt-rpm.repo
sudo yum install sbt

Some other notes:
yum install tree

remove sbt
 yum -y remove sbt

Clone by using git
 git clone https://github.com/ucb-bar/?.git

