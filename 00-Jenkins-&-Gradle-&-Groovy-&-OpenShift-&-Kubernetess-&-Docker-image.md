### Gradle and Groovy
```
https://developer.okta.com/blog/2019/09/03/gradle-tutorial

```


### How to capture build info (branch name, build name, commit, hash checksum etc.) and print it out in console, CommandLineRunner, BuildPRoperties
```
https://stackoverflow.com/questions/47283048/how-to-capture-build-info-using-gradle-and-spring-boot

Classes: CommandLineRunner, BuildProperties


buildProperties.forEach(i -> { log.info("{} = {}", i.getKey(), i.getValue()) })


Here we can set some additional properties that we want to choose to show on console
build.gradle:
sprintBoot {
buildInfo { properties { 
additional = [ 'git_branch_name': branchName, 'git_commit_id': commit ]
 } }
}
```

### How to find name for helm chart, docker image container, How to define pipeline in Jenkins file, shared groovy library
```
Jenkinsfile
@Library('jenkins-libs@release/shared-lib-1.0.0') _

pipeline {
agent { ... }

environment {
  CHART_NAME = "green-project"
  DEPLOYMENT_NAME = "${env.CHART_NAME}-${escapedBranch()}"
  IMAGE_NAME = "green-project" // this is then used for docker-registry hub for eg. your-docker-registry-hub/console-env/green-project:1.0.0


}

options {}

parameters {}

stages {
  stage('init') {}
  stage('build release') { steps { container('ci') { withGitKey(SECRET) { configureGitUser() && buildRelease() } } } }
  stage('helm push') {}
  stage('deploy release') {}
  stage('promote to next env') {}

}

post { always { emailext body ... } }

}

def updateKrispyCommit(commit) { env.KRISTPY_GIT_COMMIT = commit }

def configueGitUser(Map config = [:]) { sh "git config user.email green@green.cz" }
```

### How to find name for project that is different than project folder name, settings.gradle
```
settings.gradle
rootProject.name = 'green-project'
include "module-1"
include "module-2"
include "${rootProject.name}"

With this you can have different naming for your project than is defined as folder name

```

### Reckon gradle plugin
```
Good plugin how to increase version automatically via gradle
https://github.com/ajoberstar/reckon/blob/main/docs/index.md

[Now make a commit, but run the same Gradle command]
$ ./gradlew build
Reckoned version: 0.1.0-beta.0.1+e06c68a
The version now shows 1 commit since a normal has been released, and the abbreviated commit hash in the build metadata.

[Now make some more changes, but don't commit them]
$ ./gradlew build
Reckoned version: 0.1.0-beta.0.1+20180704T171826Z

[Now commit this and let's release a minor version beta]
$ ./gradlew build reckonTagPush -Preckon.scope=minor -Preckon.stage=beta
$ ./gradlew build reckonTagPush -Preckon.stage=beta
Reckoned version: 0.1.0-beta.1
```


### Template, create builds based on template (for example java-src + java-runtime)
```
Everything should be described in template that is used to start some kind of build
Good guide examples is here
https://examples.openshift.pub/build/

oc process -f openshift/template.yaml -p PARAM1=VALUE1 -p PARAM2=VALUE2
oc process -f openshift/template.yaml -p PARAM1=VALUE1 -p PARAM2=VALUE2 | oc apply -f -
oc start-build my-app


https://stackoverflow.com/questions/54249903/openshift-cli-update-application-with-template-and-oc-new-app


```