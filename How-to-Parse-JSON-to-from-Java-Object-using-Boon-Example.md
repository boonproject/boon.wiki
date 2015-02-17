In this example you will learn how to parse a JSON String to Java and  how to convert Java Object to JSON format using Boon. 

JSON, JavaScript Object notation, is an object notation. JSON is also valid JavaScript object notation. It is used as an interchange format. Because it is small and compact, it is often used in place of XML. JSON is also featured prominently as a interchange format in Microservices due to its tolerant reader and promiscuous writer features. JSON is schema-less.

Java does not have any built-in support to parse JSON but there is a JSON JSR for parsing JSON so expect it soon. Java developers have choice when picking a JSON parsing lib: GSON, Jackson, JSON-simple, and of course Boon which also is the built-in parser for Groovy and is a standalone project focusing on reflection, JSON path, object querying and more.  

Boon in a very high performance, JSON parsing library. It has no external dependency and solely depends on the JDK. 

It is also powerful and provides full binding support for common JDK classes as well as any Java Bean class, e.g. Player in our case. It also provides data binding for Java Collection classes e.g. Map as well Enum.


Let's get started. 


Boon Library

The complete Boon library consists of 1 jar file that are used for many diffident operation. I am going to assume that you use maven, gradle, or their ilk. 

```java
<dependency>
    <groupId>io.fastjson</groupId>
    <artifactId>boon</artifactId>
    <version>0.31</version>
</dependency>
```



## You DO NOT need Default Constructor in Your Bean Class

When I first run my program, it just worked because I used Boon damn it.

## Converting an object to JSON
```java

        Player kevin = new Player("Kevin", "Cricket", 32, 221, 
                          new int[]{33, 66, 78, 21, 9, 200});
        final String json = toJson(kevin);

        puts("JSON", json);

```

#### Reading an object from JSON
```java

        Player somePlayer = fromJson(json, Player.class);
        
        puts("They are equal", somePlayer.equals(kevin));

```

```output
JSON {"name":"Kevin","sport":"Cricket",
       "age":32,"id":221,"lastScores":[33,66,78,21,9,200]} 
They are equal true 
```

