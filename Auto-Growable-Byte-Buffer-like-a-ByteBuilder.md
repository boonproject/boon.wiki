[Boon Home](https://github.com/RichardHightower/boon/wiki) | [Boon Source](https://github.com/RichardHightower/boon/wiki) | [If you are new to boon, you might want to start here](https://github.com/RichardHightower/boon/wiki). 
Simple opinionated Java for the novice to expert level Java Programmer.
**Low Ceremony. High Productivity. A real boon to Java to developers!**


Java Boon - Auto Growable Byte Buffer like a ByteBuilder
===

#### Many languages have slice notation (Ruby, Groovy and Python). Boon adds this to Java.####



Have you ever wanted an easy to use buffer array that grow automatically and/or you can give it a fix size and just add stuff to it? I have. I wrote one too.

EDITOR NOTE: I just used ByteBuf on a project that writes 300MB+ per second (1 GB per server where each server can handle 1,000,000 per second). I use a series of ByteBuf over a JDK 7 Transfer queue and the writer returns the ByteBuf on another recycle transfer queue. The system sips memory and destroys I/O. ByteBuf has been battle tested. It works. It is simple to use. Two methods _**add**_, and _**readAndRecycle**_. You don't need a book on how to use a buffer. It does not have a confusing API. This is the thought process behind Boon. Make it easy. :)


Look.. I can write strings to it (it converts them to UTF-8).

```java
        ByteBuf buf = new ByteBuf();
        buf.add(bytes("0123456789\n"));
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456END\n");


    }
```

Then later I can read the String out of the buffer:

```java

        String out = new String(buf.readAndReset(), 0, buf.len());
        assertEquals(66, buf.len());
        assertTrue(out.endsWith("END\n"));

```

I never have to set the size of the array. It will auto-grow as needed in an efficient manner.


If I know exactly how large my data is going to be than I can save some bounds checking by using **createExact**. 

```java
        ByteBuf buf = ByteBuf.createExact(66);
        buf.add(bytes("0123456789\n"));
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456END\n");
        assertEquals(66, buf.len());

```

If I use create exact, then I am saying... hey.. I know exactly how big it can grow to and it will never go over this number and if it does...you can hit me over the head with a sack of rocks!


THROWS AN EXCEPTION!!!!

```java

        ByteBuf buf = ByteBuf.createExact(22);
        buf.add(bytes("0123456789\n"));
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456789\n");
        buf.add("0123456END\n");

```

It works with doubles.

```java
        ByteBuf buf = ByteBuf.createExact(8);

        //add the double
        buf.add(10.0000000000001);

        byte[] bytes = buf.readAndReset();
        boolean worked = true;

        worked |= idxDouble(bytes, 0) == 10.0000000000001 || die("Double worked");
```

It works with float.
```java
        ByteBuf buf = ByteBuf.createExact(8);

        //add the float
        buf.add(10.001f);

        byte[] bytes = buf.readAndReset();
        boolean worked = true;

        worked |= buf.len() == 4 || die("Float worked");


        //read the float
        float flt = idxFloat(bytes, 0);

        worked |= flt == 10.001f || die("Float worked");

```


It works with int.
```java
        ByteBuf buf = ByteBuf.createExact(8);

        //Add the int to the array
        buf.add(99);

        byte[] bytes = buf.readAndReset();
        boolean worked = true;


        //Read the int back
        int value = idxInt(bytes, 0);

        worked |= buf.len() == 4 || die("Int worked length = 4");
        worked |= value == 99 || die("Int worked value was 99");

```


It works with char.
```java
        ByteBuf buf = ByteBuf.createExact(8);

        //Add the char to the array
        buf.add('c');

        byte[] bytes = buf.readAndReset();
        boolean worked = true;


        //Read the char back
        int value = idxChar(bytes, 0);

        worked |= buf.len() == 2 || die("char worked length = 4");
        worked |= value == 'c' || die("char worked value was 'c'");

```


It works with short.
```java

        ByteBuf buf = ByteBuf.createExact(8);

        //Add the short to the array
        buf.add((short)77);

        byte[] bytes = buf.readAndReset();
        boolean worked = true;


        //Read the short back
        int value = idxShort(bytes, 0);

        worked |= buf.len() == 2 || die("short worked length = 2");
        worked |= value == 77 || die("short worked value was 77");

```
It even works with bytes.

```java
        ByteBuf buf = ByteBuf.createExact(8);

        //Add the byte to the array
        buf.add( (byte)33 );

        byte[] bytes = buf.readAndReset();
        boolean worked = true;


        //Read the byte back
        int value = idx(bytes, 0);

        worked |= buf.len() == 1 || die("byte worked length = 1");
        worked |= value == 33 || die("byte worked value was 33");
```

You can add all sorts of primitives to your byte array.

```java
        boolean worked = true;
        ByteBuf buf = ByteBuf.create(1);

        //Add the various to the array
        buf.add( (byte)  1 );
        buf.add( (short) 2 );
        buf.add( (char)  3 );
        buf.add(         4 );
        buf.add( (float) 5 );
        buf.add( (long)  6 );
        buf.add( (double)7 );

        worked |= buf.len() == 29 || die("length = 29");


        byte[] bytes = buf.readAndReset();

        byte myByte;
        short myShort;
        char myChar;
        int myInt;
        float myFloat;
        long myLong;
        double myDouble;

        myByte    =   idx       ( bytes, 0 );
        myShort   =   idxShort  ( bytes, 1 );
        myChar    =   idxChar   ( bytes, 3 );
        myInt     =   idxInt    ( bytes, 5 );
        myFloat   =   idxFloat  ( bytes, 9 );
        myLong   =    idxLong   ( bytes, 13 );
        myDouble  =   idxDouble ( bytes, 21 );

        worked |= myByte   == 1 || die("value was 1");
        worked |= myShort  == 2 || die("value was 2");
        worked |= myChar   == 3 || die("value was 3");
        worked |= myInt    == 4 || die("value was 4");
        worked |= myFloat  == 5 || die("value was 5");
        worked |= myLong   == 6 || die("value was 6");
        worked |= myDouble == 7 || die("value was 7");

```

Once you call byte[] bytes = buf.readAndReset() then you are done with buf.
Once you ask for the bytes, it becomes useless as it sets the internal byte array to nothing.
It is ok. Just create another!

You can even use the buffer you were just using as in 

```java

    ByteBuf buf2 = new ByteBuf.create(bytes); 

```

This is because no buffer gets copied. ByteBuf writes to the buffer you give it.
If you want another copy to be given to ByteBuf then do this:


```java

    ByteBuf buf2 = new ByteBuf.create( copy(bytes) ); 

```

This is boon after all. :)

