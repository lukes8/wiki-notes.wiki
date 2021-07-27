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