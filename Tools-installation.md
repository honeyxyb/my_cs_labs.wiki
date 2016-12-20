Tools installation.
1. sudo yum install git
2. sudo yum gcc gcc-c++
3. yum search java|grep -i --color JDK
4. yum install java-1.8.0-openjdk-devel
5. http://www.scala-sbt.org/
6. install sbt 
curl https://bintray.com/sbt/rpm/rpm | sudo tee /etc/yum.repos.d/bintray-sbt-rpm.repo
sudo yum install sbt

Some other notes:
1. remove sbt
yum -y remove sbt
2. Clone by using git
git clone https://github.com/ucb-bar/?.git

