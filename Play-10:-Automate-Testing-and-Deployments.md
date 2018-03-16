Today, developers write automated scripts that can verify thousands of scenarios in minutes and then deploy updated code into production environments multiple times a day. They use automated performance tests which simulate surges in traffic to identify performance bottlenecks. While manual tests and quality assurance are still necessary, automated tests provide consistent and reliable protection against unintentional regressions, and make it possible for developers to confidently release frequent updates to the service.

# Checklist 

* Create automated tests that verify all user-facing functionality 
* Create unit and integration tests to verify modules and components 
* Run tests automatically as part of the build process 
* Perform deployments automatically with deployment scripts, continuous delivery services, or similar techniques 
* Conduct load and performance tests at regular intervals, including before public launch

# Key Questions 

1. What percentage of the code base is covered by automated tests?  
* We don't have automated test cases covering user functionalities till now, due to limited time-frame.

2. How long does it take to build, test, and deploy a typical bug fix?
* Less than 5 minutes, as the application is being unit tested and deployed with automated process.

3. How long does it take to build, test, and deploy a new feature into production?  
* Couple of days, as we need to run Manual test cases as of now, in absence of automated test cases.

4. How frequently are builds created? 
* Test builds are being created and deployed as soon as the code been merged to master branch.
 
5. Which deployment automation or continuous integration tools are used? 
* Jenkins

7. What is the estimated maximum number of concurrent users who will want to use the system?  
* Tested for 10 concurrent users till now.

8. What is your scaling strategy when demand increases suddenly?
* We can enable Load Balancer in AWS to handle the demand.