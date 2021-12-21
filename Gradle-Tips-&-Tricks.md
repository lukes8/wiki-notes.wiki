Gradle Useful Commands
---- 
To select tree of all dependencies for particular app. with gradle wrapper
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