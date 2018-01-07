# Why join Test Cases in groups - Test Suites


![](images/allure/50.png)

## [Regression Suite](https://en.wikipedia.org/w/index.php?title=Regression_suite&redirect=no):

Regression testing is a type of [software testing](https://en.wikipedia.org/wiki/Software_testing) which verifies that software which was previously developed and tested still performs the same way after it was changed or interfaced with other software.

  * [Smoke](https://en.wikipedia.org/wiki/Smoke_testing_)
  * Business vital functionalities
  * Full scope of test cases

## [Functional Suite](https://www.rainforestqa.com/blog/2016-06-27-what-is-functional-testing): 

  * Smoke
  * Business function A
  * Business function B

## [Single Responsibility Unit](https://en.wikipedia.org/wiki/Single_responsibility_principle): 

  * Single page
  * Specific test case








# How to build Test Suite based on tags

## Annotation in *Test* *Suite* 


@IncludeCategories
@ExcludeCategories 


Eclipse

![](images/allure/42.PNG)

![](images/allure/43.PNG)


*Command line*

> mvn test surefire:test site -Dtest=TS_TestsIENotTag1NotTestsSmoke



https://github.com/devonfw/devonfw-testing/wiki/Categorize-functionality-and-severity

https://github.com/devonfw/devonfw-testing/wiki/Different-cases-of-annotation