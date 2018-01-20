Content:
* [How do we see DevOps](https://github.com/devonfw/devonfw-testing/wiki/DevOps-module#how-do-we-see-devops)
* [QA team goal](https://github.com/devonfw/devonfw-testing/wiki/DevOps-module#qa-team-goal)
* [Well rounded test case production process](https://github.com/devonfw/devonfw-testing/wiki/DevOps-module#well-rounded-test-case-production-process)
* [Continuous Integration (CI) and Continuous Delivery (CD)](https://github.com/devonfw/devonfw-testing/wiki/DevOps-module#continuous-integration-ci-and-continuous-delivery-cd)
* [What will you receive in this DevOps module](https://github.com/devonfw/devonfw-testing/wiki/DevOps-module#what-will-you-receive-in-this-devops-module)
* [What will you gain with our DevOps module](https://github.com/devonfw/devonfw-testing/wiki/DevOps-module#what-will-you-gain-with-our-devops-module)
* [How to build this DevOps module](https://github.com/devonfw/devonfw-testing/wiki/DevOps-module#how-to-build-this-devops-module)

***
# How do we see DevOps

DevOps it is mix of three key components in technical project: 
* people skills and mid set
* processes 
* tools 

In **E2E Allure Test Framework** we would like to address majority of this components. 

# QA team goal

As a QA engineers we always take care a lot of about product code quality.

Therefore we also have to understand, **test case it is also a code which must be validated** against quality gates. 
As a result, we must **test our developed test case** just as it is done during standard Software Delivery Life Cycle.  

# Well rounded test case production process

* How we define top notch test cases develop process in **E2E Allure Test Framework**
![TC_develop_process](images/devops/TC_develop_process.png)

# Continuous Integration (CI) and Continuous Delivery (CD)
 
* [Continuous Integration (CI)](continuous-integration) - procedure where quality gates validate test case creation process  
* [Continuous Delivery (CD)](continuous-delivery) - procedure where we include as smoke/regression/security created test cases, validated against CI
 
![Continuous Integration and Continuous Delivery](images/ci-cd.png)

# What will you receive in this DevOps module 

![](images/devops/DevOps_infrastructure.png)

# What will you gain with our DevOps module 

The CI procedure has been divided into transparent modules. This solution makes configuration and maintenance very easy because you can manage versions and customize the configuration independently for each module. A separate security module ensures protection of your credentials and assigned access roles regardless of changes in other modules.

![](images/devops/Superior_CI_ingredients.png)

Your CI process will be matched to the current project. You can easily go back to the previous configuration, test a new one or move a selected one to other projects.

![](images/devops/Setup_your_own_proven_CI.png)

DevOps module supports delivery model in which executors are made available to the user as needed. It has advantages such as:
* Save computing resources
* Eliminate guessing on your infrastructure capacity needs
* Stop spending time on running and maintaining additional executors

![](images/devops/Traditional_jenkins_infrastructure.png)
![](images/devops/On_demand_jenkins_infrastructure.png)

# Summary

<img src="https://raw.githubusercontent.com/wiki/devonfw/devonfw-testing/images/devops/Devops_module_benefits.PNG" width="342" height="352">

# How to build this DevOps module

**Prerequisites**
* 64-bit Linux operating server system (recommended: Ubuntu 14.04 LTS server - [Download](http://releases.ubuntu.com/14.04/ubuntu-14.04.5-server-amd64.iso)) 
* Non-root user with sudo privileges (the default user created during the operating system installation process) 
* Docker - open source software platform to create, deploy and manage virtualized application containers on a common operating system (OS), with an ecosystem of allied tools.

**Install docker service and create users**

Docker service installation:
```
$  curl -fsSL get.docker.com -o get-docker.sh

$  sh get-docker.sh
```

Create special system users:
```
$  sudo useradd -M jenkins

$  sudo usermod -L jenkins

$  sudo usermod -a -G docker jenkins
```

**Running module**

Copy source code to chosen working directory, open JenkinsDockerCompose catalog and print the path by `pwd` command:

```
$ pwd
/home/lstefan/repo/jenkinsdockercompose/
```
 
Let's edit a configuration file `create_and_run.sh`. You can use default system text editors such as "nano" or "vi":

```
$ nano create_and_run.sh
```

Replace variable value in the second line  with the path previously displayed:

```
1  echo "Set global variables"
2  REPO_HOME=/home/lstefan/repo/jenkinsdockercompose/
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

Image Jenkins page image

# Exploring Docker options

Let's expose some of the most important commands that are needed when working with our DevOps module based on the Docker platform. Each command given below should be preceded by a `sudo` call by default. If you don’t want to use sudo command create a Unix group called docker and add user to it.

```
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
```

Build an image from a Dockerfile:
```
# docker build [OPTIONS] PATH | URL | -
# 
# Options:
#  --tag , -t : Name and optionally a tag in the ‘name:tag’ format

$ docker build -t vc_jenkins_jobs .
```

Container start:
```
# docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]
#
# Options:
# -d : To start a container in detached mode (background)
# -it : interactive terminal
# --name : assign a container name
# --rm : clean up
# --volumes-from="": Mount all volumes from the given container(s)
# -p : explicitly map a single port or range of ports
# --volume : storage associated with the image

$ docker run -d --name vc_jenkins_jobs vc_jenkins_jobs
```

Remove one or more containers:
```
# docker rm [OPTIONS] CONTAINER
#
# Options:
# --force , -f : Force the removal of a running container

$ docker rm -f jenkins
```

List containers:
```
# docker ps [OPTIONS]
# --all, -a : Show all containers (default shows just running)

$ docker ps
```

Pull an image or a repository from a registry:
```
# docker pull [OPTIONS] NAME[:TAG|@DIGEST]

$ docker pull jenkins/jenkins:2.73.1
```

Push the image or a repository to a registry.
Pushing new image takes place in two steps. First save image by adding container ID to commit command and next use push:
```
# docker push [OPTIONS] NAME[:TAG]

$ docker ps
  # copy container ID from the result
$ docker commit b46778v943fh vc_jenkins_mng:project_x
$ docker push vc_jenkins_mng:project_x
```

Return information on Docker object:
```
# docker inspect [OPTIONS] NAME|ID [NAME|ID...]
#
# Options:
# --format , -f : output format

$ docker inspect -f '{{ .Mounts }}' vc_jenkins_mng
```

List images:
```
# docker images [OPTIONS] [REPOSITORY[:TAG]]
#
# Options:
--all , -a : show all images with intermediate images

$ docker images
$ docker images jenkins
```

Remove one or more images:
```
# docker rmi [OPTIONS] IMAGE [IMAGE...]
#
# Options:
#   --force , -f : Force removal of the image

$ docker rmi jenkins/jenkins:latest
```

**Other commands:**

Remove dangling images
```
$ docker rmi $(docker images -f dangling=true -q) 
```
Remove all images
```
$ docker rmi $(docker images -a -q) 
```
Removing images according to a pattern
```
$ docker images | grep "pattern" | awk '{print $2}' | xargs docker rm 
```
Remove all exited containers
```
$ docker rm $(docker ps -a -f status=exited -q) 
```
Remove containers according to a pattern
```
$ docker ps -a | grep "pattern" | awk '{print $1}' | xargs docker rmi 
```
Remove dangling volumes
```
$ docker volume rm $(docker volume ls -f dangling=true -q) 
```

# Maintaining

1. Executors managment: Click "Build Executor Status" button on the left side. Next click gearwheel icon for master machine. You can see three parameters responsible for
* checking amount of executors
* executors labels
* nodes resources managment

proposition of new sub-points: 
* docker tools (windows) - to prerequisites
* running example jobs
* how to change user in security module
* how to change jobs in jobs module
* how to edit default list of plugins
* how to added next psychical machines

