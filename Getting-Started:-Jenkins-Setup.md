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
For the Run Job to execute firstly we must copy jar file created in previous job, for this add step Copy 'artifacts from another project' in the beginning of your 'Build' part of your job. Configure it to copy `**/*.jar` files from Build job. <br>
Then depending on the needs parameters for the job need to be added. <br>
We usually setup Thread Count and Browser parameter as Choice Parameters where in the choices we specify how many threads and which browser we would like to be used. <br>
If we want to provide file with list of test cases created in Build Job we need to use Extended Choice Parameter. Select Parameter Type as Multi Select, delimiter as `,`. For property file enter location of the file created and for Property key use `tests` if you have created list of tests or `packages` if the list of packages was created. Same can be added for Default Property File if you want all tests selected by default. <br>
Then we need to setup execution command. For windows batch command we can use: `java -jar yourjarfile.jar -r %testVariableName% --browser=%BrowserVariableName% --parallelTests=%ThreadCountVariableName%` <br>
Lastly in Post-build Actions we need to setup reports generation by Allure. Add Allure report step, configure path, usually it's `target/allure-results`
