_Note that all of these examples can be seen in action in the [Unit Tests](../blob/master/processor/src/test/java/tests/example/ExampleTest.java)._

The most basic usage of HysNotes is easy - just annotate an interface with @HysCommands:

```java

package your.company;

import com.thatjoemoore.hystrix.annotations.HysCommands;

@HysCommands
public interface RemoteService {

    String doSomething(String input);
    int somethingElse(int one, int two);

}

```
<sup>[source](../blob/master/processor/src/test/resources/tests/example/basic/RemoteService.java)</sup>

This will generate three classes in your.company:
[RemoteServiceDoSomethingCommand](../blob/master/processor/src/test/resources/tests/example/basic/RemoteServiceDoSomethingCommand.java),
[RemoteServiceSomethingElseCommand](../blob/master/processor/src/test/resources/tests/example/basic/RemoteServiceSomethingElseCommand.java),
and [RemoteServiceHystrixWrapper](../blob/master/processor/src/test/resources/tests/example/basic/RemoteServiceHystrixWrapper.java).

RemoteServiceDoSomethingCommand and RemoteServiceSomethingElseCommand are both implementations of HystrixCommand which will delegate to
RemoteService.doSomething and RemoteService.somethingElse, respectively. Both have constructors which accept an instance of RemoteService, followed by their
respective arguments.

You can invoke them like so:

```java

    RemoteService svc = new MyRealImplementation();

    String something = new RemoteServiceDoSomethingCommand(svc, "hello, world!").execute();

    int somethingElse = new RemoteServiceSomethingElseCommand(svc, 42, 43).execute();

```

