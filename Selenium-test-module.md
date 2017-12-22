# What it's Allure E2E Selenium test module 
![](documentation/E2E_Test_Framework_for_DevOps_Smart_Automation_ver2/Slide14.PNG)

# Selenium structure
* [What it's Selenium](https://github.com/devonfw/devonfw-testing/wiki/what-is-selenium) 
* **TO FINISH** [What it's WebDriver](https://github.com/devonfw/devonfw-testing/wiki/What-it's-WebDriver) 
* [What it's Page Object Model/Pattern](https://github.com/devonfw/devonfw-testing/wiki/What-it's-Page-Object-Model)
* **TO FINISH** [List of web elements ( Button,  Dropdown,  checkbox, Alert popup, and so on…. )](https://github.com/devonfw/devonfw-testing/wiki/web-elements-list) 


# Framework features

* **DONE** [Construction of Page class](https://github.com/devonfw/devonfw-testing/wiki/framework-page-class) 
    * Every Page class must extends BasePage
    * What for is isLoaded(), load(), pageTitle()
    * How to create selector variable - `private static final By  ButtonOkSelector = By.Css(….)`
    * How to prepare everlasting selector - [documentation](https://github.com/devonfw/devonfw-testing/wiki/documentation/cssSelector.docx) 
    * Method/action naming convention  - [documentation](https://github.com/devonfw/devonfw-testing/wiki/Method-naming-convention)   
    * Why we should use  findDynamicElement() and findElementQuetly()  instead of classic selenium findElement()
    * List of well-rounded groups of user friendly actions.  (ElementButton,  ElementCheckbox, ElementInput,  and so on)
    * Verification points of well-defined Page classes and Test classes - [documentation](https://github.com/devonfw/devonfw-testing/blob/master/allure-app-under-test/CONTRIBUTING.md)


* **TO DO** [Run on different browsers:   Chrome, Firefox, IE, Safari, Edge](https://github.com/devonfw/devonfw-testing/wiki/Selenium-test-module#run-for-different-browsers)

* **TO DO** [Run with full range of resolution (mobile and desktop): testing Response Design Webpage](https://github.com/devonfw/devonfw-testing/wiki/Selenium-test-module#run-for-different-resolutions) 

https://github.com/devonfw/devonfw-testing/wiki/Allure-functionalities

# DevOps

* **TO FINISH** [Continuous Integration – how to smart validate written test case on independent infrastructure:](https://github.com/devonfw/devonfw-testing/wiki/continuous-integration)
    * Setup Jenkins job 
    * Setup Selenium Grid
* **TO OD** [Continuous Delivery -  how to build regression test suite with  Jenkins and Selenium Grid](https://github.com/devonfw/devonfw-testing/wiki/continuous-delivery)  


***

### My first Test class
[My first Test class](https://github.com/devonfw/devonfw-testing/wiki/framework-sample-walkthrough)


### Run for different browsers
**INPUT DATA**     


### Run for different resolutions
[Run for different resolutions](https://github.com/devonfw/devonfw-testing/wiki/Running-tests-in-Different-Resolutions)