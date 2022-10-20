## How to convert list to comma separated strings

```
List<Student> list = new ArrayList<Student>();
list.stream.map(o -> o.getName()).collect(Collectors.joining(", "));
```

```
List<String> cities = Arrays.asList("Milan", 
                                    "London", 
                                    "New York", 
                                    "San Francisco");
String citiesCommaSeparated = String.join(",", cities);
System.out.println(citiesCommaSeparated);
```

## How to find duplicate elements
```
numbers.stream().filter(i -> Collections.frequency(numbers, i) >1)
                .collect(Collectors.toSet()).forEach(System.out::println);
```

## How to find first element that matches criteria
```
Person p = persons
    .filter(o -> o.getName().equals("Luke"))
    .findFirst()
    .orElse(null);
```

## Log4j vs Logback vs SL4J
SLF4J is basically known as abstract layer or facade or interface API that is used for particular implementation logging library such as log4j or logback. So this is only API interface, not full implementation.

Logback supports SLF4J directly that is more convenient for developers to use it.

Meanwhile log4j do not support SLF4J directly and so we need to use own log4j classess such as Logger.getLogger(your_class) method to use the log4j in class. There is some supports for SLF4J  but not so smooth and easy as lopgback

SLF4J is very useful because we dont need to know how the particular logging library is used and what all we need to change.
We can decide to use log4j in one time and later we can decide to use logback without any hard coding because these libraries is supporting SLF4J. In the other words, these libraries is implementing the SLF4J interface API and thats the reason we are more abstract/transparent and happy.


Basically we could have these dependencies (keep in mind these are old versions, slf4j is now using different dependencies for newer version):
```
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-log4j12</artifactId>
</dependency>
and
slf4j-api

The second one is just abstract class and the first one is the particular implementation via log4j library
```

### How to decompile jar package to list all java files
Locate the file in ${IntelliJ_INSTALL_DIR}\plugins\java-decompiler\lib\java-decompiler.jar (example: C:\Program Files\JetBrains\IntelliJ IDEA 2018\plugins\java-decompiler\lib).

Copy it somewhere and rename to fernflower.jar (optional).
This JAR is not executable, so we can't run it using java -jar. However something like this works:
```
java -cp fernflower.jar org.jetbrains.java.decompiler.main.decompiler.ConsoleDecompiler [<source>]+ <destination>
org.jetbrains.java.decompiler.main.decompiler.ConsoleDecompiler is the class that contains the main method to run the decompiler.
```
Example:
```
mkdir output_src
java -cp fernflower.jar org.jetbrains.java.decompiler.main.decompiler.ConsoleDecompiler -hdc=0 -dgs=1 -rsy=1 -lit=1 ./input.jar ./output_src
```

#### Tip
You can also use IDEA IDE if you need quickly to check some .class file. IDEA has own built-in decompiler.


## Oracle session, JPA, hibernate, org.hibernate.AssertionFailure: 
```
possible non-threadsafe access to the session
```
This is caused because there is some 'tidy' session (we have locked Oracle session) and there is option that anybody has changed the data directly on database. You need to clean cache of your browser + close the browser + cancel the remote debug if you have enabled.
Then new session should be opened and you could be able eg. delete some rows from database or fetch proper data.


#### Warning: 
When you use **remote debug there is probably** some mess in the session.

You can notice that if you want to debug deletion of some child table row then some violation can occur. This is unexpectable behaviour but exist.
Let's have for eg. two tables -  parent table A, child table B.
When we want to delete some row from B then it might cause such oracle error:
```
could not execute batch; SQL /* delete tableA where conditions; constraint R_CONSTRAINT_TABLE_A */
```
the constraint is basically foreign key on table B that references to table A primary key.

Finally, when transaction is closed with failure, you might see such oracle error on your frontend or final message:
```
transaction silently rolled back because it has been marked as rollback-only
```
#### Tip: 
Dont play with remote debug when checking some transaction operation between spring-boot app and database Oracle.

## JAXB for XML mapping from Java classes
 JAXB(Java Architecture for XML Binding) allows Java developers to map Java classes to XML representations. JAXB provides two main features: the ability to marshal Java objects into XML and the inverse,

Resource: https://howtodoinjava.com/jaxb/xmlelementwrapper-annotation/
, https://en.wikipedia.org/wiki/Jakarta_XML_Binding

```
@XmlRootElement(name = "employee")
@XmlAccessorType(XmlAccessType.FIELD)
public class Employee implements Serializable {
 
  private static final long serialVersionUID = 1L;
 
  @XmlElementWrapper(name="hobbies")
  @XmlElement(name="hobby")
  private List<String> hobbies;
 
  private Integer id;
  private String firstName;
  private String lastName;
}
```

### Garbage collector measurement, memory leaks, statistics, 
```
-verbose:gc 
This needs to be passed via JVM argument before you run java application

java -verbose:gc myApplication
you can use this command when you have some simple application

With maven you need to pass JVM arguments. You will specify JVM properties before you start the application via maven for eg.
export MAVEN_OPTS='-verbose:gc'
export MAVEN_OPTS='-Xms256m -Xmx512m'

Example:
you have some sample maven project SXSSFexample
you need to pass JVM arg 
export MAVEN_OPTS='-verbose:gc'
then you need just to compile your project 
mvn compile
and finally just run your app. With this you should now see garbage collector statistics
mvn exec:java -Dexec.mainClass="example.SXSSFexample"  


jconsole
You can start this command from command line. It will offer you list of processes you want to check

jconsole <process_id>

```


### How to check memory info regarding heap, garbage collector in runtime
```
Total memory: Runtime.getRuntime().totalMemory()
Free memory: Runtime.getRuntime().freeMemory()
Max memory: Runtime.getRuntime().maxMemory()
Used memory: Runtime.getRuntime().totalMemory() - Runtime.getRuntime().freeMemory()

# You can format your output to be more clear
DecimalFormat format = (DecimalFormat) NumberFormat.getInstance(Locale.ENGLISH);
format.applyPattern("###,###,###,###,##0");
format.format(Runtime.getRuntime().totalMemory())

This will run the GC manually when you need to free the heap
Runtime.getRuntime().runFinalization();
Runtime.getRuntime().gc();
```

### Log4j category vs logger keyword
old log4j is using different naming for eg. keyword category is the same like logger

instead of old config:
log4j.category.org.hibernate=INFO, A1

we can use:
log4j.logger.org.hibernate=INFO, A1

Tip: dont use duplicite loggers

example where we can define the SQL commands to be printed on console when querying on repository eg. findAll()
we need of course to define appender A1 that defines how our logs should be printed and how should look like
```
log4j.rootLogger=DEBUG, A1
log4j.appender.A1=ConsoleAppender
...specify pattern
...specify conversionpattern how your message should look like
log4j.logger.org.hibernate=INFO, A1
log4j.additivity.org.hibernate=false
log4j.logger.org.hibernate.SQL=DEBUG, A1
log4j.additivity.org.hiernate.SQL=false
```