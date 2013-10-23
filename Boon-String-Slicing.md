[Boon Home](https://github.com/RichardHightower/boon/wiki) | [Boon Source](https://github.com/RichardHightower/boon/wiki) | [If you are new to boon, you might want to start here](https://github.com/RichardHightower/boon/wiki). 
Simple opinionated Java for the novice to expert level Java Programmer.
**Low Ceremony. High Productivity. A real boon to Java to developers!**


Java Boon - Java String Slicing
===

#### Many languages have slice notation (Ruby, Groovy and Python). Boon adds this to Java Strings ####



**Here are some examples of Boon Java String Slicing**
```java



        String letters = "abcd";

        boolean worked = true;

        worked &=

                idx(letters, 0)  == 'a'
                        || die("0 index is equal to a");



        worked &=

                idx(letters, -1)  == 'd'
                        || die("-1 index is equal to a");

```

Another way to express idx(letters, -1)  == 'd' is idx(letters, letters.length() - 1) == 'd'!

I prefer the shorter way!


```java

        worked &=

                idx(letters, letters.length() - 1) == 'd'
                         || die("another way to express what the -1 means");


        //We can modify too
        letters = idx(letters, 1, 'z');

        worked &=

                idx(letters, 1) == 'z'
                        || die("Set the 1 index of letters to 'z'");


        worked &= (
                in('a', letters) &&
                in('z', letters)
        ) || die("'z' is in letters and 'a' is in letters");

```

Slice Slice Baby!

```java
        letters = "abcd";

        worked &=
                slc(letters, 0, 2).equals("ab")
                    || die("index 0 through index 2 is equal to 'ab'");



        worked &=
                slc(letters, 1, -1).equals("bc")
                        || die("index 1 through index (length -1) is equal to 'bc'");


        worked &=
                slcEnd(letters, -2).equals("ab")
                        || die("Slice of the end of the string!");


        worked &=
                slcEnd(letters, 2).equals("ab")
                        || die("Vanilla Slice Slice baby!");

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