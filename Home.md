# Jenkins Pipeline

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

Jenkins configuration

* Add a new Multibranch Pipeline project in Jenkins as explained in [Jenkins docs](https://jenkins.io/doc/book/pipeline/multibranch/#creating-a-multibranch-pipeline).  
* For the branch source select Github instead of Git. If GitHub is not displayed as an option, please install [Jenkins GitHub plugin](https://plugins.jenkins.io/github).
* Add credentials for the repository and put your GitHub username as the Owner. Then select the repository.
* Choose the discover branches and discover pull requests strategy. If you need to build pull requests automatically please choose from here.

![GitHub config](https://github.com/hpmtissera/pipeline/blob/master/wiki/images/Github_config.png)

* If your GitHub repository is very large and take few minutes to clone and you need to reduce that time you can add advanced clone behaviors. Click **Add** button and choose **Advanced clone behaviours**.

    - Shallow clone and Shallow clone depth
         When this option is selected Jenkins only checkout the repository with the history up to the specified depth. This option can speed up the cloning by limiting the size of fetch.
    - Path of the reference repo to use during clone	
         You can checkout a Git bare repository to the Jenkins server beforehand and set path to that repository here. Jenkins will use that repository as a reference when checkingout the project. This helps to reduce the checkout time and the disk space in the Jenkins server. More details are [here](https://support.cloudbees.com/hc/en-us/articles/115001728812-Using-a-Git-reference-repository).

* Under Build Configuration set Mode to by Jenkinsfiles and set path to Jenkinsfile (In the example it has been set to Jenkinsfile because Jenkinsfile is located in the project root.

![Build config](https://github.com/hpmtissera/pipeline/blob/master/wiki/images/build_config.png)

These are the basic configurations we need to have to get build running with Jenkins.

I think most of the code in Jenkinsfile is self explanatory. So I will only explain things which I think non-trivial.

- How to read project name and branch name inside Jenkinsfile?

Job name has the following format : <Multibranch Project Name>/<branch_name>

```groovy
def jobnameparts = JOB_NAME.tokenize('/') as String[]
def jobconsolename = jobnameparts[0]
def branchname = jobnameparts[1]
```

<https://github.com/hpmtissera/pipeline/blob/master/Jenkinsfile#L2-L4>

- How to configure Jenkins Pipeline to use a custom workspace?

```groovy
agent {
        node {
            label 'master'
            customWorkspace "${jobconsolename}"
        }
}
```
For the customWorkspace property you need to specify the relative path from the Jenkins working directory.
        
- How to build another repository as a part of Pipeline build?

```groovy
dir('pipeline-sub') {
    git branch: 'mybranch',
    url: 'https://github.com/prasadlvi/pipeline-sub.git'
    sh '''
        cat README.md
    '''
}
```
<https://github.com/hpmtissera/pipeline/blob/master/Jenkinsfile#L40-L57>

- How to run a shell script inside Jenkins Pipeline build?

```groovy
sh '''
    export prev_version='My previous version'
    cd ..
        export branch_name=${PWD##*/}
        cd -
        ./Build/test-script.sh
'''
```
<https://github.com/hpmtissera/pipeline/blob/master/Jenkinsfile#L40-L57>

- How to read current build result inside Jenkins file?

```groovy
if (currentBuild.result == null) {
    currentBuild.result = 'SUCCESS'
    // Do something
} else if(currentBuild.result == 'FAILURE' || currentBuild.result == 'UNSTABLE') {
    // Do something             
}
```
<https://github.com/hpmtissera/pipeline/blob/master/Jenkinsfile#L67-L80>

- How to send email notification in Jenkins pipeline.

```groovy
  emailext to: 'test@test.com test1@test.com', subject: '$DEFAULT_SUBJECT', body: '$DEFAULT_CONTENT'
```
DEFAULT_SUBJECT and DEFAULT_CONTENT can be configured in Jenkins > Manage Jenkins (Jenkins main configuration page) as shown in the screenshot ![Extended Email config](https://github.com/hpmtissera/pipeline/blob/master/wiki/images/email_notification.png)

- How to send Slack / Mattermost notifications using Jenkins pipeline?

```groovy
 mattermostSend message: "${env.JOB_NAME} - #${env.BUILD_NUMBER} after ${currentBuild.durationString.replace(' and counting', '')} <${env.BUILD_URL}|Open>${summary}"
```

- How to get test results summary inside Jenkins file?

```groovy
def testResultAction = currentBuild.rawBuild.getAction(AbstractTestResultAction.class)
if (testResultAction != null) {
    def total = testResultAction.getTotalCount()
    def failed = testResultAction.getFailCount()
    def skipped = testResultAction.getSkipCount()

    summary = "\nTest results:\n\t"
    summary = summary + ("Passed: " + (total - failed - skipped))
    summary = summary + (", Failed: " + failed)
    summary = summary + (", Skipped: " + skipped)
} else {
    summary = "No tests found"
}
```

- How to read a variable defined in the Jenkinsfile from inside a shell script?

As I understand this has to be done in 3 steps. Please refer the source code to understand more clearly.

Define the variable

```groovy
def jobconsolename = jobnameparts[0]
```

Export the variable

```groovy
environment {
    jobconsolenameshell = "${jobconsolename}"
}
```

Use the variable inside a shell script.

```groovy
sh "echo \$jobconsolenameshell"
sh '''
    echo 'inside shell script'
    echo \$jobconsolenameshell
'''
```

Finally this is how to get current build duration. Please note that the variable output has "and counting" part because we are reading the value inside the Pipeline file and that mean build is not end yet.

```groovy
    echo "Duration : ${currentBuild.durationString.replace(' and counting', '')}"
```

