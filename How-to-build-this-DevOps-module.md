**Prerequisites**
* 64-bit Linux operating server system (recommended: Ubuntu 14.04 LTS server - [Download](http://releases.ubuntu.com/14.04/ubuntu-14.04.5-server-amd64.iso)) 
* Non-root user with sudo privileges (the default user created during the operating system installation process) 
* Docker - open source software platform to create, deploy and manage virtualized application containers on a common operating system (OS), with an ecosystem of allied tools.
* git - version control system software to clone module code

**Install docker service, git and create users**

Docker service installation:
```
$  curl -fsSL get.docker.com -o get-docker.sh

$  sh get-docker.sh
```

Git installation:
```
$  sudo apt-get install git
```

Create special system users:
```
$  sudo useradd -M jenkins

$  sudo usermod -L jenkins

$  sudo usermod -a -G docker jenkins
```
Clone the repository:

Check Your current directory, create a new for DevOps module in /home/<YourUserName>. Open it and enter git clone command  
```
$  pwd
   /home/<YourUserName>/
$  mkdir dev_ops_module
$  cd dev_ops_module
$  pwd
   /home/<YourUserName>/dev_ops_module
$  git clone <repository_link>
```


**Running module**

open JenkinsDockerCompose directory and print the path by `pwd` command:

```
$ pwd
/home/<YourUserName>/dev_ops_module
$ cd jenkinsdockercompose
$ pwd
/home/<YourUserName>/dev_ops_module/jenkinsdockercompose/
```
 
Let's edit a configuration file `create_and_run.sh`. You can use default system text editors such as "nano" or "vi":

```
$ nano create_and_run.sh
```

Replace variable value in the second line with the path previously displayed: `/home/<YourUserName>/dev_ops_module/jenkinsdockercompose/`

```
1  echo "Set global variables"
2  REPO_HOME=/home/<DefaultUserName>/dev_ops_module/jenkinsdockercompose/
```

Finish editing this file: Nano: `Ctrl + X` and `Y` Vi: `Esc + wq` and run the script:
```
$ sudo ./create_and_run.sh
```

Please wait until the end of the building process. It can take a few minutes. What happened there?
1. setting global variables
2. removing older docker images (if they exist)
3. Building jenkins_home_security image
4. Building jenkins_home_jobs image
5. Building jenkins_home_mng image
6. Start Jenkins

Run web browser with address `http://<server-ip-address>:8080`. If the configuration is correct, the Jenkins main page will be displayed.

![](images/devops/Jenkins_main_page.png)
