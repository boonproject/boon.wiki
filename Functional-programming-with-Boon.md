[Boon Home](https://github.com/RichardHightower/boon/wiki) | [Boon Source](https://github.com/RichardHightower/boon/wiki) | [If you are new to boon, you might want to start here](https://github.com/RichardHightower/boon/wiki). 
Simple opinionated Java for the novice to expert level Java Programmer.
**Low Ceremony. High Productivity. A real boon to Java to developers!**


Java Boon - Functional programming in JDK 1.7 with boon
===

#### Functional programming with Boon. Boon adds this to Java JDK 1.7.####


You can do reflection based filters or regular Predicate filters.
```java

        List<Employee> list = list( new Employee("Bob"), new Employee("Sally") );
        setListProperty( list, "salary", 200 );
        list.addAll(Lists.list(new Employee("Rick"), new Employee("Joe")));

        //Reflection
        List<Employee> filtered = filterBy(list, new Object() {
            boolean t(Employee e) { return e.salary>150; }
        });


        ...

         //Predicate based
         List<Employee> filtered = filterBy(list, new Predicate<Employee>() {
                    @Override
                    public boolean test(Employee input) {
                        return input.salary > 150;
                    }
         });

```

My goal is take some previous work that I did with invoke dynamic and make the reflection based predicate faster than the Predicate interface.


You can also filter with static or non-static methods
```java

        List<Employee> filtered = filterBy(list, ListsTest.class, "filterBySalary");
        ...

        List<Employee> filtered = filterBy(list, this, "filterBySalaryMethod");
```

Also don't forget that Boon ships with a full in-memory query engine that is actually faster than the predicate based filters.

```java
      List<Employee> filtered = query( list, gt("salary", 150) );
```

Learn more about the Boon data repo here:

http://rick-hightower.blogspot.com/2013/11/what-if-java-collections-and-java.html


But I digress back to functional framework:

The usual suspects are here:

```java
        ...

        //Reflection Mapper -- Convert Employee object into HRObject
        List<HRObject> wrap = (List<HRObject>) mapBy(list, new Object() {
           HRObject hr(Employee e) {return new HRObject(e);}
        });

        ...
        //Reflection static or non-static methods
        List<HRObject> wrap = (List<HRObject>) mapBy(list, ListsTest.class, "createHRO" );

        List<HRObject> wrap = (List<HRObject>) mapBy(list, this, "createHROMethod" );

        ...
        //Constructor mapping
        List<Employee> list = list(new Employee("Bob"), new Employee("Sally"));
        List<HRObject> wrap = wrap(HRObject.class, list);
        ...


        //
        List<Employee> list =  list(  new Employee("Bob"), new Employee("Sally"));
        List<HRObject> wrap =  mapBy( list, new Function<Employee, HRObject>() {
            @Override
            public HRObject apply(Employee employee) {
                return new HRObject(employee);
            }
        });


```

Here is one you don't see much in other Java functional frameworks:

```java

    @Test
    public void reduce() {
      long sum =  (int) reduceBy(Lists.list(1,2,3,4,5,6,7,8), new Object() {
          int sum(int s, int b) {return s+b;}
      });

      boolean ok = sum == 36 || die();
      puts (sum);



      sum =  (long) reduceBy(new Integer[]{1,2,3,4,5,6,7,8}, new Object() {
            long sum(long s, int b) {return s+b;}
      });

      ok &= sum == 36 || die();



      sum =  (long) reduceBy(new int[]{1,2,3,4,5,6,7,8}, new Object() {
            long sum(long s, int b) {return s+b;}
      });

      ok &= sum == 36 || die();


       sum =   (long) reduceBy(Lists.list(1,2,3,4,5,6,7,8), new Reducer<Integer, Integer>() {
            @Override
            public Integer apply(Integer sum, Integer v) {
                return sum == null ? v : sum + v;
            }
        }).longValue();


    }

```

EasyJava (framework that I wrote as an experiment) had _**currying**_ and all sorts of wild stuff, so I might port some of that here. Boon is a refined version of EasyJava. EasyJava still has many more features but no tests. Boon has tests and docs. EasyJava was my experiment. Boon is my delivery. I might not add currying. Let me know.

Speed
====


```
Static reflection 3724 
reflection 3792 
wrap 3900 
java for loop 3286 
anon reflection 3407 
Function 2641 
```

The anonymous inner class for a function is actually faster than a for loop for the example given.
Yeah... it is fast!

```java
 public static void main (String... args) {


        long start;
        long stop;
        List<HRObject> wrap;
        List<Employee> list = Lists.list(new Employee("Bob"), new Employee("Sally"));
        ListsTest obj = new ListsTest();

        for (int index = 0; index < 2_000_000; index++) {

            list.add(new Employee("TEST" + index));
        }


        Object function = new Object() {
            final HRObject hr(Employee e) {return new HRObject(e);}
        };


        for (int index = 0; index < 100; index++) {
            wrap = (List<HRObject>) Lists.mapBy(list, function);
            fakeCall(wrap);
        }

        for (int index = 0; index < 100; index++) {
            wrap = (List<HRObject>) Lists.mapBy(list, ListsTest.class, "createHRO" );
            fakeCall(wrap);
        }

        for (int index = 0; index < 100; index++) {
            wrap = (List<HRObject>) Lists.mapBy(list, obj, "createHROMethod" );
            fakeCall(wrap);
        }

        for (int index = 0; index < 100; index++) {
            wrap = (List<HRObject>) Lists.mapBy(list, function);
            fakeCall(wrap);
        }







        start = System.currentTimeMillis();
        for (int index = 0; index < 100; index++) {
             wrap = (List<HRObject>) Lists.mapBy(list, ListsTest.class, "createHRO" );
            fakeCall(wrap);
        }
        stop = System.currentTimeMillis();
        puts ("Static reflection", (stop - start));


        start = System.currentTimeMillis();
        for (int index = 0; index < 100; index++) {
            wrap = (List<HRObject>) Lists.mapBy(list, obj, "createHROMethod" );
            fakeCall(wrap);
        }
        stop = System.currentTimeMillis();
        puts ("reflection", (stop - start));


        start = System.currentTimeMillis();
        for (int index = 0; index < 100; index++) {
            wrap = Lists.wrap(HRObject.class, list );
            fakeCall(wrap);
        }
        stop = System.currentTimeMillis();
        puts ("wrap", (stop - start));


        start = System.currentTimeMillis();
        for (int index = 0; index < 100; index++) {
            wrap = new ArrayList(20);

            for (Employee employee : list) {

                wrap.add(new HRObject(employee));
            }
            fakeCall(wrap);
        }
        stop = System.currentTimeMillis();
        puts ("java for loop", (stop - start) );


        start = System.currentTimeMillis();
        for (int index = 0; index < 100; index++) {
            wrap = (List<HRObject>) Lists.mapBy(list, function);
            fakeCall(wrap);
        }
        stop = System.currentTimeMillis();
        puts ("anon reflection", (stop - start) );



        start = System.currentTimeMillis();
        for (int index = 0; index < 100; index++) {
            wrap =  Lists.mapBy(list, new Function<Employee, HRObject>() {
                @Override
                public HRObject apply(Employee employee) {
                    return new HRObject(employee);
                }
            });
            fakeCall(wrap);
        }
        stop = System.currentTimeMillis();
        puts ("Function", (stop - start) );



    }

```

Thoughts
===

Thoughts? Write me at richard high tower AT g mail dot c-o-m (Rick Hightower).

Further Reading:
===

If you are new to boon start here: 

* [Java Boon Byte Buffer Builder](https://github.com/RichardHightower/boon/wiki/Boon's-Byte-Buffer-Builder)
* [Java Boon Slice Notation](https://github.com/RichardHightower/boon/wiki/Boon-Slice-Notation)
* [Java Boon Slice's work with TreeSets](https://github.com/RichardHightower/boon/wiki/Sets-and-Slice-Notation-for-Java-Boon!)
* [Java Boon Description](https://github.com/RichardHightower/boon/wiki)
* [More...](https://github.com/RichardHightower/boon/wiki/_pages)
* [Boon Home](https://github.com/RichardHightower/boon/wiki)
* [Boon Source](https://github.com/RichardHightower/boon/wiki)
* [Introducing Boon October 2013](http://rick-hightower.blogspot.com/2013/10/introducing-boon-for-java.html)
* [Java Slice Notation](http://rick-hightower.blogspot.com/2013/10/java-slice-notation-to-split-up-strings.html)
* [What if Java collections were easy to search and sort?](http://rick-hightower.blogspot.com/2013/11/what-if-java-collections-and-java.html)
* [Boon HTTP utils](http://rick-hightower.blogspot.com/2013/11/stackoverflow-question-on-posting-http.html)
* [Boon Java JSON parser Benchmarks or hell yeah JSON parsing is damn fast!](http://rick-hightower.blogspot.com/2013/11/benchmark-for-json-parsing-boon-scores.html)
* [Boon JSON parser is really damn fast! Part II](http://rick-hightower.blogspot.com/2013/12/boon-fastest-way-to-turn-json-into.html)
* [Boon JSON parser Round III now just not fast as but much faster than other Java JSON parsers](http://rick-hightower.blogspot.com/2013/12/here-we-go-again-latest-round-of.html)
* [Boon World's fastest Java JSON parser Round IV from fast to blazing to rocket fuel aka Braggers going to brag](http://rick-hightower.blogspot.com/2013/12/worlds-fastest-json-parser.html)
* [Boon gets adopted by JSON Path as the default Java JSON parser](http://rick-hightower.blogspot.com/2013/12/jsonpath-decides-boon-is-fastest-way-to.html)
* [Boon graphics showing just how fast Boon JSON parsing is - about 50% to 200% faster than the graphs shown here now so wicked fast became wickeder - just got sick of making graphics](http://rick-hightower.blogspot.com/2013/12/boon-json-parser-seems-to-be-fastest.html)
* [10 minute guide to Boon JSON parsing after I added @JsonIgnore, @JsonProperty, @JsonView, @Exposes, etc.](http://rick-hightower.blogspot.com/2014/01/boon-json-in-five-minutes-faster-json.html)
* [Hightower speaks to the master of Java JSON parsing, the king of speed The COW TOWN CODER!](http://rick-hightower.blogspot.com/2014/01/boon-jackson-discussion-between.html)
* [Boon provides easy Java objects from lists, from maps and from JSON.](http://rick-hightower.blogspot.com/2014/02/boon-fromlist-frommap-and-fromjson.html)


Why Boon?
====
Easily read in files into lines or a giant string with one method call.
Works with files, URLs, class-path, etc. Boon IO support will surprise you how easy it is.
Boon has Slice notation for dealing with Strings, Lists, primitive arrays, Tree Maps, etc.
If you are from Groovy land, Ruby land, Python land, or whatever land, and you have to use
Java then Boon might give you some relief from API bloat. 
If you are like me, and you like to use Java, then Boon is for you too.
Boon lets Java be Java, but adds the missing productive APIs from Python, Ruby, and Groovy.
Boon may not be Ruby or Groovy, but its a real Boon to Java development.

Core Boon Philosophy
===
Core Boon will never have any dependencies.
It will always be able to run as a single jar.
This is not just NIH, but it is partly.
My view of what Java needs is more inline with what Python, Ruby and Groovy provide.
Boon is an addition on top of the JVM to make up the difference between the harder to use APIs that come with Java and the types of utilities that are built into Ruby, Python, PHP, Groovy etc. 
Boon is a Java centric view of those libs. 
The vision of Boon and the current implementation is really far apart.


===

Contact Info


[blog](http://rick-hightower.blogspot.com/)|[twitter](https://twitter.com/RickHigh|[infoq]http://www.infoq.com/author/Rick-Hightower|[stackoverflow](http://stackoverflow.com/users/2876739/rickhigh)|[java lobby](http://java.dzone.com/users/rhightower)|Other | richard high tower AT g mail dot c-o-m (Rick Hightower)|[work](http://www.mammatustech.com/)|[cloud](http://cloud.mammatustech.com/)|[nosql](http://nosql.mammatustech.com/)