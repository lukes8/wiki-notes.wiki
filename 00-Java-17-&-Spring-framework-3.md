### Java 17 and Spring 3 takeaways 
```
Jackson - JSON for Java 
we can simply remove embedded web server (tomcat) or use another one (jetty)
Records - simply placeholder for our entity objects
example
record Customer(Long id, String name, List<String> items, String city) {}

Annotations for eg. @SpringBootApplication - it covers other auto-configuration classes, just check what is behind this annotation
Jakarta namespace for Eclipse Foundation - some kind of simplification for rest of inner packages (high lvl spec)


PostgreSQL - SQL database similar like Oracle but less expensive and has release every 3 months compared to Oracle (2-4 years probably)
MongoDB - is NOSql database with data in JSON format

Difference between Jakarta Persistence and JPA and Hibernate
Jakarta Persistence JPL is successor to JPA and is part of Jakarta EE specification.
Basically JPA is just specification how to manage relational data (it is not implementation, it is just like interface)
The primary difference here is package naming, from javax to jakarta
Hibernate is direct implementation of JPA. This maps object to relevant tables and brings core for database relation.


```