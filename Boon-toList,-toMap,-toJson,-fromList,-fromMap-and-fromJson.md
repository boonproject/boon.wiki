Boon gets some inspiration from Groovy and Python when dealing with maps.
It addition to adding slice notation and such. Boon has first class support for converting between Maps, List, JSON and Java objects.

Let me explain the best way I know how by showing you some code:

Let's say you have an Employee class like so: 

```
    public static Class<Employee> employee = Employee.class;

    public static class Employee {
        String name;
        int age;
        Employee boss;
        List<Employee> reports;

```

This is a pretty run of the mill Java class.
An employee has a name, an age, a boss and a list of direct reports (employees who report to him).

When you are integrating with other systems via messaging, reading CSV files, getting data from the filesystem, etc. not everyone will express employees in the same way. The rise of XML and JSON is mainly due to the need to share data between disparate systems that might not have the exact same concept as you do of an employee. 

Let's express the same employee data
but this time lets just use vanilla List and Maps as follows:

```
        List<Object> rickList;
        Map<String, Object> rickMap;


        /** Creating a list. */
        rickList = list( "Rick", 29, list( "Jason", 21 ) );
        /** Creating a map. */
        rickMap = map(
                "name", "Rick",
                "age", 29,
                "boss", map( "name", "Jason", "age", 21 ) );

```

The function _**map**_ and _**list**_ are part of the Boon core lib. They help you create maps (java.util.Map) and lists (java.util.List) easily. It is not exactly map and list literals, but as close as you can get in Java land.

Let's just show these as follows:

```
        /** Showing the list and map. */
        puts( "Rick List", rickList );
        puts( "Rick Map ", rickMap );

```

The _**puts**_ function is a nice helper function that is a bit easier to use than printf, et al. There is also an sputs if yo want to quickly create a string. The _**puts**_ function gets its inspiration from _**Ruby**_.

The output of the above is as follows:

```
Rick List [Rick, 29, [Jason, 21]] 
Rick Map  {name=Rick, age=29, boss={name=Jason, age=21}} 
```

Just show that there is no funny business, lets also print out the class.

code
```

        /** Showing the list and map with type info. */
        puts( "Rick List    ", rpad(rickList, 60), rickList.getClass() );
        puts( "Rick Map     ", rpad(rickMap,  60),  rickMap.getClass() );

```

output
```

Rick List     [Rick, 29, [Jason, 21]]                            class java.util.ArrayList 
Rick Map      {name=Rick, age=29, boss={name=Jason, age=21}}     class java.util.LinkedHashMap 
```

The _**rpad**_ function puts padding on the right. It was inspired from _**Python**_. 
So now we have an easy way to work with lists and maps, but what about accessing fields.


Boon implements slice notation and indexing so you can easily traverse a map of map of lists of maps.

code
```
        /** Indexing the list and map with boon slice index operator. */
        puts( "Rick's Name",  idx( rickList,     0 ), "     from", rickList );
        puts( "Rick's Name",  idx( rickMap, "name" ), "     from", rickMap  );

        puts( "Boss Name",    idx( idxList( rickList,    2 ),      0 ) );
        puts( "Boss Name",    idx( idxMap( rickMap, "boss" ), "name" ) );
```

output
```
Rick's Name Rick      from [Rick, 29, [Jason, 21]] 
Rick's Name Rick      from {name=Rick, age=29, boss={name=Jason, age=21}} 
Boss Name Jason 
Boss Name Jason 
```
Now to convert list and maps into JSON in Boon is easy (and very fast).

```
        String rickJsonList = toJson( rickList );
        String rickJsonMap  = toJson( rickMap );
```

Let's see what they look like:

code
```
        puts( "Rick JSON List", rpad( rickJsonList, 60 ), "len", rickJsonList.length() );
        puts( "Rick JSON Map ", rpad( rickJsonMap,  60 ), "len", rickJsonMap.length()  );

        puts ( "LEFT PAD really shows the difference");
        puts( "Rick JSON List", lpad( rickJsonList, 60 ), "len", rickJsonList.length() );
        puts( "Rick JSON Map ", lpad( rickJsonMap,  60 ), "len", rickJsonMap.length()  );

```

