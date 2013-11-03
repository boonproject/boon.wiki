# Do you know how to use Java and you just want the jar file?


http://richardhightower.github.io/site/releases/early-days/boon.jar


Drop the jar file into your project and follow the examples in the wiki.

# Do you know how to use maven and git?


    $ git clone https://github.com/RichardHightower/boon.git
    $ cd boon
    $ mvn clean install


Add the following dependency

    <dependency>
         <groupId>boon</groupId>
         <artifactId>boon</artifactId>
         <version>1.0-SNAPSHOT</version>
    </dependency>

