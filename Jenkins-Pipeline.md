In this example, I have used Declarative pipeline syntax. In this document, I am trying to explain some of the tricky parts of this pipeline of syntax. If you are new to Pipeline please have a look at [Jenkins Pipeline documentation](https://jenkins.io/doc/book/pipeline/) will be useful. 

In this example, I have used a simple [Hello World java program](https://github.com/hpmtissera/pipeline/blob/master/src/main/java/com/example/pipeline/Hello.java) with a [Maven build](https://github.com/hpmtissera/pipeline/blob/master/pom.xml) and a simple [Junit test](https://github.com/hpmtissera/pipeline/blob/master/src/test/java/com/example/pipeline/ExampleTest.java).  

The Pipeline script is written to execute following steps in Jenkins.  

* Checkout the project to a custom workspace.
* Build the project with Maven, run tests.
* Checkout [pipeline-sub](git@github.com:hpmtissera/pipeline-sub.git) into a new folder inside the workspace.
* Export some variables using a block shell script. 
* Run another shell script that uses the values of exported variables.
* Publish JUnit test results.
* Publish project artifacts.
* Send email notification if the build is a Failure, Unstable or Back to Normal. (No emails for back to back successful builds.)
* Send Mattermost notification with build time, build URL and test results summary.





