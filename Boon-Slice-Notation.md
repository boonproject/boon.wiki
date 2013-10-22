[Boon Home](https://github.com/RichardHightower/boon/wiki) | [Boon Source](https://github.com/RichardHightower/boon/wiki) | [If you are new to boon, you might want to start here](https://github.com/RichardHightower/boon/wiki). 


Java Boon - Boon Slice Notation
====

Simple opinionated Java for the novice to expert level Java Programmer.
**Low Ceremony. High Productivity. A real boon to Java to developers!**



Many languages have slice notation (Ruby, Groovy and Python). Boon adds this to Java.
=====


Boon Slice Notation
===
Boon has three **slc** operators: **slc**, **slc** (start only), and **slcEnd**.

With Boon you can slice strings, arrays (primitive and generic), lists, sets, tree sets, tree map's and more.

The boon slice operators works like _Python/Ruby_ slice notation:

Ruby
``` ruby
    arr = [1, 2, 3, 4, 5, 6]
    arr[2]    #=> 3
    arr[-3]   #=> 4
    arr[2, 3] #=> [3, 4, 5]
    arr[1..4] #=> [2, 3, 4, 5]
```

Python
``` python
    string = "foo bar" 
    string [0:3]  #'foo'
    string [-3:7] #'bar'
```

What follows is derived from an excellent write up on [Python's slice notation](http://stackoverflow.com/questions/509211/pythons-slice-notation):


The basics of slice notations are as follows:

**Python Slice Notation**     
```python
           a[ index ]       # index of item
           a[ start : end ] # items start through end-1
           a[ start : ]     # items start through the rest of the array
           a[ : end ]       # items from the beginning through end-1
           a[ : ]           # a copy of the whole array
```

Java Slice Notation as follows using Boon:

```java
            idx( index )         // index of item
            slc( a, start, end ) // items start through end-1
            slc( a, start )      // items start through the rest of the array
            slcEnd( a, end )     // items from the beginning through end-1
            copy( a )            // a copy of the whole array
```


* **slc** stands for **slice**
* **idx** stands for **index**
* **slcEnd** stands for end **slice**.
* **copy** stands for well, err, um **copy** of course


The key point to remember is that the **end** value represents the
first value that is not in the selected slice. So, the difference
between end and start is the number of elements selected.

The other feature is that **start** or **end** may be a
negative number, which means it counts from the end of the
array instead of the beginning. Thus:

**Python slice notation with negative index**
```python
               a[ -1 ]    # last item in the array
               a[ -2: ]   # last two items in the array
               a[ :-2 ]   # everything except the last two items

```
   
**Java negative index**

```java
               idx   ( a, -1)     # last item in the array
               slc   ( -2 )       # last two items in the array
               slcEnd( -2 )       # everything except the last two items
```

Python and Boon are kind to the programmer if there are fewer items than you ask for. _Python_ does not allow you to go out of bounds, if you do it returns at worse an empty list. _Boon_ follows this tradition, but provides an option to get exception for out of bounds. In _Python_ and _Boon_, if you go to far, you get the length, if you try to go under 0 you get 0 (under 0 after calculation).  Conversely, Ruby gives you a null pointer (Nil). Boon copies Python style as one of the goals of Boon is to avoid ever returning null (you get an exception, Option). (_Boon_ has second operator called **zlc** which throws an out of bounds index exception, but most people should use slc.)

For example, if you ask for **slcEnd(a, -2)** (a[:-2]) and **a** only contains one element, you get an empty list instead of an error. Sometimes you would prefer the error, and with Boon you have that option.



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


Why Boon
====
Easily read in files into lines or a giant string with one method call.
Boon has Slice notation for dealing with Strings, Lists, primitive arrays, etc.
If you are from Groovy land, Ruby land, Python land, or whatever land, and you have to use
Java then Boon might give you some relief. If you are like me, and you like to use Java,
then Boon is for you too.

Core Boon Philosophy
===
Core Boon will never have any dependencies.
It will always be able to run as a single jar.


===

Contact Info


[blog](http://rick-hightower.blogspot.com/)|[twitter](https://twitter.com/RickHigh|[infoq]http://www.infoq.com/author/Rick-Hightower|[stackoverflow](http://stackoverflow.com/users/2876739/rickhigh)|[java lobby](http://java.dzone.com/users/rhightower)|Other | richard high tower AT g mail dot c-o-m (Rick Hightower)|[work](http://www.mammatustech.com/)|[cloud](http://cloud.mammatustech.com/)|[nosql](http://nosql.mammatustech.com/)