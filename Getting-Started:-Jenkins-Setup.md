# General 
For best use of WebTester Jenkins jobs are required.
Jenkins should have Allure plugin installed.
Usually two Jenkins jobs are created: Build and Run. Build job compiles and packages code into jar file and also creates a list of test cases available for Run job. Run Job is parametrized so we can select which test cases to be executed, which browser to be used, how many threads execution should contain etc.

# Build Job Setup

# Run Job Setup