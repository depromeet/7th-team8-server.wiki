batch 서버 설치
### JDK 11 설치
```
sudo yum -y install java-11-openjdk java-11-openjdk-devel
```
```
cat > java11.sh <<EOF
export JAVA_HOME=$(dirname $(dirname $(readlink $(readlink $(which javac)))))
export PATH=\$PATH:\$JAVA_HOME/bin
EOF
```
```
source java11.sh
```

### Jenkins 설치
```
sudo yum install wget -y
```

```
sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat-stable/jenkins.repo
sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
sudo yum install jenkins
```
```
sudo firewall-cmd --permanent --zone=public --add-port=9090/tcp
sudo firewall-cmd --reload
```
https://pliss.tistory.com/139

```
sudo service jenkins start
sudo service jenkins stop
sudo service jenkins restart
sudo systemctl enable jenkins
```

```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```