# Recipe for high-speed disk I/O in Java

### Will it scale?


Can you use ByteBuf on a project that handles millions and millions of requests and needs to write 200MB to 300MB per second? Can you use ByteBuf to write very large files? Does it scale? Yes it does.

Let's say you are handling a JSON auditing system for a large finance company and you want to write the JSON messages to the file system where it can later be put into SOLR or MongoDB or just stored and dumped on to Hadoop. You just want to collect the raw JSON quickly. 

Check this out for some background information on high-speed I/O in Java read these: 

1. http://rick-hightower.blogspot.com/2013/11/fastet-java-io-circa-2013-writing-large.html
2. http://mechanical-sympathy.blogspot.com/2011/12/java-sequential-io-performance.html

Here is a recipe.

```java

class InputHandler...


    /** How big our buffer size is, this is the max size of each write. */
    public final static int BUFFER_OUT_SIZE_MAX
            = Integer.parseInt ( System.getProperty ( "my.cool.company.BUFFER_OUT_SIZE_MAX", "100000" ) );

    /** Current output buffer. */
    private ByteBuf buffer = ByteBuf.create ( BUFFER_OUT_SIZE_MAX );


    ...
    public void receive ( byte[] bodyOfPost, String desc ) { //called by outside world

        //wrap JSON in JSON array to make it valid JSON, and add header
        //[sequence, timestamp, [...original array]]
        buffer.add( (byte)'[');
        buffer.add( "" + index++);     //add sequence number
        buffer.add( (byte)',');
        buffer.add( ""+ time () );     //add time stamp
        buffer.add( (byte)',');
        buffer.add( str( desc ) ); //add desc with quotes for valid JSON
        buffer.add( (byte)',');
        buffer.add ( bodyOfPost );
        buffer.add( "]\n");

```

