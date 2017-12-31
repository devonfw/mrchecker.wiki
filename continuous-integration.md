# Continuous Integration

As a QA engineers we always take care a lot of about product code quality.

Therefore we also have to understand, **test case it is also a code witch must validated** against quality gates. 
As a result we must **test our developed test case** just as it is done during standard Software Delivery Life Cycle.  


* How we define top notch test cases develop process in **E2E Allure Test Framework**
![TC_develop_process](images/devops/TC_develop_process.png)


* Embrace quality with Continuous Integration while we produce test case
![Continuous Integration](images/devops/Standard_CI.png)




## Overview

There are two ways to set up your Continuous Integration environment:

1.  Create a Jenkins instance from scratch (e.g. by using the Jenkins Docker image)

Using a clean Jenkins instance requires the installation of additional plugins. The plugins required and their versions can be found on https://github.com/devonfw/devonfw-testing/wiki/jenkins-plugins[this page].

2. Use thre pre-configured custom Docker image provided by us

No more additional configurations is required (but optional) using this custom Docker image. Additionally, this Jenkins setup allows to be dynamically scaled across multiple machines and even the cloud (AWS, Azure, Google Cloud etc.).

## Jenkins Overview

Jenkins is an Open Source Continuous Integration Tool. It allows the user to create automated build jobs which will run remotely on so called _Jenkins Slaves_. A build job can be triggered by several events, for example on new pull request on specified repositories or timed (e.g. at midnight).

### Jenkins Configuration

Tests created by using the testing framework can be easily implemented on a Jenkins instance. The following chapter will describe such a job configuration. If you're running your own Jenkins instance you may have to install additional plugins listed on the page https://github.com/devonfw/devonfw-testing/wiki/jenkins-plugins[Jenkins Plugins] for a trouble-free integration of your tests.

1. Initial Configuration

The test job is configured as a so-called _parametrized_ job. This means, after starting the job, parameters can be specified, which will then be used in the build process. In this case, _branch_ and _testname_ will be expected when starting the job. These parameters specify which branch in the code repository should be checked out (possibly feature branch) and the name of the test, that should be executed.

![Parameterized Jenkins Job](images/jenkins-parameterized.png)

1. Build Process Configuration

* The first step inside the build process configuration is to get the author of the commit that was made. The mail will be extracted and gets stored in a file called _build.properties_. This way, the author can be notified if the build fails.

![Extracting author information](images/jenkins-build-1.png)

* Next up, Maven will be used to check if the code can be compiled, without running any tests.

![Testing if code can be compiled](images/jenkins-build-2.png)

* After making sure that the code can be compiled, the actual tests will be executed.

![Starting the actual tests](images/jenkins-build-3.png)

* Finally, reports will be generated.

![Generating reports](images/jenkins-build-4.png)

1. Post Build Configuration

* At first, the results will be imported to the Allure System.

![Reporting test results to Allure](images/jenkins-post-1.png)

* JUnit test results will be reported as well. Using this step, the test result trend graph will be displayed on the Jenkins job overview.

![Reporting JUnit test reports](images/jenkins-post-2.png)

* Finally, an E-Mail will be sent to the previously extracted author of the commit.

![Sending mail on failure](images/jenkins-post-3.png)

### Allure Reports

Allure is a tool designed for test reports. In our case, we'll use the Allure Jenkins plugin. When integrating Allure in the Jenkins job configuration, we'll have direct access to the build's test report.

![Jenkins Job Overview](images/jenkins-job-overview.PNG)

There are several ways to access the Allure Test Reports:

. Using the "Allure Report" button on the left navigation bar or center of the general job overview
. Using the "Allure Report" button on theleft navigation bar or center of a specific build overview

Afterwards you'll be greeted with either the general Allure Dashboard (showing the newest build) or the Allure Dashboard for a specific (older) build.

![Allure Dashboard](images/allure-dashboard.PNG)

The Dashboard provides a graphical overview on how many test cases were successful, failed or are broken.

. *Passed* means, that the test case was executed successfully.
. *Broken* means, that there were mistakes inside of the test method or test class. As tests are being treated as code, broken code has to be expected, resulting in occasionally _broken_ test results.
. *Failed* means that an assertion failed.

#### Defects

The defects tab lists out all the defects that occurred, including a description. Clicking on a list item displays the test case which resulted in an error. Again, clicking on the test case allows the user to have a look at the test case steps, as well as Log files or Screenshots of the failure.

![Allure Defects Page](images/allure-defects.PNG)

#### Graph

The graph page includes a pie chart of all tests, showing their result status (failed, passed, etc.). Another graph allows insight into the time elapsed during the tests. This is a very useful information to find and eliminate possible bottlenecks in test implementations.

![Allure Graphs Page](images/allure-graphs.PNG)


## Using the Pre-Configured Custom Docker Image

If you are starting a new Jenkins instance for your tests, we'd suggest to use the pre-configured Docker image. This image already contains all configurations and additional features.

The configurations that are made are e.g. Plugins and Pre-Installed job setup samples. This way, you don't have to set up the entire CI-Environment from ground up.

The additional features from this docker image allow the dynamic creation and deletion of Jenkins slaves, by creating Docker containers. Also, Cloud Solutions can be implemented to allow wide-spread load balancing.
