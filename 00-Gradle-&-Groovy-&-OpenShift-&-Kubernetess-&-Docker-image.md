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