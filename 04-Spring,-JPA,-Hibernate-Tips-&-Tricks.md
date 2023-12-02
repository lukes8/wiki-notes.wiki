### Spring Boot Actuator, health check
```
/health Endpoint
The /health endpoint is used to check the health or state of the running application.

It’s usually exercised by monitoring software to alert us if the running instance goes down or gets unhealthy for other reasons, e.g., connectivity issues with our DB, lack of disk space, etc.

```

```
We could also implement our own custom health indicator, which can collect any type of custom health data specific to the application and automatically expose it through the /health endpoint:

@Component("myHealthCheck")
public class HealthCheck implements HealthIndicator {
 
    @Override
    public Health health() {
        int errorCode = check(); // perform some specific health check
        if (errorCode != 0) {
            return Health.down()
              .withDetail("Error Code", errorCode).build();
        }
        return Health.up().build();
    }
    
    public int check() {
    	// Our logic to check health
    	return 0;
    }
}
```

### Annotation @ConfigurationProperties("app")

```
Simple saying, it lets option how spring can automatically bind the properties from yml file to java class attributes.
app - it is a prefix we can expect in yml file for eg. 

application.yml:
app:
  name: 'Luke'
  job: 'green'

@ConfigurationProperties("app")
class PersonVO {
string name;
string job;
}

https://mkyong.com/spring-boot/spring-boot-configurationproperties-example/

```

### How to add new entity within hibernate, hibernate.cfg.xml
> Configuration file for hibernate where we can define all connection details like
> 
> hibernate.dialect, jdbc driver, url, username/password, and mapping of hbm entities
> 
> see example 

```
<?xml version = "1.0" encoding = "utf-8"?>
<!DOCTYPE hibernate-configuration SYSTEM 
"http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
   <session-factory>
   
      <property name = "hibernate.dialect">
         org.hibernate.dialect.MySQLDialect
      </property>
      
      <property name = "hibernate.connection.driver_class">
         com.mysql.jdbc.Driver
      </property>
      
      <!-- Assume test is the database name -->
      
      <property name = "hibernate.connection.url">
         jdbc:mysql://localhost/test
      </property>
      
      <property name = "hibernate.connection.username">
         root
      </property>
      
      <property name = "hibernate.connection.password">
         root123
      </property>
      
      <!-- List of XML mapping files -->
      <mapping resource = "Employee.hbm.xml"/>
      
   </session-factory>
</hibernate-configuration>
```

### How to update status of entity in async Thread

> Everything you need is just to create new transactional piece of code and not use @Transactional on your method.
>
> With this you can manually take care about whole transaction even it is not best practice.

```

@Autowired private EntityManager entityManager;

void method() {

StatelessSession session = entityManager.unwrap(Session.class).getSessionFactory.openStatelessSession();
Transaction tx = session.getTransactio();
tx.begin();
try {
  Query query = session.createQuery("select r from DownloadStatus r where r.id = :id");
  DownloadStatus status = (DownloadStatus) query.setParameter('id', someId).uniqueResult();

  status.setProgress(55);
  session.update(status);

  for ( int i=0; i<100000; i++ ) {
    Item item = new Item(...);
    session.insert(item);
  }
  tx.commit();
} finally {
  session.close();
}


}
```