The API is easy. It has one add method. Remember to cast char to byte if you want a byte. :)
When dealing with high-speed I/O, always makes buffer sizes configurable.
Running an app on an EC2 extra large is not the same as your MacBook Pro or your high-end server rack with NAS SCSI bad-as$ fibre array of massive disk gak. 

Now instead of writing directly, you put the buffer (_**ByteBuf**_) on a transfer queue:

```java

class InputHandler...

        /* If the buffer is bigger than max or if the writer is waiting then send
        buffer on output channel.  */
        if ( buffer.len () >= BUFFER_OUT_SIZE_MAX || channelManager.isWriterWaiting () ) {
              channelManager.sendBufferToBeWritten ( buffer );
              buffer = channelManager.allocateBuffer ( BUFFER_OUT_SIZE_MAX );
        }

```
The buffer (ByteBuf) is not created directly, but instead we ask the _**channelManager**_ for it. The _**ChannelManager**_  just manages the two queues. 

Another good trick if you have a staging area in Amazon EC2 is write to a RAM disk and have another process move from the RAM disk staging area to long term ESB and even zip push to EC2 S3. 
You can also purchase extra IOPs and buy a high end I/O instance like a EC2 quadruple extra large.
(Also you can rysnc the RAM disk to longer term storage. There are many Unix utilities to manage files that
are very fast. Use Java for what it is good for and then let battle hardened Unix tools do the rest.)
But I digress.


The key to the above is the _**InputHandler**_ does not send the buffer to the writer unless the writer is ready.

Just keep building it up. The bigger the better (within reason). This way when the writer thread has the buffer, there is a long time before the writer needs to coordinate. Thread coordination and hand off are key to making this work. You don't want threads hanging around doing nothing and you don't want a lot of thread syncing.

The key to a lot of this is the new JDK 7 _**TransferQueue**_. It is a queue with some important extra methods.

Let's take a look at the _**channelManager**_.

```java
...
public class ChannelManager ...

    /**
     * Byte Buffers that are spent (spent = already written to disk) are put back on this queue.
     */
    private final TransferQueue<ByteBuf> recycleChannel = new LinkedTransferQueue<> ();
    /**
     * Byte buffers that have been received from HTTP post, but not written to disk.
     */
    private final TransferQueue<ByteBuf> inputChannel = new LinkedTransferQueue<> ();
    ...
```

There is a queue for buffers to be written, and then there is a return queue for spent buffers. A spent buffer is one that has already been written to disk. The writer writes from one queue and then returns the spent buffer to the other.

Pretty simple. You could use the JDK ByteBuffer. However, _**ByteBuf**_ is good enough and much, much easier to use. _**ByteBuf**_ allows you to auto-grow your buffer so you don't have to worry so much about hitting a limit. (You can of course create it so that it does not do this, but I find the ease of use is worth the price.) Let's continue.

One very important key to high-speed I/O is to remember that not all servers have the same performance overhead, and not all apps need the same level of data safety. Make it configurable. _Make it configurable._ _**Make it configurable!**_. It is easier to tune if you have a few levers to pull. I don't want to be repetitive, but make it configurable. :)

```java

public class ChannelManager ...

    /**
     * Determines if we should see if the writer is busy before batching up a lot of
     * data. Turning this off helps with throughput at the expense of data safety.
     */
    private final static boolean TRANSFER_QUEUE_WRITER_WAITING_CHECK
            = Boolean.parseBoolean ( System.getProperty (
            "my.cool.company.TRANSFER_QUEUE_WRITER_WAITING_CHECK", "true" ) );


    /**
     * This checks to see if the writer queue is waiting.
     * We don't want the writer queue to wait, but we also
     * don't want it to thread sync too much either.
     */
    @Override
    public final boolean isWriterWaiting () {
        // This call causes about 5% write throughput
        // it has the advantage of reducing loss of buffered data to be written
        // in the very rare occurrence of an outage.
        return TRANSFER_QUEUE_WRITER_WAITING_CHECK &&
                inputChannel.hasWaitingConsumer ();
    }

```

