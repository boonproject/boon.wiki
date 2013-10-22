[If you are new to boon, you might want to start here](https://github.com/RichardHightower/boon). Boon is a opinionated, low ceremony Java framework.

Boon Slice Notation
===
Boon has three **slc** operators: **slc**, **slc** (start only), and **slcEnd**.

With Boon you can slice strings, arrays (primitve and generic), lists, sets, tree sets, tree map's and more.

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

What follows is derived from  [Python's slice notation](http://stackoverflow.com/questions/509211/pythons-slice-notation):



The basics of slice notations are as follows:
Python
     
```python
           a[ start : end ] # items start through end-1
           a[ start : ]     # items start through the rest of the array
           a[ : end ]       # items from the beginning through end-1
           a[ : ]           # a copy of the whole array
```

Boon would (Java based) is as follows:

```java
            slc( a, start, end ) // items start through end-1
            slc( a, start )      // items start through the rest of the array
            slcEnd( a, end )     // items from the beginning through end-1
            copy( a )            // a copy of the whole array
```

The key point to remember is that the :end value represents the
first value that is not in the selected slice. So, the difference
between end and start is the number of elements selected.

The other feature is that start or end may be a
negative number, which means it counts from the end of the
array instead of the beginning. Thus:

Python slice notation with negative index
```python
               a[ -1 ]    # last item in the array
               a[ -2: ]   # last two items in the array
               a[ :-2 ]   # everything except the last two items
```
   
Boon negative index

```java
               slc( a, -1)     # last item in the array
               slc( -2 )       # last two items in the array
               slcEnd( -2 )    # everything except the last two items
```

Python does not allow you to go out of bounds, if you do it returns at worse an empty list.
If you go to far, you get the length, if you try to go under 0 you get 0 (under 0 after calculation). 
Ruby gives you a null pointer (Nil). Boon copies Python style.
(I am considering adding a second operator called **ix** which throws an out of bounds index exception.)
Python and Boon are kind to the programmer if there are fewer items than you ask for.

For example, if you ask for a[:-2] and a only contains one element, you get an empty list instead of an error.
Sometimes you would prefer the error, so you have to be aware that this may happen.




Thoughts? Write me at richard high tower AT g mail dot c-o-m (Rick Hightower).

[If you are new to boon, you might want to start here](https://github.com/RichardHightower/boon). Boon is a opinionated, low ceremony Java framework.


Further Reading:
===

If you are new to boon start here: 

* [Java Boon Byte Buffer Builder](https://github.com/RichardHightower/boon/wiki/Boon's-Byte-Buffer-Builder)
* [Java Boon Slice Notation](https://github.com/RichardHightower/boon/wiki/Boon-Slice-Notation)
* [Java Boon Slice's work with TreeSets](https://github.com/RichardHightower/boon/wiki/Sets-and-Slice-Notation-for-Java-Boon!)
* [Java Boon Description](https://github.com/RichardHightower/boon/wiki)
* [More...](https://github.com/RichardHightower/boon/wiki/_pages)
