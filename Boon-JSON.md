Boon has JSON support.

This is a very early version of the JSON docs.

I think what you really want is here:

https://github.com/RichardHightower/boon/wiki/Boon-JSON-in-five-minutes


Boon JSON support is fast and flexible. 

```

Benchmark                                    Mode Thr     Count  Sec         Mean   Mean error    Units

i.g.j.s.BoonSerializer.roundTriper          thrpt   8         4    1   442410.617    10370.558    ops/s


i.g.j.s.JacksonSerializer.roundTriper       thrpt   8         4    1   183792.721    95187.259    ops/s



i.g.j.s.BoonSerializer.serializeSmall       thrpt   8         4    1   735688.146    12604.568    ops/s

i.g.j.s.JacksonSerializer.serializeSmall    thrpt   8         4    1   493650.013   447762.556    ops/s

```

See some test results here for general JSON parse speed:
http://rick-hightower.blogspot.com/2013/12/boon-json-parser-seems-to-be-fastest.html


The Factory allows you to override serialization per property, per type, and also override property filtering.

```
        final JsonSerializer serializer = new JsonSerializerFactory()
                      .addFilter(...)
                      .addPropertySerializer(...)
                      .addTypeSerializer(...).create();
```

Most users will be able to use the serializer as follows:
```
        final JsonSerializer serializer = new JsonSerializerFactory().create();

```

To customize which properties are sent out you can register a property filter as follows:
 
```
factory.addFilter ( new Function<FieldSerializationData, Boolean> () {
            @Override
            public Boolean apply ( FieldSerializationData fieldSerializationData ) {
                if (fieldSerializationData.fieldName.equals (  "ignoreMe3" ) ) {
                    return true;
                } else {
                    return false;
                }
            }
        } )
```

To customize how a property is sent out you can register a property serializer as follows:
```
factory.addPropertySerializer ( new Function<FieldSerializationData, Boolean> () {
            @Override
            public Boolean apply ( FieldSerializationData fieldSerializationData ) {

                if ( fieldSerializationData.type.equals ( long.class ) &&
                        fieldSerializationData.fieldName.endsWith ( "Date" ) ) {

                    Date date = Conversions.toDate ( fieldSerializationData.value );

                    final String jsonDateString = Dates.jsonDate ( date );

                    fieldSerializationData.output.add ( jsonDateString);
                    return true;
                } else {
                    return false;
                }

            }
        } )
```
To customize how a type is written to the output stream, you can add a type serializer as follows:
```
factory.addTypeSerializer ( FooBasket.class, new Function<ObjectSerializationData, Boolean> () {
            @Override
            public Boolean apply ( ObjectSerializationData objectSerializationData ) {
                objectSerializationData.output.add("[\"wiki\",\"wiki\",\"wiki\"]");
                return true;
            }
        } )

```
Boon supports the annotations JsonIgnore, JsonInclude and JsonIgnoreProperties.

Here is a sample POJO you can write out to a JSON String:

```
...

import java.math.BigDecimal;
import java.math.BigInteger;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;

@JsonIgnoreProperties ("ignoreMe2")
public class AllTypes {



    String ignoreMe3;

    String ignoreMe2;

    int myInt;
    boolean myBoolean;
    short myShort;
    long myLong;
    String string;
    String string2;
    BigDecimal bigDecimal;
    BigInteger bigInteger;
    Date date;

    float myFloat;
    double myDouble;
    byte myByte;

    FooEnum foo;
    FooEnum bar;

    @JsonIgnore
    String ingnoreMe;


    long someDate = new Date (  ).getTime ();


    FooBasket fooBasket = new FooBasket ();

    AllTypes allType;

    List<AllTypes> allTypes = new ArrayList<> (  );


    public String getString2 () {
        return string2;
    }

    public void setString2 ( String string2 ) {
        this.string2 = string2;
    }

    public List<AllTypes> getAllTypes () {
        return allTypes;
    }

    public void setAllTypes ( List<AllTypes> allTypes ) {
        this.allTypes = allTypes;
    }

    public AllTypes getAllType () {
        return allType;
    }

    public void setAllType ( AllTypes allType ) {
        this.allType = allType;
    }

    public byte getMyByte () {
        return myByte;
    }

    public void setMyByte ( byte myByte ) {
        this.myByte = myByte;
    }

    public int getMyInt () {
        return myInt;
    }

    public void setMyInt ( int myInt ) {
        this.myInt = myInt;
    }

    public boolean isMyBoolean () {
        return myBoolean;
    }

    public void setMyBoolean ( boolean myBoolean ) {
        this.myBoolean = myBoolean;
    }

    public short getMyShort () {
        return myShort;
    }

    public void setMyShort ( short myShort ) {
        this.myShort = myShort;
    }

    public long getMyLong () {
        return myLong;
    }

    public void setMyLong ( long myLong ) {
        this.myLong = myLong;
    }

    public String getString () {
        return string;
    }

    public void setString ( String string ) {
        this.string = string;
    }


    public float getMyFloat () {
        return myFloat;
    }

    public void setMyFloat ( float myFloat ) {
        this.myFloat = myFloat;
    }

    public double getMyDouble () {
        return myDouble;
    }

    public void setMyDouble ( double myDouble ) {
        this.myDouble = myDouble;
    }


    public BigDecimal getBigDecimal () {
        return bigDecimal;
    }

    public void setBigDecimal ( BigDecimal bigDecimal ) {
        this.bigDecimal = bigDecimal;
    }

    public BigInteger getBigInteger () {
        return bigInteger;
    }

    public void setBigInteger ( BigInteger bigInteger ) {
        this.bigInteger = bigInteger;
    }


    public Date getDate () {
        return date;
    }

    public void setDate ( Date date ) {
        this.date = date;
    }


    public FooEnum getFoo () {
        return foo;
    }

    public void setFoo ( FooEnum foo ) {
        this.foo = foo;
    }

    public FooEnum getBar () {
        return bar;
    }

    public void setBar ( FooEnum bar ) {
        this.bar = bar;
    }
...
}

```

Here is some sample code to write and the read this object:

```
        AllTypes foo = new AllTypes ();
        foo.setDate ( new Date() );
        foo.setBar ( FooEnum.BAR );
        foo.setFoo ( FooEnum.FOO );
        foo.setString ( "Hi Mom" );

        JsonSerializer serializer = new JsonSerializerFactory().create();

        String json = serializer.serialize ( foo ).toString ();

```

To read the JSON String back, you need the following:

```
        JsonParser parser = new JsonParserFactory().create();
        AllTypes testMe = jsonParser.parse( AllTypes.class, json);

```

JsonParsers and JsonSerializers are stateful, and will reuse output buffers for speed. 
You can hold on to them and reuse them as long as you make sure they are only accessed by one thread at a time. 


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


