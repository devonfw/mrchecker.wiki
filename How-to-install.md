# Install can be done in two scenarios: 
* out of the box install - fast and easy - **[Easy out of the box install](https://github.com/devonfw/devonfw-testing/wiki/How-to-install#easy-out-of-the-box-install)**
* advanced installation - how to install all ingredients  - **[Manual step by step install](https://github.com/devonfw/devonfw-testing/wiki/How-to-install#manual-step-by-step-install)**



***

## Easy out of the box install

1. Java 1.8 JDK 64bit
    + download and install [Java download link](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

      ![Oracle JAva download](images/install/3137412086-JAva_install.png)      

    + Windows Local Environment [how to set](https://www.java.com/en/download/help/path.xml): 
        - *Variable name*: JAVA_HOME    *Variable value*: c:\Where_You've_Installed_Java
        - *Variable name*: PATH    *Variable value*: %JAVA_HOME%\bin; %JAVA_HOME%\lib
    
    ![Java.PNG](images/install/427137171-Java.png)      

    + verify in command line:  
       > java --version

2. Download package [Ready To Use AllureTestEnvironment](https://github.com/devonfw/devonfw-testing/releases/download/2.1.0/Allure_Test_Framework.7z)

3. To folder **C:\\**  unzip with [7z](http://www.7-zip.org/download.html) downloaded Allure Test Framework     

NOTE: Please double check,  place where you have unzipped Allure_Test_Framework 
![Installation folder](images/install/Installation_folder_AllureTestFramework.PNG)   

4. In unzipped folder (_C:\\Allure_Test_Framework\\_) run _start-eclipse.bat_

5. Update project structure (_ALT + F5_)  
![Update project structure](images/install/UpdateProjects_in_AllureTestFramework.PNG)



***

## Manual step by step install 

1. Java 1.8 JDK 64bit
    + download and install [Java download link](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

      ![Oracle JAva download](images/install/3137412086-JAva_install.png)      

    + Windows Local Environment [how to set](https://www.java.com/en/download/help/path.xml): 
        - *Variable name*: JAVA_HOME    *Variable value*: c:\Where_You've_Installed_Java
        - *Variable name*: PATH    *Variable value*: %JAVA_HOME%\bin; %JAVA_HOME%\lib
    
    ![Java.PNG](images/install/427137171-Java.png)      

    + verify in command line:  
       > java --version


2. Maven 3.5
    + download maven <http://www-eu.apache.org/dist/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.zip>
    + unzip, to C:\maven
    + Windows Local Environment
        - *Variable name*: M2_HOME    *Variable value*: c:\maven
        - *Variable name*: PATH    *Variable value*: %M2_HOME%\bin
    ![Maven.PNG](images/install/4126112216-Maven.png)

    + verify in commmand line:  
      > mvn --version

3. Eclipse IDE
    + download and unzip [Eclipse](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/neon/3/eclipse-java-neon-3-win32-x86_64.zip)

4. Download Allure Test Framework [source code](https://github.com/devonfw/devonfw-testing/archive/2.0.0.zip)

5. Import projects in Eclipse 
+ Import ![](images/install/Install_ImportProject.PNG)   

+ Projects from folders ![](images/install/Install_ImportAlreadyCreated.PNG)    

+ Open already created projects ![](images/install/Install_OpenAlreadyCreatedProjects.PNG)   

+ Update project structure - _ALT + F5_ ![](images/install/UpdateProjects_in_AllureTestFramework.PNG)


