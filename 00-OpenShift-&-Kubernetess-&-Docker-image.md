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