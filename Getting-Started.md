
# Do you know how to use Java and you just want the jar file?


http://richardhightower.github.io/site/releases/early-days/boon.jar


Drop the jar file into your project and follow the examples in the wiki.

# Do you know how to use maven and git?

For JDK 1.8 do this:

    $ git clone https://github.com/RichardHightower/boon.git
    $ cd boon
    $ mvn clean install


For JDK 1.7 do this:

    $ git clone -b JDK7 https://github.com/RichardHightower/boon.git boonJDK7
    $ cd boonJD7
    $ mvn clean install


Add the following dependency

    <dependency>
         <groupId>boon</groupId>
         <artifactId>boon</artifactId>
         <version>1.0-SNAPSHOT</version>
    </dependency>