output
```
Rick JSON List ["Rick",29,["Jason",21]]                                     len 24 
Rick JSON Map  {"name":"Rick","age":29,"boss":{"name":"Jason","age":21}}    len 57 
```

I found to really highlight the difference that using lpad instead of rpad works.

```
LEFT PAD really shows the difference 
Rick JSON List                                     ["Rick",29,["Jason",21]] len 24 
Rick JSON Map     {"name":"Rick","age":29,"boss":{"name":"Jason","age":21}} len 57 
```

The JSON list is less than half the size of the JSON map. Now this may or may not matter.
If you are doing large batch and ETL, then it does matter. It matters a lot.
If you are handling 100,000 WebSocket connections and trying to push out 1,000,000 messages per second then it matters. The trick is to use lists when payload size matters. JSON List + GZIP = a pretty damn small payload. JSON lists also are nice when you want to send around large batch payloads. 

You can convert lists and maps into Java objects as follows:

```
        /** Converting from List to objects */
        Employee rickEmployee =  fromList( rickList,  employee);

        /** Converting Maps to objects */
        rickEmployee =  fromMap( rickMap, employee );
```

Let's see what that actually looks like:

```
        puts (                   "Rick Employee From List      ", rickEmployee);
        puts (                   "Rick Employee From Map       ", rickEmployee);
```

output
```
Rick Employee From List       Employee{name='Rick', age=29, boss=Employee{name='Jason', age=21, boss=executive}} 
Rick Employee From Map        Employee{name='Rick', age=29, boss=Employee{name='Jason', age=21, boss=executive}} 
```

If the arguments match it does the conversion. A match could mean we are checking a sub list or a sub map. Lists and Maps are interchangeable for conversion. 

In order for the above to work. I added a toString method to the Employee class.

Update to class
```


    public static Class<Employee> employee = Employee.class;

    public static class Employee {
        String name;
        int age;
        Employee boss;

        List<Employee> reports;

        public Employee( String name, int age ) {
            this.name = name;
            this.age = age;
        }

        public Employee( String name, int age, Employee boss ) {
            this.name = name;
            this.age = age;
            this.boss = boss;
        }


        public Employee( String name, int age, Employee boss, List<Employee> reports ) {
            this.name = name;
            this.age = age;
            this.boss = boss;
            this.reports = reports;
        }

        @Override
        public String toString() {
            return "Employee{" +
                    "name='" + name + '\'' +
                    ", age=" + age +
                    ", boss=" + (boss == null ? "executive" : boss) +
                    ", reports=" + reports +
                    '}';
        }
    }
```

I also added constructors to guide the JSON mapper how to convert a JSON list into this Employee Java object. The conversion process tries to match the constructor args, if it cannot then it will attempt to map directly to fields based on field order. If there is any mismatch it stops. 


In addition to converting java.util.Lists and java.util.Maps into Java objects, you can also convert JSON Lists and JSON Maps into Java objects as follows: 

```

        /** Converting from JSON List to objects */
        rickEmployee =  fromJson( rickJsonList, employee );
        puts (                   "Rick Employee From JSON LIST ", rickEmployee);


        /** Converting from JSON Map to objects */
        rickEmployee =  fromJson( rickJsonList,  employee);
        puts (                   "Rick Employee From JSON LIST ", rickEmployee);
```

output
```
Rick Employee From JSON LIST  Employee{name='Rick', age=29, boss=Employee{name='Jason', age=21, boss=executive}} 
Rick Employee From JSON LIST  Employee{name='Rick', age=29, boss=Employee{name='Jason', age=21, boss=executive}} 
```
The _**fromJson**_ works just like you expect with both lists and maps. If the arguments or fields match it does the conversion. A match could mean we are checking a sub list or a sub map. Lists and Maps are interchangeable for conversion. 


Let's do a bit of a cookbook of fromList and toList

