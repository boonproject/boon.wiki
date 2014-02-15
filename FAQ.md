### What are the goals of Boon?

The main goal of Boon is to reduce the productivity delta between 
Java and Python/Groovy/Ruby. The idea is to just create a lower ceremony APIs. 
Less Java like APIs, and more getting things done quickly APIs.
If reading a file takes one line of code in Ruby/Python/Groovy, then it will also in Java.
If slice notation is part of those language, then Boon will have it to.

Part of this is to make lists, maps, and sets feel like they are part of the core language instead of APIs.
This includes mimicking map literals, list literals, and set literals.

Boon is a Java celebration. Boon is pro Java. 

Reflection, collections, invoke dynamic, unsafe access, slice notation, 
string manipulation, conversion, validation, universal methods,
XPath like queries for objects, SQL like queries for objects, etc. 

These are areas where Boon will focus.

### Do you plan on integrating with Guava?

No. Boon plans on competing with Guava.
Boon will have its own collection libs.
Boon has a collection query language already.
It is still Alpha but it is already useable.
Expects some articles shortly.
It is a merger of DataRepo.
https://github.com/RichardHightower/datarepo

This is not to say that you can't use Boon and Guava
on the same project because you can.

Also Boon works with Sets, Lists, etc. so it is compatible
with Guava.

It is to say, that Boon and Guava have different design goals.
We would rather do Boon stuff than integration.

### Do you plan on integrating with Spring / CDI / Guice / Struts / Wicket / etc.?

No. No. No. No. No.
Spring is a nice integration library that marries disparate frameworks into a cohesive set.
Boon is the polar opposite. 
Core Boon has a no dependencies except the JDK mantra.

Boon is a lib. You can use it with Guice, Struts, Spring, CDI, etc., but
it will never have dependencies to any of those.

Also, a lightweight _**non-byte-code-manipulation**_ injection framework is on the roadmap.

### How do you feel about annotations?

Boon will be compatible with annotations, but never require them.
We don't believe in runtime annotations where the annotations 
tie your code to a particular framework.

### Will you integrate with Hibernate or JPA?

No. We might have our own lightweight weight ORM (no session / stateless), but
we will never integrate with Hibernate or JPA.

### Do you not like Hibernate, Spring, Guice, etc.?

We do like them. Boon is not an integration lib. 
Boon is a drop-a-jar-file-into-your-project-and-start-using-our-lib lib.


### Do you plan on integrating with Jackson?

No. Boon has its own JSON parser and we plan on doing 
JSON serialization as well as a new binary format that is similar 
to Hessian, Avro, ProtocolBufs, but simpler and easier to port.

We also plan on creating a custom configuration format that is not
XML, and not JSON. It is just for Java configuration, and DI.

Isn't Jackson faster? It might be. It also might have more features.
Our plan is to be faster than Jackson. But, we have bigger fish to fry at 
the moment.

Boon wants to have the fastest JSON parser and JSON serializer/deserializer.

## Does boon have a web framework?

No. It is on the roadmap. 

Boon wants to have the lightest weight, all-Java, fastest, web framework.

Boon favors Vert.x over Java EE. 


## Why do you use such short method names?
We don't. Well we do but only for universal methods.

Universal methods are like operators. Think of the method **idx** as the universal getter/setter.

**idx** is an operator that means index of.

**len** is an operator that means length of.

**slc** is an operator that means slice of.

You can use **len**, **idx**, and **slc** with collections, maps, Java Beans, etc.

## Does boon have a string manipulation lib?

Yes. There is **org.boon.Str** (slice notion, universal methods, common String methods), 
**org.boon.StringScanner**, and **org.boon.core.Conversions**. 

We have a lib that does byte searching, char searching and string searching.
We try to do our searching as close to the metal as possible for speed, and to avoid 
copying large arrays around.

Our plan is to have the best, fastest search / string manipulation lib that
really reduces copies of arrays. 

We have our own **ByteScanner**, **CharScanner**, and **StringScanner**.

**ByteScanner**:

        byte[] letters =
                bytes("This is a string ");


        byte[][] splitted = ByteScanner.split(letters, ' ');


        assertEquals (
                4,
                splitted.length
        );

        assertArrayEquals (
                bytes("This"),
                splitted[0]
        );
       ...

**CharScanner**:


        char[] letters =
                chars("This is a string ");


        char[][] splitted = CharScanner.split(letters, ' ');


        assertEquals (
                4,
                splitted.length
        );

        assertArrayEquals (
                chars("This"),
                splitted[0]
        );

There is a **StringScanner** too.

We also have our own **CharBuf**, and **ByteBuf** to reduce copies 
of arrays, and to make dealing with bytes and char arrays easier.

## Does boon have a validation framework?

Not yet. But we plan on merging the validation / conversion framework 
from Crank. 

## Does Boon have a Criteria API?

Yes, but currently it just works against collections.
See https://github.com/RichardHightower/datarepo

We plan (sometime way in the future) to support 
queries against SQL and JMX.

## Does Boon have a REST framework?

No but it will.
This will be a separate project.


## What are the priorities?

1. Get core done and up to 90% plus code coverage
2. Core includes string manipulation, JSON parsing, JSON serialization, slice notation, universal methods, I/O utilities, Conversions utils, reflection, process management, configuration, benchmarking framework, JMX, templating, expressions in strings, scheduler, etc. 
3. Document and promote the core. 
4. Should be feature compatible with base Groovy/Python/Ruby string manipulation, slice notation and dynamic objects (as much as possible), process management, and I/O.
5. Performance tuning. When Boon does something. It should always strive to be the fastest and easier to use. 

The first five items go on in parallel for some time.


1. Write a logging framework that adds log4j features (formatting) to standard JDK w/o depending on any libs. Output to log4j, standard logging w/o compile time dependencies (using invoke dynamic) (Feb 2014)
2. Lightweight easy-to-use, no-byte-code manipulation DI framework, no annotations required (March 2014)
3. REST framework, no annotations required, no dependencies, easy to configure, FAST! This one will integrate with Servlet API (Jetty), Vert.x, as well as its own. 100% JSON. No XML. JSON invocation. (April 2014)
4. Boon universal object serialization format similar to Avro, Hessian, Thrift, and Google protocol Bufs (May 2014). Port this to Ruby, Python, PHP, and create tons, and tons of documentation so it is really easy to use.
Find more details on what I am thinking on this subject at: http://rick-hightower.blogspot.com/2013/10/dreaming-about-boon-object.html
5. Get Criteria API to work against SQL (lists, maps only). 
6. Create SQL serialization/deserialization framework.



## Do you dislike Java EE and/or Spring?

No. But we think they are a bit bloated, and complicated. 

Boon is also looking at what is out there now, 
and deciding what is worth keeping, and if we can improve.

You can use Boon with them. Boon does not compete against them.


## Why Boon?

I want my programming life to be easier so I can focus on providing value instead of screwing around with 50 or so dependencies or a super complicated API, high ceremony API. 


## What things does Boon try to avoid?

XML. Annotations. Java EE.

They all have there place but Boon will not have nothing to do with any of them. 

## Do you dislike Ruby?

Sometimes. I like strongly typed languages.


## Why not write this in Scala?

We prefer Java.


## Why not write this in Groovy?

We like Groovy. Groovy already has this stuff in it.
Groovy is its own language so it is not confined like Boon is.
Groovy extends the Java language to make JVM development easier.
Boon writes an easy-to-use set of Java APIs to make JVM development easier.
Boon will try to do Groovy like things with the confines of Java syntax.


## Why not just use Apache Lang and Apache I/O?

Go ahead. More power to you.

Those are great tools.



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

