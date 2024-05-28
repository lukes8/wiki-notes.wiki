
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

### Two approaches how to read bulk of data, filechannel, nio, bufferedreader, bytes array
```
Endpoint using FileChannel:
java
Zkopírovat kód
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.file.Paths;
import java.nio.file.StandardOpenOption;
import java.util.List;
import java.util.stream.Collectors;

@RestController
public class FileChannelReaderController {

    @GetMapping("/readDataUsingFileChannel")
    public ResponseEntity<List<String>> readDataUsingFileChannel() throws IOException {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);

        // Define the file path
        String filePath = "path/to/large/file";

        // Open a file channel for reading
        try (FileChannel channel = FileChannel.open(Paths.get(filePath), StandardOpenOption.READ)) {
            // Define buffer size
            int bufferSize = 1024; // 1 KB buffer size
            ByteBuffer buffer = ByteBuffer.allocate(bufferSize);
            StringBuilder result = new StringBuilder();
            while (channel.read(buffer) != -1) {
                buffer.flip(); // Prepare buffer for reading
                while (buffer.hasRemaining()) {
                    char c = (char) buffer.get();
                    result.append(c); // Process each character
                }
                buffer.clear(); // Prepare buffer for writing
            }

            // Convert result to list of strings (assuming each line represents a string)
            List<String> resultList = result.toString().lines().collect(Collectors.toList());

            return ResponseEntity.ok()
                    .headers(headers)
                    .body(resultList);
        }
    }
}
Endpoint using classic way with byte arrays:
java
Zkopírovat kód
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

@RestController
public class ClassicReaderController {

    @GetMapping("/readDataPeriodically")
    public ResponseEntity<List<String>> readDataPeriodically() throws IOException {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);

        // Define the file path
        String filePath = "path/to/large/file";

        // Open the file for reading
        List<String> resultList = new ArrayList<>();
        try (BufferedReader reader = new BufferedReader(new FileReader(filePath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                resultList.add(line);
            }
        }

        return ResponseEntity.ok()
                .headers(headers)
                .body(resultList);
    }
}
```

### Streams, cursor, open database connection when fetching, optimize performance and memory, resultSet, batch, detached entities, persistence context, entity manager
```
Yes, that's correct! Streaming in the context of database access indeed works similarly to using a cursor in PL/SQL or iterating over a ResultSet in JDBC. Let's break this down further:

Streaming Explained
When you use streaming in Spring Data JPA or any similar framework, it is akin to opening a cursor on the database. This cursor allows you to fetch and process rows one by one, rather than loading all the data into memory at once. This approach is memory-efficient and can handle large datasets effectively.

How Streaming Works
Open Cursor: When the stream is created, a cursor is opened on the database.
Fetch Data: As you iterate over the stream, the cursor fetches the rows from the database one by one or in small chunks.
Process Rows: Each row is processed sequentially.
Close Cursor: The cursor is closed when the stream is closed, typically using a try-with-resources block.
Example of Streaming with Spring Data JPA
Repository Interface
Define a method in your repository to stream data:

java
Zkopírovat kód
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.CrudRepository;
import java.util.stream.Stream;

public interface OrderRepository extends CrudRepository<Order, Long> {

    @Query("SELECT o FROM Order o")
    Stream<Order> streamAllOrders();
}
Service Layer
In the service layer, process the stream with periodic flushing and clearing of the persistence context:

java
Zkopírovat kód
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import java.util.stream.Stream;

@Service
public class OrderService {

    @PersistenceContext
    private EntityManager entityManager;

    @Autowired
    private OrderRepository orderRepository;

    @Transactional(readOnly = true)
    public void processOrdersInStream() {
        try (Stream<Order> orderStream = orderRepository.streamAllOrders()) {
            int batchSize = 20;
            int count = 0;

            for (Order order : (Iterable<Order>) orderStream::iterator) {
                // Process each order
                processOrder(order);

                entityManager.detach(order); // Detach entity to free memory
                count++;

                if (count % batchSize == 0) {
                    entityManager.flush();
                    entityManager.clear();
                }
            }

            // Final flush and clear for any remaining entities
            entityManager.flush();
            entityManager.clear();
        }
    }

    private void processOrder(Order order) {
        // Implement your order processing logic here
    }
}
Comparison to PL/SQL Cursor
In PL/SQL, you might have a procedure like this to iterate over a cursor:

plsql
Zkopírovat kód
DECLARE
    CURSOR order_cursor IS SELECT * FROM orders;
    order_record orders%ROWTYPE;
BEGIN
    OPEN order_cursor;
    LOOP
        FETCH order_cursor INTO order_record;
        EXIT WHEN order_cursor%NOTFOUND;
        -- Process each order_record here
    END LOOP;
    CLOSE order_cursor;
END;
Comparison to JDBC ResultSet
Using JDBC, you might iterate over a ResultSet like this:

java
Zkopírovat kód
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class JdbcExample {
    public static void main(String[] args) throws Exception {
        Connection connection = DriverManager.getConnection("jdbc:your_database_url");
        Statement statement = connection.createStatement();
        ResultSet resultSet = statement.executeQuery("SELECT * FROM orders");

        while (resultSet.next()) {
            // Process each row
            Long id = resultSet.getLong("id");
            String description = resultSet.getString("description");
            // Further processing
        }

        resultSet.close();
        statement.close();
        connection.close();
    }
}
Key Points
Efficiency: Streaming fetches data as needed, reducing memory consumption.
Resource Management: Using a try-with-resources block ensures that the cursor is closed properly, releasing database resources.
Batch Processing: Combining streaming with batch processing (periodic flushing and clearing of the persistence context) optimizes both performance and memory usage.
```

