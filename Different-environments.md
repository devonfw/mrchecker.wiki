# System under test environments

![](images/allure/36.png)

* *Quality assurance* or *QA* is a way of preventing mistakes or defects in manufactured products and avoiding problems when delivering solutions or services to customers; which ISO 9000 defines as "part of quality management focused on providing confidence that quality requirements will be fulfilled".

* *System integration testing* or *SIT* is a high-level software testing process in which testers verify that all related systems maintain data integrity and can operate in coordination with other systems in the same environment. The testing process ensures that all sub-components are integrated successfully to provide expected results.

* *Development* or *Dev* testing is performed by the software developer or engineer during the construction phase of the software development life-cycle. Rather than replace traditional QA focuses, it augments it. Development testing aims to eliminate construction errors before code is promoted to QA; this strategy is intended to increase the quality of the resulting software as well as the efficiency of the overall development and QA process. 

* *Prod* If the customer accepts the product, it is deployed to a *production* environment, making it available to all users of the system.

![](images/allure/51.png)

# How to use system environment

# How to create / update system environment

# Run test case with system environment

To run test case with system environment, please use:
* *-Denv=\<NameOfEnvironment\>*
* *\<NameOfEnvironment\>* is taken as column name from file *allure-app-under-test\src\test\resources\enviroments\environments.csv* 


*Command Line*

> mvn test site -Dtest=RegistryPageTest -Denv=DEV

*Eclpise*


