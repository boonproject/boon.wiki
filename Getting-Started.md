# Do you know how to use Java and you just want the jar file?

Here is the jar file:
http://richardhightower.github.io/site/releases/0.1/boon.jar


Drop the jar file into your project and follow the examples in the wiki.



# Do you know how to use maven and git?

    We have releases and snapshots here:

    http://richardhightower.github.io/site/releases/mvn/repo/


Just add this to your pom.xml:

```
      <repositories>
        <repository>
          <id>boon</id>
          <url>http://richardhightower.github.io/site/releases/mvn/repo/</url>
          <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </repository>
      </repositories>
    ...
    <dependency>
         <groupId>org.boon</groupId>
         <artifactId>boon</artifactId>
         <version>0.1</version>
    </dependency>
```

If you prefer to build, then do this:


    $ git clone https://github.com/RichardHightower/boon.git
    $ cd boon
    $ mvn clean install


Add the following dependency

    <dependency>
         <groupId>org.boon</groupId>
         <artifactId>boon</artifactId>
         <version>0.2-SNAPSHOT</version>
    </dependency>


To work with the now defunct JDK 7 branch (master is now JDK 7)
```
$ git clone -b JDK7 https://github.com/RichardHightower/boon.git boonJDK7
$ cd boonJD7
$ mvn clean install
```
Warning the name of the artifactid is boonJDK7 for branch JDK7.


**GOLDEN BRANCH**
To work with the stable (build works, and a fresh git pull was done to verify it):


```
$ git clone -b golden https://github.com/RichardHightower/boon.git boonGold
$ cd boonGold
$ mvn clean install
```


### Last build test


```
$ git clone https://github.com/RichardHightower/boon.git boon
Cloning into 'boon'...
remote: Counting objects: 2011, done.
remote: Compressing objects: 100% (761/761), done.
remote: Total 2011 (delta 706), reused 1982 (delta 677)
Receiving objects: 100% (2011/2011), 865.56 KiB | 440.00 KiB/s, done.
Resolving deltas: 100% (706/706), done.
Checking connectivity... done

$ cd boon
$ setjdk 1.7
java version "1.7.0_45"
Java(TM) SE Runtime Environment (build 1.7.0_45-b18)
Java HotSpot(TM) 64-Bit Server VM (build 24.45-b08, mixed mode)

$ mvn clean install
...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 14.667s
[INFO] Finished at: Sun Nov 03 13:57:29 PST 2013
[INFO] Final Memory: 15M/253M
[INFO] ------------------------------------------------------------------------


```

We have tried to keep it ported to windows, but we don't always test.
It worked with Windows as of November 1st, 2013.
You can opt to skip tests. The tests that fail under windows are the I/O tests
due to C:\\ stuff. They should be fixed. The fix is just to get them to compile
under Windows. The auto path-ing can/should and does fail under Windows.
Essentially there are features that are only meant for Unix.