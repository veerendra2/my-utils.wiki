# My Jenkins Tutorials Notes
Our Setup
```
+------------------+                  +----------------+
|                  |                  |                |
|  Jenkins Server  |<---------------->|  Build Server  |
|                  |                  |                |
+------------------+                  +----------------+

```
### Installation and configuration
#### 1. Installation
```
$ sudo apt update
$ sudo apt install openjdk-8-jdk

$ wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
$ sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

$ sudo apt update
$ sudo apt install jenkins

$ sudo systemctl enable jenkins
$ sudo systemctl start jenkins
```
* _By default jenkins listens TCP port number `8080`, make changes in firewall to allow the port._

#### 2. Configuration

By all the process run by Jenkins is `jenkins` user in system which is `/bin/false` i.e doesn't have `shell` and not a `sudoer`. 
  
* Enable shell for `jenkins`.
```
# vi /etc/passwd
..
jenkins:x:111:113:Jenkins,,,:/var/lib/jenkins:/bin/bash
...
```
* Create Password for `jenkins` system user
```
# passwd jenkins
```
* Generate `ssh-keys` and copy to `localhost`
```
$ su - jenkins
$ ssh-keygen
$ ssh-copy-id jenkins@localhost
```
* Make `jenkins` user `sudoer` and password less prompt(Optional)
```
# echo "jenkins ALL=(ALL) NOPASSWD:ALL" | tee -a /etc/sudoers.d/jenkins
# chmod 0440 /etc/sudoers.d/jenkins
```
* Added `jenkins` user [on **build server**]
```
# adduser jenkins
# passwd jenkins 
```
* Make `jenkins` user `sudoer` and password less prompt(Optional) [on **build server**]
```
# echo "jenkins ALL=(ALL) NOPASSWD:ALL" | tee -a /etc/sudoers.d/jenkins
# chmod 0440 /etc/sudoers.d/jenkins
```
Copy ssh keys on both server
```
# On Jenkins Server
$ ssh-copy-id jenkins@hydrogen
# On Build Server
$ ssh-copy-id jenkins@lithium
```
