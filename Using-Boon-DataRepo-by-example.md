[Boon Home](https://github.com/RichardHightower/boon/wiki) | [Boon Source](https://github.com/RichardHightower/boon/wiki) | [If you are new to boon, you might want to start here](https://github.com/RichardHightower/boon/wiki). 
Simple opinionated Java for the novice to expert level Java Programmer.
**Low Ceremony. High Productivity. A real boon to Java to developers!**


Java Boon - Getting Started with Boon DataRepo
===

#### Using Boon DataRepo by example ####

Boon DataRepo allows you to quickly query complex trees of Java objects that are stored inside
of Java collections.

Let's start with some simple examples.

First here are the imports:

```java

//Sample Test model
import com.examples.model.test.Email;
import com.examples.security.model.User;
import static com.examples.security.model.User.user;

//Data repo classes
import org.boon.datarepo.DataRepoException;
import org.boon.datarepo.Repo;
import org.boon.datarepo.RepoBuilder;
import org.boon.datarepo.Repos;


//Boon utility methods
import org.boon.Lists;
import org.boon.core.Typ;
import static org.boon.Boon.putl;
import static org.boon.Boon.puts;
import static org.boon.Exceptions.die;
import static org.boon.Lists.idx;
import static org.boon.criteria.CriteriaFactory.eq;
import static org.boon.criteria.CriteriaFactory.eqNested;
import static org.boon.criteria.CriteriaFactory.notEq;

```

We will create a repository of user objects and then perform some basic queries against them.

Some house keeping. Let's create a constant for email so we don't keep using it over an over.


```java

    private static String EMAIL = "email";

```


Let's get going.

```java

    public static void main ( String... args ) {


        boolean test = true;

```

Next create a repo builder that creates a user repo. User is a sample domain object. 
A repo is core concept in Boon DataRepo. Think of a repo as a collection that allows queries.

```java
       
        RepoBuilder repoBuilder = Repos.builder ();
        repoBuilder.primaryKey ( EMAIL );

```

The above creates a repo whose primary key is the property email.

Next we create a repo of that has a key of type String.class and an item class of a User.class.

```java

        final Repo< String, User > userRepo = repoBuilder.build ( Typ.string, user );
   
```

The above creates the userRepo using the builder. Note that Typ.string is just equal to String.class.

Now lets add some users to our repo so we can test it out.

```java
        final List<User> users = Lists.list (
                user ( "rick.hightower@foo.com" ),
                user ( "bob.jones@foo.com" ),
                user ( "sam.jones@google.com" )
        );

```

The method user is a static method from the class User. I will show you that in a second.
List.list is a helper method that creates java.util.ArrayList (see wiki for more detail on Boon).

The userRepo allows you to add a list of users to it with addAll as follows:

```java
        userRepo.addAll ( users );
```

Now that we have a repo with users let's run some queries against it.


Here is a query using the eq criteria.

```java
        List<User> results =
                userRepo.query ( eq ( EMAIL, "rick.hightower@foo.com") );

```

The method userRepo.query returns a java.util.List of Users.
 
Let's print out all of the users.
```java
        putl ( "Example 1: Simple Query using Equals Results", results );
```

Boon has two utility methods puts, and putl. The puts method is similar to Ruby puts. The putl method puts out lines per item.

**Output**:
```
    [User{email='rick.hightower@foo.com'}]
```


Now let's make sure we got what we expected.
```java


        /** Same as results.get(0) */
        User rick = idx (results, 0);

        /* Make sure we got what we wanted. */
        test |= Objects.equals (rick.getEmail (), "rick.hightower@foo.com") ||
                die( "Rick's email not equal to 'rick.hightower@foo.com' " );

```

The idx method is a core concept in Boon but not in Boon DataRepo. The idx method indexes things.
There are quite a few wiki pages on slice notation and indexing in Boon. 


Now let's try some different queries on our repo collection, let's try a notEq:

```java


        results =
                userRepo.query ( notEq( EMAIL, "rick.hightower@foo.com" ) );

        putl ( "Example 2: Simple Query using Not Equals Results", results );

```

Now we have to make sure we get users who are not Rick. No one wants Rick. :(

```java

        /** Same as results.get(0) */
        User notRick = idx (results, 0);

        putl ( notRick );

        /* Make sure we got what we wanted, i.e. no Rick! */
        test |= !Objects.equals (notRick.getEmail (), "rick.hightower@foo.com") ||
                die( "User Not Rick's email should NOT be equal " +
                        "to 'rick.hightower@foo.com' " );
```


        /////// 3
        /** Example 3: Simple query using ResultSet.firstItem. */
        rick =
                userRepo.results ( eq ( EMAIL, "rick.hightower@foo.com" ) ).firstItem ();
        putl ( "Example 3: Simple query using ResultSet.firstItem", rick );


                /* Make sure we got what we wanted. */
        test |= Objects.equals (rick.getEmail (), "rick.hightower@foo.com") ||
                die( "Rick's email not equal to 'rick.hightower@foo.com' " );



        /////// 4
        /** Example 4: Expect only one item with expectOne().firstItem() . */
        rick =  (User)     //expectOne is not generic
                userRepo.results ( eq ( EMAIL, "rick.hightower@foo.com" ) )
                        .expectOne ().firstItem ();
        putl ( "Example 4: Simple query using ResultSet.expectOne().firstItem", rick );


                /* Make sure we got what we wanted. */
        test |= Objects.equals (rick.getEmail (), "rick.hightower@foo.com") ||
                die( "Rick's email not equal to 'rick.hightower@foo.com' " );



        /////// 5
        /** Example 5: Expect only one item with expectOne(user).firstItem() . */
        rick =  userRepo.results ( eq ( EMAIL, "rick.hightower@foo.com" ) )
                .expectOne (user).firstItem ();
        putl ( "Example 5: Simple query using ResultSet.expectOne(user).firstItem", rick );


                /* Make sure we got what we wanted. */
        test |= Objects.equals (rick.getEmail (), "rick.hightower@foo.com") ||
                die( "Rick's email not equal to 'rick.hightower@foo.com' " );


        /////// 6
        /** Example 6: Expect only one item with expectOne(user).firstItem() and we have many. */

        try {
            putl ( "Example 6: Failure case, we have more than one for",
                    "query using ResultSet.expectOne(user).firstItem");

            rick =  userRepo.results ( notEq ( EMAIL, "rick.hightower@foo.com" ) )
                    .expectOne (user).firstItem ();
            die("We should never get here!");

        } catch (DataRepoException ex) {
            puts ("success for Example 6");
        }


        runComponentClassTestForIssue ();


    }

    private static void runComponentClassTestForIssue () {
        //TESTS

        putl ("EXAMPLE: Simple Composite Object query example",
                "See com.examples.model.test",
                "See Email and UserEmail classes",
                "__________________________________________"
            );


        boolean ok = true;

        RepoBuilder repoBuilder = Repos.builder ();

        repoBuilder.usePropertyForAccess ( true );


        putl ("The primary key is set to email");

        repoBuilder.primaryKey ( "email" );


        putl ("For ease of use you can setup nested properties ",
                "UserEmail.email property is a Email object not a string",
                "Email.email is a string.");

        //You can index component objects if you want
        repoBuilder.nestedIndex ( "email", "email" );


        /** Create a repo of type String.class and User.class */
        final Repo<Email, UserEmail> userRepo = repoBuilder.build (
                                                Email.class, UserEmail.class );


        puts("Adding three test objects for bob, sam and joe ");
        userRepo.add ( new UserEmail ( "bob@bob.com" ) );
        userRepo.add ( new UserEmail ( "sam@bob.com" ) );
        userRepo.add ( new UserEmail ( "joe@bob.com" ) );


        putl("Query using nested query Repo.eqNested()");
        UserEmail bob = (UserEmail) userRepo.results (
                    eqNested ( "bob@bob.com", "email", "email" ) )
                .expectOne ().firstItem ();

        ok |= bob.getEmail ().getEmail ().equals ( "bob@bob.com" ) || die();


        putl("Avoid the cast with using nested query Repo.eqNested(UserEmail.class)");

        //NOT IN JDK7 Branch yet , but there is a generic version coming
        bob = userRepo.results ( eqNested ( "bob@bob.com", "email", "email" ) )
                .expectOne (UserEmail.class).firstItem ();


        ok |= bob.getEmail ().getEmail ().equals ( "bob@bob.com" ) || die();



        Email email = new Email ( "bob@bob.com" );
        bob = (UserEmail) userRepo.results ( eq ( EMAIL, email ) )
                .expectOne ().firstItem ();

        ok |= bob.getEmail ().getEmail ().equals ( "bob@bob.com" ) || die();

        puts("success=", ok);


        putl("__________________________________________",
             "__________________________________________",
             "__________________________________________");


    }

}
```