Turning the "_**writer**_ check is ready" off is a 5% increase on average in throughput, as there is less thread coordination, but there is more chance of losing data (slightly more, you could lose up to _**BUFFER_OUT_SIZE_MAX**_ in an outage). Also until you reach _**BUFFER_OUT_SIZE_MAX**_, the writer never sees the bytes if you turn this off. You could implement a 40 ms timeout that forces the _**InputHandler**_ to send what it has every 40 ms if it hasn't already done so in the last 40 ms and this would limit the chance of loss w/o the 5% throughput cost, but I leave that as an exercise for the reader. The 5% loss was acceptable for my applications, and not worth the extra complexity.

Let's continue.

Zoom in on this from the last listing...

```java

public class ChannelManager ...

    @Override
    public final boolean isWriterWaiting () {
        return TRANSFER_QUEUE_WRITER_WAITING_CHECK &&
                inputChannel.hasWaitingConsumer ();
    }

```

The _**LinkedTransferQueue**_ is your new friend. Don't think so? Read this (http://php.sabscape.com/blog/?p=557)
The _**LinkedTransferQueue**_ is a http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/TransferQueue.html.

The _**TransferQueue**_ is a concurrent queue. _**TransferQueue**_ allows producers, _**InputHandler**_ in our case, to wait for consumers, _**BatchWriter**_ in our case, to receive elements, _**ByteBuf**_. 

_**TransferQueue**_  is used so producers can transfer directly to the consumer if the consumer is waiting. We will show this later in this example. :) This allows our producer (_**InputHandler**_) to ask if the writer is waiting or if the writer gets behind just enqueue _**ByteBuf**_ instances on the channel. The _**TransferQueue**_ has non-blocking and time-out versions of _**tryTransfer**_ available. Most importantly for us the _**TransferQueue**_ has the _**hasWaitingConsumer()**_, so we can if there are any consumer threads waiting for items. It is like a reverse peek. A _**TransferQueue**_ can be capacity bound, but  _**LinkedTransferQueue**_ is not. _**LinkedTransferQueue**_ will not block waiting for available space when you offer, which can be good or bad depending on what you are looking for. :) Like _**SynchronousQueue**_, _**put**_ and _**transfer**_ (and offer) are synonyms. I digress.

Let's return to the _**ChannelManager**_. In a loop that is running in a thread, we do this:

```java

public class ChannelManager ...

    /**
     * This is the main processing loop for the batch writer processing.
     */
    private void processWrites () {

        while ( true ) {
            try {

                manageInputWriterChannel ();


            } catch ( InterruptedException e ) {

                if ( determineIfWeShouldExit () ) {
                    break;
                }

            }
        }
    }

```

This loop will run as long as true is true. :) No but really... it will not. It can be interrupted. 
If it is, we check a flag, if the flag is set, we exit the loop. :)
I don't cover the timers or the flag check here at all but it is easy to implement with java.util.concurrent. Thank you Dough Leah.

But that is not the interesting part is it. Let's look at _**manageInputWriterChannel**_.

```java

public class ChannelManager ...


    /**
     * Queue and batch writer main logic.
     * This is where the magic happens.
     *
     * @throws InterruptedException
     */
    private void manageInputWriterChannel () throws InterruptedException {
        ByteBuf dataToWriteToFile;
        dataToWriteToFile = inputChannel.poll ();  //no wait

        //If it is null, it means the inputChannel is empty and we need to flush.
        if ( dataToWriteToFile == null ) {
            queueEmptyMaybeFlush ();
            dataToWriteToFile = inputChannel.poll ();
        }


        //If it is still null, this means that we need to wait
        //for more items to show up in the inputChannel.
        if ( dataToWriteToFile == null ) {
            dataToWriteToFile = waitForNextDataToWrite ();
        }

        //We have to check for null again because we could have been interrupted.
        if ( dataToWriteToFile != null ) {
            //Write it
            writer.nextBufferToWrite ( dataToWriteToFile );
            //Then give it back
            recycleChannel.offer ( dataToWriteToFile );

        }
    }
 
```

Let's get all MC Hammer on this and "break it down". "Break it down!  STOP! Hammer time!
You can't touch this. Break it down!  Stop, Hammer time! My, my, my music hits me so hard. Makes me say 'Oh my Lord. Thank you for blessing me. With a mind to rhyme and two hype feet! It feels good, when you know you're down. A super dope homeboy from the Oaktown. And I'm known as such. And this is a beat, uh, you can't touch"

