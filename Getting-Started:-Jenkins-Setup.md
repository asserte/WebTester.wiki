# General 
For best use of WebTester Jenkins jobs are required. <br>
Jenkins should have Allure plugin installed. <br>
Usually two Jenkins jobs are created: Build and Run. Build job compiles and packages code into jar file and also creates a list of test cases available for Run job. Run Job is parametrized so we can select which test cases to be executed, which browser to be used, how many threads execution should contain etc.

# Build Job Setup
Firstly we recommend setting up some sort of source code management tool and the first step for build job is to pull code from scm. <br>
Then as it is maven based project running command
`mvn clean package`
on pom.xml file is enough to receive executable jar file.<br>
Additionally newly created jar file could be executed to create file with a list of test cases or packages depending on the command. Windows batch command example: `java -jar "jar/file/location.jar" --list=com.package.name,new-file-name.properties` <br>
Archiving this newly created file in 'Post-build Actions' is required if we want to use in selecting tests for execution.


# Run Job Setup

