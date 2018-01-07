sudo yum install git

sudo yum install gcc-c++

yum search java|grep -i --color JDK

yum install java-1.8.0-openjdk-devel


dtc:
Download dtc-1.4.0-1.el6.i686.rpm
for CentOS 6 from EPEL i386 repository.
Install Howto

    Download the latest epel-release rpm from

    http://dl.fedoraproject.org/pub/epel/6/i386/

    Install epel-release rpm:

    # rpm -Uvh epel-release*rpm

    Install dtc rpm package:

    # yum install dtc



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


Command for Ubuntu(L)

dtc:
sudo apt-get install device-tree-compiler