Code break down. We _**poll**_ the _**inputChannel**_ (_**TrqnsferQueue**_). A _**poll**_ is non-blocking (no wait) and can return _**null**_. If it is _**null**_, then now might be a good time to _**flush**_ the writer so call _**queueEmptyMaybeFlush**_() (covered later).

```java
public class ChannelManager ...

    private void manageInputWriterChannel () throws InterruptedException {
...
        ByteBuf dataToWriteToFile;
        dataToWriteToFile = inputChannel.poll ();  //no wait

        //If it is null, it means the inputChannel is empty and we need to flush.
        if ( dataToWriteToFile == null ) {
            queueEmptyMaybeFlush ();
            dataToWriteToFile = inputChannel.poll ();
        }
...
```


If the _**poll**_ results were _**null**_ then we can wait since our queue is empty so we call _**waitForNextDataToWrite**_ () covered later. The important concept is that we don't have to wait and do nothing. We can flush while we are waiting. We could also implement a small spin lock on _**poll**_. I tried this but did not see any gains for my app so I took it out as it made the code harder to understand. 

```java
public class ChannelManager ...

    private void manageInputWriterChannel () throws InterruptedException {
...
        //If it is still null, this means that we need to wait
        //for more items to show up in the inputChannel.
        if ( dataToWriteToFile == null ) {
            dataToWriteToFile = waitForNextDataToWrite ();
        }
...
```

Now we check again to see if _**dataToWriteToFile**_ is null. Come to think of it, I don't have to do this because the interruption would either exit the loop or reset at the top of the loop. Hmmm... For now, I check again to see if the queue results were null (which should be impossible for a _**take**_ operations not shown yet).

Then if _**dataToWriteToFile**_ is not null, we know we have some data to send so we send it.


```java
...
public class ChannelManager ...
...
    private void manageInputWriterChannel () throws InterruptedException {
         ...
        //We have to check for null again because we could have been interrupted.
        if ( dataToWriteToFile != null ) {
            //Write it
            writer.nextBufferToWrite ( dataToWriteToFile );
            //Then give it back
            recycleChannel.offer ( dataToWriteToFile );

        }
```

The writer is an instance of _**BatchWriter**_ which we cover later.

Let me break that down further:


```java
public class ChannelManager ...

    private void manageInputWriterChannel () throws InterruptedException {
             ...
            //Write it
            writer.nextBufferToWrite ( dataToWriteToFile );

            //Then give it back
            recycleChannel.offer ( dataToWriteToFile );
```

We call writer _**nextBufferToWrite**_ which writes the data to the operating system (no flush). 
Let's look at the logic behind _**queueEmptyMaybeFlush**_.

My mantra of make it configurable comes into play. Depending on the speed on the disk and how you have the OS setup (like are you using a RAM disk), auto flushing does not make sense.

Without further ado, I present _**queueEmptyMaybeFlush**_:

```java

    /**
     * Periodic force flush. We can turn off periodic flushing and allow the OS
     * to decide best time to sync to disk for speed.
     * (Not much difference in speed on OSX).
     */
    private final static boolean PERIODIC_FORCE_FLUSH
            = Boolean.parseBoolean ( System.getProperty (
            "my.cool.company.PERIODIC_FORCE_FLUSH", "true" ) );


    /**
     * Force flush if queue is empty after this many mili-seconds.
     */
    private final static long FORCE_FLUSH_AFTER_THIS_MANY_MILI_SECONDS
            = Long.parseLong ( System.getProperty (
            "my.cool.company.FORCE_FLUSH_AFTER_THIS_MANY_MILI_SECONDS", "40" ) );

     /**
     * If we detect that the in-coming transfer queue channel is empty
     * then it could be an excellent time to sync to disk.
     */
    private void queueEmptyMaybeFlush () {
        if ( PERIODIC_FORCE_FLUSH ) {
            long currentTime = time.get ();
            /* Try not to flush more than once every x times per mili-seconds time period. */
            if ( ( currentTime - lastFlushTime ) > FORCE_FLUSH_AFTER_THIS_MANY_MILI_SECONDS ) {
                writer.syncToDisk (); //could take 100 ms to 1 second
                lastFlushTime = time.get ();
                this.numberOfFlushesTotal.incrementAndGet ();
            }
        }
    }
```