### Hibernate, relations, oneToMany, manyToOne, manyToMany, mappedBy
```
Yes, in the case of OneToMany and ManyToOne relationships, no join table is created. However, when dealing with ManyToMany relationships, JPA/Hibernate typically creates a join table to manage the associations between the two entities.

ManyToMany Relationship Example
Let's continue with Bob's library system but now add a new relationship where multiple Book entities can be associated with multiple Category entities and vice versa.

Entity Definitions
Book.java

java
Zkopírovat kód
import javax.persistence.*;
import java.util.Set;

@Entity
public class Book {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @ManyToMany
    @JoinTable(
        name = "book_category",
        joinColumns = @JoinColumn(name = "book_id"),
        inverseJoinColumns = @JoinColumn(name = "category_id")
    )
    private Set<Category> categories;

    // Getters and setters
}
Category.java

java
Zkopírovat kód
import javax.persistence.*;
import java.util.Set;

@Entity
public class Category {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @ManyToMany(mappedBy = "categories")
    private Set<Book> books;

    // Getters and setters
}
In this example:

A Book can belong to multiple Categories.
A Category can include multiple Books.
Corresponding SQL DDL
Hibernate will generate the necessary SQL to create the join table, which in this case is book_category. The join table contains foreign keys referencing the primary keys of both Book and Category.

sql
Zkopírovat kód
CREATE TABLE Book (
    id BIGINT AUTO_INCREMENT NOT NULL,
    title VARCHAR(255),
    PRIMARY KEY (id)
);

CREATE TABLE Category (
    id BIGINT AUTO_INCREMENT NOT NULL,
    name VARCHAR(255),
    PRIMARY KEY (id)
);

CREATE TABLE book_category (
    book_id BIGINT NOT NULL,
    category_id BIGINT NOT NULL,
    PRIMARY KEY (book_id, category_id),
    FOREIGN KEY (book_id) REFERENCES Book(id),
    FOREIGN KEY (category_id) REFERENCES Category(id)
);
Explanation
Book Table: Contains the basic details of books with a primary key id.
Category Table: Contains the basic details of categories with a primary key id.
book_category Table: This is the join table:
book_id: Foreign key referencing the Book table.
category_id: Foreign key referencing the Category table.
Primary key is a composite of book_id and category_id to ensure each book-category combination is unique.
Key Points
Join Table: A join table is used to manage the many-to-many relationships. This table holds the foreign keys of the related entities.
JPA Annotations:
@ManyToMany is used in both entities.
@JoinTable is used in one of the entities to specify the join table and its join columns.
mappedBy in the other entity indicates that the relationship is managed by the opposite entity.
Flexibility: This structure allows for a flexible many-to-many relationship where multiple books can be categorized under multiple categories and vice versa.

```