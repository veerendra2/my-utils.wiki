# JDK Installation and path setting
* Get JDK from java https://jdk.java.net/13/
```
$ sudo mv jdk-13 /opt/
$ sudo tee /etc/profile.d/jdk13.sh <<EOF
export JAVA_HOME=/opt/jdk-13
export PATH=\$PATH:\$JAVA_HOME/bin
EOF
$ source /etc/profile.d/jdk13.sh
$ echo $JAVA_HOME
$ echo $PATH
$ java –version
```
# Gradle Version Upgrade
```
$gradle wrapper
$ ./gradlew wrapper --gradle-version 4.9
```