I think you can get it from the docs. Remember that _**queueEmptyMaybeFlush**_ only gets called when our queue is empty. We can turn off the flush with _**PERIODIC_FORCE_FLUSH**_ getting set to false. (I leave it on. I like data safety. Then we see if it has been 40 ms (( currentTime - lastFlushTime ) > _**FORCE_FLUSH_AFTER_THIS_MANY_MILI_SECONDS**_ where constant is 40). Then we record the last flush time so we don't call this over and over again for spiky requests. The time is an atomic long that gets incremented to the current time every 40ms. We don't flush in another thread so that only one thread is using the output stream.

Adding the 40 ms delay for flushes was about a 40% improvement from doing flushes merely when the input queue was empty. You can reduce this for greater data safety to 5ms. I recommend having some batching time. Remember the OS will write the data as fast as it can, but flushing just forces the OS to sync to disk. Some applications can either set this very high or turn it off. In practice there should not be much difference between a 40ms flush time out and straight writes with no flush so always use some flush rate for data safety.

Let's close our _**ByteBuf**_ example as follows:

Let's take a look at the _**BatchWriter**_ 
```java
...
public class BatchWriter...
    ...
    @Override
    public void nextBufferToWrite ( final ByteBuf bufferOut ) {
        final int size = bufferOut.len ();
        final byte[] bytes = bufferOut.readForRecycle ();

        write ( bytes, size );
        ...

        ...
    }

    private void write ( final byte[] bytes, int size ) {

        initOutputStreamIfNeeded ();
        try {
            outputStream.write ( bytes, 0, size );
        } catch ( IOException e ) {
            diagnose ();
            Exceptions.handle ( "Unable to write out the bytes to the outputstream " + fileName, e );
        }

    }

    ...
    private void initOutputStream () {
        ...
        try {
            ...
            outputStream = streamCreator ();
            ...
        } catch ( Exception ex ) {
            Exceptions.handle ( ex );
        }
    }

    ...
    protected OutputStream streamCreator () throws Exception {
        return Files.newOutputStream ( IO.path ( fileName ) ) ;
    }
    ...
```

The _**BatchWriter**_ does not know the _**ChannelManger**_ exists.
The reason there are three methods to write out the file is because the actual implementation does file flip over if the file gets too big, tracks bytes that were written total, bytes written per file, number of flushes, etc. The reason there are two methods to create an output stream is so subclasses can use a different output stream if needed, and so the unit tests can trigger exceptional cases.

Let's briefly cover the methods we used from _**ByteBuf**_ for this example:

```java

BatchWriter.java
...
        final int size = bufferOut.len ();
        final byte[] bytes = bufferOut.readForRecycle ();

...
 InputHandler.java
...
    /** Current output buffer. */
    private ByteBuf buffer = ByteBuf.create ( BUFFER_OUT_SIZE_MAX );
    ...
        buffer.add( (byte)'[');
...
ChannelManager.java
...
    public final ByteBuf allocateBuffer ( int size ) {

        ByteBuf spentBuffer = recycleChannel.poll ();
        if ( spentBuffer == null ) {
            spentBuffer = ByteBuf.create ( size );
        }
        return spentBuffer;
    }


```

The last one is the key to success of this example. The _**InputHanlder**_ uses the _**ChannelManager**_ to allocate the byte buffer so if there is already a byte buffer that the writer is done with then we just use that one instead of creating large byte arrays and then throwing them away. If there is not one in the _**recycleChannel**_ (_**TransferQueue**_), then just create one. Eventually the system self balances and there are just enough buffers in the queue to handle all size of traffic spikes.

```java
...
class ChannelManager...

    /**
     * If we don't have any data, and we have flushed,
     * then we can wait on the queue. There is no sense spin-locking.
     * The take() call will block until there is something to do.
     *
     * @return the next byte buffer.
     * @throws InterruptedException
     */
    private ByteBuf waitForNextDataToWrite () throws InterruptedException {
        ByteBuf dataToWriteToFile;
        dataToWriteToFile = inputChannel.take ();  //wait until it is not null

        return dataToWriteToFile;
    }


```

The above just calls _**take**_ which will block forever until something else comes on the input channel queue. This is ok because this gets called after we do the _**flush**_ so there is nothing the writer can do if there is nothing to write and we have already called flush if it was in the 40 ms time period.

Anyway.. I just thought of an improvement or two while writing this up. It could be the case that 40 ms flush window did not expire when this _**waitForNextDataToWrite**_ called but there is some data to flush (less than 40 ms worth but some). A better way to implement the above would be a _**poll**_ with a timeout as follows:


```java
    /**
     * If we don't have any data, and we have flushed,
     * then we can wait on the queue. There is no sense spin-locking.
     * The poll(time, timeunit) call will block until there is something to do
     * or until the timeout.
     *
     * @return the next byte buffer.
     * @throws InterruptedException
     */
    private ByteBuf waitForNextDataToWrite () throws InterruptedException {
        ByteBuf dataToWriteToFile;

        dataToWriteToFile =
                inputChannel.poll (FORCE_FLUSH_AFTER_THIS_MANY_MILI_SECONDS, 
                        TimeUnit.MILLISECONDS);

        return dataToWriteToFile;
    }

```

For now I will quit. But not forever. Some final thoughts from the master....

"Too legit! Too legit to quit!
Sweat running all over my chest (chest) I don't quit no!
I just press harder than I ever did before going for
The dreams that I have in store in my mind (mind) and I know
That I'm makin it I gotta get mine and nobody's takin it away
(No!) cause Hammer don't play that you try to get mine
...
My music is so hard. Makes me think oh my Lord.
Thank you for blessing me.
...
Too legit. Too legit to quit!
"

If this concept makes it into Boon, I am considering calling it the IOHammer :).