```

    @Test
    public void testBasicFromList() {
        Employee emp = fromList( Lists.list( ( Object ) "Rick", 29 ), Employee.class );

        boolean ok = emp != null || die();
        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();

        ok = emp.age == 29 || die();

    }
```
The _**die**_ function was inspired from Perl. 

The above test ends up calling this constructor.

```

    public static class Employee {

        ...
        public Employee( String name, int age ) {
            this.name = name;
            this.age = age;
        }
```

You can also do the conversion from a map instead of a list which is the more common case for JSON mapping.
```
    @Test
    public void testBasicFromMaps() {
        Employee emp = fromMap( map( "name", ( Object ) "Rick", "age", 29 ), Employee.class );
        boolean ok = emp != null || die();
        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();

        ok = emp.age == 29 || die();
    }

```

When using maps you do not use a constructor. By default the mapping happens with the fields. You do not need to define a constructor at all, and you do not have to have a no arg constructor. It just works. :)

You can mix and match list of maps or maps of lists as shown by this test:
```

    @Test
    public void testFromMapWithAList() {
        List<Object> list = list( ( Object ) "Jason", 21 );
        Employee emp = fromMap( map( "name", ( Object ) "Rick", "age", 29, "boss", list ), Employee.class );
        boolean ok = emp != null || die();
        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();
        ok = emp.age == 29 || die();

        ok = emp.boss != null || die();
        ok = emp.boss.name.equals( "Jason" ) || die();
        ok = emp.boss.age == 21 || die();

    }
```

This we did earlier in the tutorial section.
```

    @Test
    public void testListWithSubList() {

        List<Object> list = list( ( Object ) "Jason", 21 );
        Employee emp = fromList( list( ( Object ) "Rick", 29, list ), Employee.class );

        boolean ok = emp != null || die();
        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();

        ok = emp.age == 29 || die();

        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();
        ok = emp.age == 29 || die();

        ok = emp.boss != null || die();
        ok = emp.boss.name.equals( "Jason" ) || die();
        ok = emp.boss.age == 21 || die();

    }
```

Did you also know that you could do this?

```
    @Test
    public void testListWithSubListWithSubList() {

        List<Object> boss = list( ( Object ) "Jason", 21 );
        List<Object> report = list( ( Object ) "Lucas", 10 );


        List<Object> reports = new ArrayList<>();
        reports.add( report );

        Employee emp = fromList( list( "Rick", 29, boss, reports ), Employee.class );

        boolean ok = emp != null || die();
        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();

        ok = emp.age == 29 || die();

        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();
        ok = emp.age == 29 || die();

        ok = emp.boss != null || die();
        ok = emp.boss.name.equals( "Jason" ) || die();
        ok = emp.boss.age == 21 || die();


        ok = emp.reports != null || die();

        ok = emp.reports.size() == 1 || die();
        ok = emp.reports.get( 0 ).name.equals( "Lucas" ) || die();
        ok = emp.reports.get( 0 ).age == 10 || die();

    }


```

You can also use a list an opt not to use a constructor at all:

```

    @Test
    public void testListNotUsingConstructor() {

        List<Object> boss = Lists.list( ( Object ) "Jason", 21 );
        List<Object> report = Lists.list( ( Object ) "Lucas", 10 );


        List<Object> reports = new ArrayList<>();
        reports.add( report );

        Employee emp = MapObjectConversion.fromListUsingFields( Lists.list( "Rick", 29, boss, reports ), Employee.class );

        boolean ok = emp != null || die();
        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();

        ok = emp.age == 29 || die();

        ok = emp.name != null || die();
        ok = emp.name.equals( "Rick" ) || die();
        ok = emp.age == 29 || die();

        ok = emp.boss != null || die();
        ok = emp.boss.name.equals( "Jason" ) || die();
        ok = emp.boss.age == 21 || die();


        ok = emp.reports != null || die();

        ok = emp.reports.size() == 1 || die();
        ok = emp.reports.get( 0 ).name.equals( "Lucas" ) || die();
        ok = emp.reports.get( 0 ).age == 10 || die();

    }

```

I am showing these with java.util.List and java.util.Map but they work easily as well with json.

