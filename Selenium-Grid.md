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

Full documentation for Selenium Grid can be found [here](https://github.com/SeleniumHQ/selenium)

As vanila flavor Selenium Grid is based on two, not to much complicated, ingredients:
1. Selenium Hub  - as a one machine, accepts connections to grid from test cases executors. Moreover it plays managerial role in connection to/from Selenium Nodes
2. Selenium Node - from one to many machines, where on each machine is installed browser used during test case execution. 


 

  


# How to setup

# Hot to use it with **E2E Allure Test Frameworks**





![](images/seleniumgrid/Slide6.PNG)