http://rick-hightower.blogspot.com/2013/11/fastet-java-io-circa-2013-writing-large.html


# Answer to stack overflow question about bit shifting and reading/writing an unsigned int.

http://stackoverflow.com/questions/19874527/conversion-from-bytes-to-large-unsigned-integer-and-string

This is the library that I use to manipulate bytes.

```java

    @Test
    public void readUnsignedInt () {
        //0x53, 0x2D, 0x78, 0xAA. //from stack overflow question

        ByteBuf buf = ByteBuf.create ( 20 );
        buf.addByte ( 0xAA );
        buf.addByte ( 0x78 );
        buf.addByte ( 0x2D );
        buf.addByte ( 0x53 );

        byte[] bytes = buf.readForRecycle ();
```

ByteBuf is a lightweight reusable buffer.
Boon is a library for implementing slice notation in Java and other utilities.

You can read unsigned bytes with idxUnsignedInt, the second arg is the offset.

```java
        long val = idxUnsignedInt ( bytes, 0 );

        boolean ok = true;
```

BTW die throws a runtime exception and returns a boolean so you can short circuit or it to expressions to create a type of assert that can't be turned off by the compiler. :)

```java
        ok |= val ==  2860002643L || die(); //die if not equal to 2860002643L
```

You can also read longs (you did not ask but I wanted to show you anyway).

```java
        buf.add ( 2860002643L );

        bytes = buf.readForRecycle ();

        val = idxLong ( bytes, 0 );

        ok |= val ==  2860002643L || die();
```

You can also add unsigned ints to a byte array buffer. Good for testing.

```java
        //add unsigned int to the byte buffer.
        buf.addUnsignedInt ( 2860002643L );

        //read the byte array of the buffer
        bytes = buf.readForRecycle ();

        //Read the unsigned int from the array, 2nd arg is offset
        val = idxUnsignedInt ( bytes, 0 );

        //Convert it to string and print it to console
        puts("" + val);

        ok |= val ==  2860002643L || die();
```

The above covers all parts of the question. It reads it and converts it to a string.


Here is is converted to a string again.

```java
        ok |= ("" + val).equals("2860002643") || die();
```

Now for just a few more combinations.

```java
        //Read the unsigned int from the array, 2nd arg is offset
        byte [] bytes2 = new byte[] {
                (byte)0xAA, 0x78, 0x2D, 0x53,   0,
                      0,       0,    0,    0,   0,
                      0,       0,    0,    0,   0,
                      0 ,      0,    0,    0,   0 };


        val = idxUnsignedInt ( bytes2, 0 );

        ok |= val ==  2860002643L || die();


        //Deal direct with bytes
        byte [] bytes3 = new byte[20];


        unsignedIntTo ( bytes3, 0,  2860002643L);

        val = idxUnsignedInt ( bytes2, 0 );

        ok |= val ==  2860002643L || die();
```

I can never remember exactly how to do this, and I got sick of looking it up so I wrote this stuff.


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