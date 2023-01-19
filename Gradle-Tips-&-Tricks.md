Gradle Useful Commands
---- 

### How to pass arguments to task or java app
```
cmd line
./gradlew test -DDEBUG=true --tests '*test1*'

build.gradle file
test {        
    if (System.getProperty('DEBUG', 'false') == 'true') {
        jvmArgs '-Xdebug',
            '-Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=10999'
    }
}

OR
via env variable build.gradle file
export DEBUG=true
test {        
    if (System.getenv('DEBUG') == 'true') {
        jvmArgs '-Xdebug',
            '-Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=10999'
    }
}
```

### Gradle wrapper
```
It is used directly in repository app
This wrapper is used to simply wrap gradle with any version
With this we dont need to install gradle because we are more transparent and gralde is downloaded automatically 
The version of gradle is placed in folder gradle/gradle-wrapper.properties
```

#### To select tree of all dependencies for particular app. with gradle wrapper
```
with gradle wrapper:
gradlew app-module:dependencies > app-report.txt 2>&1

without modules:
gradle dependencies
```
Additionally, if you want to check if something is compile vs. testCompile dependency as well as what is pulling it in:
```
./gradlew :app:dependencyInsight --configuration compile --dependency <name>
./gradlew :app:dependencyInsight --configuration testCompile --dependency <name>
```

**Hint**
Really powerful tool. You dont need to rebuild your whole project to check if some jars are there or missing.
You just can use it when you need to check eg. if some libraries were really excluded. The typical example is when we need to use logback and exclude log4j library from spring-boot-starter-web. 


#### To exclude log4j from spring-boot-starter-web artifact you need use this command in configurations section in build.gradle file
```
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-web'
        implementation "ch.qos.logback:logback-classic:$versions.logback"
}

configurations {
	all {
		exclude group: 'org.springframework.boot', module: 'spring-boot-starter-logging'
	}
}
```

#### How to check all libraries in spring boot project
this list of libraries can be kept in BOOT-INF/lib folder in your JAR app.