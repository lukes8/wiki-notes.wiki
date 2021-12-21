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
