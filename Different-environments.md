Content:
* [System under test environments](https://github.com/devonfw/devonfw-testing/wiki/Different-environments#system-under-test-environments)
* [How to use system environment](https://github.com/devonfw/devonfw-testing/wiki/Different-environments#how-to-use-system-environment)
* [How to create / update system environment](https://github.com/devonfw/devonfw-testing/wiki/Different-environments#how-to-create--update-system-environment)
    * [External file with variable values](https://github.com/devonfw/devonfw-testing/wiki/Different-environments#external-file-with-variable-values)
    * [Bridge between external file nad Page class](https://github.com/devonfw/devonfw-testing/wiki/Different-environments#bridge-between-external-file-nad-page-class)
* [Run test case with system environment](https://github.com/devonfw/devonfw-testing/wiki/Different-environments#run-test-case-with-system-environment)
    * [Command Line](https://github.com/devonfw/devonfw-testing/wiki/Different-environments#command-line)
    * [Eclipse](https://github.com/devonfw/devonfw-testing/wiki/Different-environments#eclipse)


***



# System under test environments

![](images/allure/36.png)

* *Quality assurance* or *QA* is a way of preventing mistakes or defects in manufactured products and avoiding problems when delivering solutions or services to customers; which ISO 9000 defines as "part of quality management focused on providing confidence that quality requirements will be fulfilled".

* *System integration testing* or *SIT* is a high-level software testing process in which testers verify that all related systems maintain data integrity and can operate in coordination with other systems in the same environment. The testing process ensures that all sub-components are integrated successfully to provide expected results.

* *Development* or *Dev* testing is performed by the software developer or engineer during the construction phase of the software development life-cycle. Rather than replace traditional QA focuses, it augments it. Development testing aims to eliminate construction errors before code is promoted to QA; this strategy is intended to increase the quality of the resulting software as well as the efficiency of the overall development and QA process. 

* *Prod* If the customer accepts the product, it is deployed to a *production* environment, making it available to all users of the system.

![](images/allure/51.png)

# How to use system environment

In Page classes, when you load / start web, it is uncommon to save fixed main url.  

Value flexibility is a must, when your web application under test, have different main url, dependence on environmnent (DEV, QA, SIT, ..., PROD) 

Instead of *hard coded* main url variable, you build your Page classe with dynamic variable. 

Example of dynamic variable *GetEnvironmentParam.WWW_FONT_URL*
![](images/environment/Env_PageClass.PNG)

# How to create / update system environment

## External file with variable values 

Dynamic variable values are stored under path *allure-app-under-test\src\resources\enviroments\environments.csv*. 

**NOTE:** As environments.csv is Comma-separated file, please be aware of any edition and then save it under Excel. 

![](images/environment/Env_fileCSV.PNG)

## Bridge between external file nad Page class

To map values from external file with Page class you ought to use class *GetEnvironmentParam*

Therefore when you add new variable (row) in *environments.csv* you might need to add this variable to *GetEnvironmentParam*. 

![](images/environment/Env_GetParam.PNG)







# Run test case with system environment

To run test case with system environment, please use:
* *-Denv=\<NameOfEnvironment\>*
* *\<NameOfEnvironment\>* is taken as column name from file *allure-app-under-test\src\test\resources\enviroments\environments.csv* 


## Command Line

> mvn test site -Dtest=RegistryPageTest -Denv=DEV

## Eclipse

![](images/EclipseMaven_start.png)
![](images/environment/EclipseMaven_Environment.png)

