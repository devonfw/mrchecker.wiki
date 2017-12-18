Overall list of topic, which would be nice to cover in wiki: 
1.	What it is page object model 

2.	List of web elements ( Button,  Dropdown,  checkbox, Alert popup, and so on…. )

3.	Building first test – Google search : 

  
b.	My Firs Page class:
i.	Every Page class must extends BasePage
ii.	What for is isLoaded(), load(), pageTitle()
iii.	How to create selector variable -   private static final By  ButtonOkSelector = By.Css(….)    +   https://github.com/devonfw/devonfw-testing/wiki/documentation/cssSelector.docx 
iv.	Method/action naming convention  - https://github.com/devonfw/devonfw-testing/wiki/Method-naming-convention   
v.	Why we should use  findDynamicElement() and findElementQuetly()  instead of classic selenium findElement()
vi.	List of well-rounded groups of user friendly actions.  (ElementButton,  ElementCheckbox, ElementInput,  and so on)
c.	Verification points of well-defined Page classes and Test classes: https://github.com/devonfw/devonfw-testing/blob/master/allure-app-under-test/CONTRIBUTING.md 

4.	List of Allure Test Framework functionalities (for Selenium)
b.	Run one created test case on different browsers:   Chrome, Firefox, IE, Safari, Edge 
c.	Run one created test case with full range of resolution (mobile and desktop): testing Response Design Webpage 

5.	Continuous Integration – how to smart validate written test case on independent infrastructure:
a.	Setup Jenkins job 
b.	Setup Selenium Grid

6.	Continuous Delivery -  how to build regression test suite with  Jenkins and Selenium Grid  