# Ready to use test environment

1. Download package [TestEnvironment](https://github.com/devonfw/devonfw-testing/releases/download/1.0.0/testing-selenium-java-applications.7z)
2. Unzip with [7z](http://www.7-zip.org/download.html)
3. In unzipped folder run _start-eclipse.bat_



***

# Manual step by step install 

1. Java 1.8 JDK 64bit
    + download and install <http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>
      ![Oracle JAva download](images/3137412086-JAva_install.png)      

    + Windows Local Environment: 
        - *Variable name*: JAVA_HOME    *Variable value*: c:\Where_You've_Installed_Java
        - *Variable name*: PATH    *Variable value*: %JAVA_HOME%\bin; %JAVA_HOME%\lib
    
    ![Java.PNG](images/427137171-Java.png)      

    + verify in command line:  
       > java --version

2. Maven 3.5
    + download maven <http://www-eu.apache.org/dist/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.zip>
    + unzip, to C:\maven
    + Windows Local Environment
        - *Variable name*: M2_HOME    *Variable value*: c:\maven
        - *Variable name*: PATH    *Variable value*: %M2_HOME%\bin
    ![Maven.PNG](images/4126112216-Maven.png)

    + verify in commmand line:  
      > mvn --version

3. Eclipse IDE
    + download and unzip [Eclipse](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/neon/3/eclipse-java-neon-3-win32-x86_64.zip)