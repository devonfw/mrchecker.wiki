Content:
* [Overview](https://github.com/devonfw/devonfw-testing/wiki/continuous-delivery#overview)
* [Jenkins overview]()
    * [Jenkins for Smoke Tests]()  
    * [Jenkins for Integration Tests]()
    * [Jenkins for Performance Tests]()


***


# Continuous Delivery

Include quality with Continuous Delivery during product release
![CD](images/devops/CD.png)

## Overview

CD from Jenkins point of view does not change a lot from Continuous Integration one. 

## Jenkins overview

For Jenkins CD setup please use the same Jenkins settings as for CI [link](https://github.com/devonfw/devonfw-testing/wiki/continuous-integration#jenkins-configuration) 
The only difference is:
* what type of test you we will execute. Before we have been picking test case(s), however now we will choose test suite(s)
* who will will trigger given Smoke/Integration/Performance job 
* what is the name of official branch. This branch ought to use be used always in every CD execution. It will be either *master*, or *develop*.


### Jenkins for Smoke Tests

In point where we input test name - $TESTNAME ( [link](https://github.com/devonfw/devonfw-testing/wiki/continuous-integration#initial-configuration) ), please input test suite which merge  (by tags - [link how to](https://github.com/devonfw/devonfw-testing/wiki/tags-and-test-suites) ) all test cases need to run only smoke tests


### Jenkins for Integration Tests

In point where we input test name - $TESTNAME ( [link](https://github.com/devonfw/devonfw-testing/wiki/continuous-integration#initial-configuration) ), please input test suite which merge  (by tags - [link how to](https://github.com/devonfw/devonfw-testing/wiki/tags-and-test-suites) ) all test cases based on feature/scope/business value  or just all tests



### Jenkins for Performance Tests

Under construction - added when WebAPI module will be included. 