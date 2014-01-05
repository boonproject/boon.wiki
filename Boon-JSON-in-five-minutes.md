Processing model: Data Binding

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
