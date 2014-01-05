## Processing model: Data Binding

Boon mainly focuses on data binding and index overlay. The final interface is always about data binding as it is the most convenient one to use. Data binding allows for conversion between JSON data and Java objects. 

There is no public tree model in Boon JSON. The end users view is always a data binding view. 

The ObjectMapper enables Data binding and is built on top of the _**JsonParser**_ and _**JsonSerializer**_ APIs, and mimics the Jackson API, which is the most popular Java JSON serializer/parser. 


You can do simple data binding that only uses standard JDK container types (List, Maps) and scalar types (String, Boolean, Number, nulls). There is even a low-level API that can do wrapper-less (no auto-boxing) primitive arrays. You can also do full data binding that can use full range of Java types including "POJOs" (Plain Old Java Objects) such as Java Beans. Both can be used via the all-powerful ObjectMapper interface.

## Serialization

Serialization is achieved by:

```
        ObjectMapper mapper =  ObjectMapperFactory.create();
        mapper.writeValue(dst, myBean); // where 'dst' can be File, OutputStream or Writer
```

## Full Data Binding

When using full data binding, deserialization type must be fully specified as something other than Object.class. For example:

```
  MyBean value = mapper.readValue(src, MyBean.class); // 'src' can be File, InputStream, Reader, String
```

The main complication is handling of Generic types: if they are used, one has to use the two argument version of **_readValue_** to work around Java Type Erasure:

```
  List<MyBean> beans = mapper.readValue(src, List.class, MyBean.class);

```

## "Simple" Data Binding

As mentioned above, simple here just means that range of value types is limited to core JDK types. If this is acceptable, deserialization type can be simply defined as Object.class. This can apply at root level (for calls to ObjectMapper, as well as at lower level -- whatever value are declared to be of basic Object type will use Simple data binding. Simple like this:

```
        Object root = mapper.readValue(src, Object.class);
        Map<String,Object> rootAsMap =  mapper.readValue(src, Map.class);
```

# Complete code listing for tutorial

```
package org.boon.json;

import org.boon.Lists;

import java.io.File;
import java.util.List;
import java.util.Map;

import static org.boon.Boon.puts;

/**
 * Created by rick on 1/4/14.
 */
public class JsonTutorial {


    public static class MyBean {
        String name = "Rick";

        @Override
        public String toString() {
            return "MyBean{" +
                    "name='" + name + '\'' +
                    '}';
        }
    }

    public static void main (String... args) throws Exception {

        MyBean myBean = new MyBean();
        File dst = File.createTempFile("emp", ".json");

        ObjectMapper mapper =  ObjectMapperFactory.create();

        puts ("json string", mapper.writeValueAsString( myBean ));

        mapper.writeValue( dst, myBean ); // where 'dst' can be File, OutputStream or Writer


        File src = dst;
        MyBean value = mapper.readValue(src, MyBean.class); // 'src' can be File, InputStream, Reader, String



        //MyBean value = mapper.readValue(src, MyBean.class); // 'src' can be File, InputStream, Reader, String

        puts ("mybean", value);



        Object root = mapper.readValue(src, Object.class);
        Map<String,Object> rootAsMap =  mapper.readValue(src, Map.class);

        puts ("root", root);
        puts ("rootAsMap", rootAsMap);



        MyBean myBean1 = new MyBean(); myBean1.name = "Diana";
        MyBean myBean2 = new MyBean(); myBean2.name = "Rick";

        dst = File.createTempFile("empList", ".json");

        final List<MyBean> list = Lists.list( myBean1, myBean2 );

        puts ("json string", mapper.writeValueAsString( list ));

        mapper.writeValue( dst, list );

        src = dst;

        List<MyBean> beans = mapper.readValue(src, List.class, MyBean.class);

        puts ("mybeans", beans);





    }
}

```

Output from the above listing:

```
json string {"name":"Rick"} 
mybean MyBean{name='Rick'} 
root {name=Rick} 
rootAsMap {name=Rick} 
json string [{"name":"Diana"},{"name":"Rick"}] 
mybeans [MyBean{name='Diana'}, MyBean{name='Rick'}] 
```


Examples

Full Data Binding (POJO) Example

Boon's ObjectMapper "just works" for mapping JSON data into plain old Java objects ("POJOs"). For example, given JSON data:

```
{
    "gender": "MALE",
    "name": {
        "first": "Richard",
        "last": "Hightower"
    },
    "verified": true
}
```

To create the above JSON file, you could serialize this Java POJO:

```
    public class User {
        public enum Gender { MALE, FEMALE };

        public static class Name {
            private String first, last;

            public Name( String _first, String _last ) {
                this.first = _first;
                this.last = _last;
            }

            public String getFirst() { return first; }
            public String getLast() { return last; }

            public void setFirst(String s) { first = s; }
            public void setLast(String s) { last = s; }
        }

        private Gender gender;
        private Name name;
        private boolean isVerified;

        public Name getName() { return name; }
        public boolean isVerified() { return isVerified; }
        public Gender getGender() { return gender; }

        public void setName(Name n) { name = n; }
        public void setVerified(boolean b) { isVerified = b; }
        public void setGender(Gender g) { gender = g; }
    }
```

To produce the above JSON, you can create a serialize User as follows:

```
        ObjectMapper mapper =  ObjectMapperFactory.create();

        User user = new User();
        user.setGender( User.Gender.MALE );
        user.setName(new User.Name("Richard", "Hightower"));
        user.setVerified( true );

        puts ( mapper.writeValueAsString( user ) );

```

This JSON gets produced:
```
{
    "gender": "MALE",
    "name": {
        "first": "Richard",
        "last": "Hightower"
    },
    "verified": true
}
```

It is just as easy to read and write files:

Now to write/serialize and then read/deserialize this user to/fro to a file.

Write to a file:
```

        File file = File.createTempFile( "user", ".json" );

        mapper.writeValue( file, user );


```

Read from a file
```
        User userFromFile = mapper.readValue( file, User.class );

        puts ( userFromFile );


```

The _**puts**_ method is like _**System.out.println**_ of sorts and is part of Boon.

## Using Streams, Readers, Writers, etc.

Boon also works with Streams, Readers, Writers, etc.

Read from a inputStream using JDK 1.7 Files utility:
```
        Path path = Paths.get(file.toString());
        InputStream inputStream = Files.newInputStream(path);

        User userFromInput = mapper.readValue( inputStream, User.class );
        puts ( "userFromInput", userFromInput );

```

Read from a reader using JDK 1.7 Files utility:

```

        Reader reader = Files.newBufferedReader( path, StandardCharsets.UTF_8 );
        User userFromReader = mapper.readValue( reader, User.class );
        puts ( "userFromReader", userFromReader );

```

## Boon and REST

Boon ships with an IO library that makes it easy to read/write from URLs, and other file systems:

```
        User userFromURL = mapper.readValue( IO.read("http://fromsomewebsite/user.json"), User.class );
        puts ( "userFromURL", userFromURL );
```

Boon also makes making JSON calls to REST webservices easy as you can use Boon's HTTP utilities as follows:

```
         String results = HTTP.postJSON("http://foo.com/bar/add/user", mapper.writeValueAsString( user ) );
         AddUserResponse response = mapper.readValue( results, AddUserResponse.class );
```

Here is an example of getting a listing of users from a REST call:

```
         List <User> userList = mapper.readValue( HTTP.getJSON("http://foo.com/bar/user/listing"), 
                                            List.class, User.class );
```


