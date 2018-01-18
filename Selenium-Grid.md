Content:
* [What it is Selenium Grid](https://github.com/devonfw/devonfw-testing/wiki/Selenium-Grid#what-it-is-selenium-grid)
* [Selenium Grid structure](https://github.com/devonfw/devonfw-testing/wiki/Selenium-Grid#selenium-grid-structure)
* [How to setup](https://github.com/devonfw/devonfw-testing/wiki/Selenium-Grid#how-to-setup)
* [How to use it with E2E Allure Test Frameworks](https://github.com/devonfw/devonfw-testing/wiki/Selenium-Grid#how-to-use-it-with-e2e-allure-test-frameworks)


# What it is Selenium Grid
![](images/seleniumgrid/Slide2.PNG)  

Allows to run web/mobile browsers test cases to full fill bedrock factors, such as: 
* independence infrastructure , similar to end users
* scalable infrastructure (~50 simultaneous sessions at once)
* huge variety of web browsers (from mobile to desktop)
* Continuous Integration and Continuous Delivery process
* support multi type programming languages  (java, javascript, python, ...) 


In daily base test case execution/develop test automation engineer uses his local environments. 
However created browser test case must be able to run on any other infrastructure. Therefore Selenium Grid allows us this portability.     

# Selenium Grid structure

![](images/seleniumgrid/Slide7.PNG) 

Full documentation for Selenium Grid can be found [here](https://github.com/SeleniumHQ/selenium) and [here](http://docs.seleniumhq.org/docs/07_selenium_grid.jsp)

As vanila flavor Selenium Grid is based on two, not to much complicated, ingredients:
1. Selenium Hub  - as a one machine, accepts connections to grid from test cases executors. Moreover it plays managerial role in connection to/from Selenium Nodes
2. Selenium Node - from one to many machines, where on each machine is installed browser used during test case execution. 


 

  


# How to setup

There are two solution: 
* Classic, static solution - [link](http://docs.seleniumhq.org/docs/07_selenium_grid.jsp#installation)
* Cloud, scalable solution - [link](https://bitbucket.org/lukasz_stefaniszyn/seleniumgriddockercompose/overview)

Pros and cons of both solutions: 

![](images/seleniumgrid/Slide6.PNG)


# How to use it with **E2E Allure Test Frameworks**

Run this command either in Eclipse or in Jenkins. 

`mvn test -Dtest=com.capgemini.ntc.selenium.tests.samples.resolutions.ResolutionTest -DseleniumGrid="http://10.40.232.61:4444/wd/hub" -Dos=LINUX -Dbrowser=chrome`

As a result of this command: 
+ *-Dtest=com.capgemini.ntc.selenium.features.samples.resolutions.ResolutionTest* - name of test case to execute
+ *-DseleniumGrid="http://10.40.232.61:4444/wd/hub"*   -  IP address of Selenium Hub 
+ *-Dos=LINUX* - what operating system must taken during test case execution 
+ *-Dbrowser=chrome* - what type of browser will be used during test case execution

![](images/seleniumgrid/SeleniumGrid_Example.png)



