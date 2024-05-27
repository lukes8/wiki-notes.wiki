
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