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