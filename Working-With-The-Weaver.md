# Working with the Weaver 

A *weave class* matches a target class from an external library and specifies how to modify its bytecode. Weave classes follow special rules that tell the weaver which bytecode needs to be changed and how. Once the weaver has finished, the weave class and the target class will have been combined into a *composite class*, which is the one that actually gets used in a customer’s application. 

## Defining a Weave Class

All Weave Classes start with a `@Weave` annotation at the class level identifying the classes that we want to instrument:

```
@Weave(type=MatchType.ExactClass, originalName=“com.example.Foo”)
class Foo_Instrumentation {
}
```

The `originalName` parameter is the fully qualified name of whatever we’re trying to instrument. 

The `type` parameter is an enum with the possible values: `ExactClass, BaseClass, Interface`. 
  - `ExactClass` : match only classes with the name originalName
  - `BaseClass` : match any class that extends a class with the name originalName
  - `Interface` : match any class that implements an interface with name originalName

For more on match types and the rules they impose, see Inheritance Rules. 

## Weave Class/Package Naming Conventions

Our convention is to name weave classes using the format `OriginalName_Instrumentation`. 

Our convention is to put weave classes in the **same-named package** of whatever they instrument. The benefit of doing this is it gives your weave class access to all the same classes that the underlying target class has access to. For example, the following weave class needs to use the `authenticator` field, which is of type `JedisSafeAuthenticator`:

```
@Weave(type = MatchType.ExactClass, originalName = "redis.clients.jedis.JedisPubSubBase")
public class JedisPubSubBase_Instrumentation {
  private final JedisSafeAuthenticator authenticator = Weaver.callOriginal();
}
```

Unfortunately, `JedisSafeAuthenticator` is a package-private class. For this code to compile, our weave class has to have the same package name as the underlying `JedisPubSubBase`:

```
package redis.clients.jedis;

@Weave(type = MatchType.ExactClass, originalName = "redis.clients.jedis.JedisPubSubBase")
public class JedisPubSubBase_Instrumentation {
  private final JedisSafeAuthenticator authenticator = Weaver.callOriginal();
}
```


## Methods

Inside a weave class, you can choose methods of the target class that you want to instrument. These are called *weave methods*. 

A weave method must have the **exact same signature** (name, modifiers, and parameters) as the corresponding method in the target class. If the weaver is unable to find a matching method from the target, the entire class will fail to weave and a weave violation will be generated. The signature is how the weaver identifies the target method, so you don’t need to label your weave method in any special way. You can instrument as many or as few methods from the target class as you like.

Within a weave method, we represent invocation of the original target method with the API `Weaver.callOriginal()`. For example, given the target class:

```
class Foo {
  public String sayMyName(){
        return “foo”;
   }
}
```

we can instrument sayMyName() to make it return an upper case string as follows:

```
@Weave(type=MatchType.ExactClass, originalName=“com.example.Foo”)
class Foo_Instrumentation {
  public String sayMyName(){
        String name = Weaver.callOriginal(); 
        return name.toUpperCase(); 
   }
}
```

Every weave method  must contain **exactly one** invocation of Weaver.callOriginal(). 

### Weaving constructors

TODO

### Changing the parameters of a target method

Sometimes, you might want to instrument a weave method by updating one of the parameters passed to the original method. For example, imagine that whenever handleRequest is called in the below code, we want to replace the original `req` param with our own custom wrapper:

```
class Handler {
  public Request handleRequest(Request req){
        …. do some processing
        return req;
   }
}
```

We can achieve that by simply reassigning the parameter value before doing Weaver.callOriginal():

```
@Weave(...)
class Handler_Instrumentation{
  public Request handleRequest(Request req){
        req = new CustomRequestWrapper(req);
        return Weaver.callOriginal();
   }
}
```

### New Methods

A weave class can introduce new private methods. These new methods must necessarily have a different signature than any of the private methods in the target class (otherwise, the weaver will find the private method from the target and start weaving it). New methods cannot call each other. 

## Fields

Like with methods, you can reference fields from the target class by using a matching field signature. This is useful when some part of your code needs a reference to the field. If the field is not final, you can leave it uninstantiated. 

```
@Weave(type=MatchType.ExactClass, originalName=“com.example.Foo”)
class Foo_Instrumentation {
  private String myFoo; //this is fine
}
```

### Final Fields

If you need access to a final field from the target class, you must instantiate it with Weaver.callOriginal() or in a weaved constructor. If you don’t do this, then the compiler will reject the weave class. 

```
@Weave(type=MatchType.ExactClass, originalName=“com.example.Foo”)
class Foo_Instrumentation {
  private final String myFoo = Weaver.callOriginal(); 
}
```

### New Fields

Any new field (regardless of access modifier) that you wish to introduce to a class **must** be annotated with the `@NewField` annotation. If you don’t do this, your weave class will generate a Weave Violation. 

The `@NewField` annotation allows you to use a field in your code seamlessly, just like you would any other field. Under the hood, it actually will be interpreted as a method call to a cache the agent maintains. The cache maps weaved objects to their new fields. 

```
@Weave(type=MatchType.ExactClass, originalName=“com.example.Foo”)
class Foo_Instrumentation {

  @NewField
  public String useMeLater;
}
```

## Inheritance Rules

## The Verifier and Skip Classes

### Verifier

The verifier is a tool used to insure that a particular instrumentation module **only** applies to a particular set of version ranges of the instrumented library. The verification ranges are defined in a closure in the modules `build.gradle` file:

```
verifyInstrumentation {
    passesOnly 'com.datastax.oss:java-driver-core:[4.0.0,)'
    excludeRegex ".*(rc|beta|alpha).*"
}
```

The `passesOnly` method defines the maven artifact identifier, followed by the version ranges that the instrumentation module should apply too. If the module applies to **any** version outside of this range, and verification error will be thrown when the verifier is run.

#### Range Syntax
The verifier uses the standard Maven [range syntax](https://docs.gradle.org/current/userguide/dependency_versions.html). 
- [ and ] indicate an inclusive bound → [1.1, 2.0]
- ( and ) indicate an exclusive bound → (1.1, 2.0)
- a missing starting or ending version value denotes an unbounded range → (,4.0.0) or (1.0.0,)

In the example above, this module must only apply to `com.datastax.oss:java-driver-core` versions 4.0.0 or greater. 

#### Running the Verifier

The verifier can be run from the command line for a specific instrumentation library:

`./gradlew :instrumentation:<module_name>:verifyInstrumentation`

For example: `./gradlew :instrumentation:mongodb-reactive-streams-4.2:verifyInstrumentation`

If the verifier passes, the build will end with `BUILD SUCCESSFUL`. A failure will end with `BUILD FAILED`. Any failures will be dumped to stderr, along with the weave violation (if any) that caused the failure. To see a full list of artifact versions that passed or failed, open the module's `build/verifier` folder. There will be two files: `passes.txt` and `failures.txt` which will list the artifact versions that passed and failed.

#### Other Verifier Methods
- `excludeRegex` - A regular expression that defines a pattern of artifact names that the verifier should exclude from a verification check. This can be handy for libraries that release milestones, betas or alpha artifacts to Maven.
- `exclude` - This is used to exclude a specific name and version of the artifact. For example: `exclude 'org.glassfish.main.web:web-core:7.0.0-M3'.
- `passes` and `fails` - These should rarely be used, but are necessary in some scenarios where a range of versions can't be used with the `passesOnly` method. An example exists in the Glassfish-3 [module](https://github.com/newrelic/newrelic-java-agent/blob/e4e74bb487e14b83a01ebcc1fad76b063f436eda/instrumentation/glassfish-3/build.gradle).



### Skip Classes

Skip classes are classes added to an instrumentation module that, if present in the instrumented application, will prevent the instrumentation module from applying. These are used if multiple modules exist for a specific framework/library and it's possible that more than one module can apply (which is never something that should happen).

#### Example

This is a real example from the agent: Couchbase instrumentation modules version [3.0.0](https://github.com/newrelic/newrelic-java-agent/tree/main/instrumentation/couchbase-client-3.0.0) and version [3.4.3](https://github.com/newrelic/newrelic-java-agent/tree/main/instrumentation/couchbase-client-3.4.3).

The way Couchbase is instrumented, the 3.0.0 version of the module would apply to versions of Couchbase 3.4.3 and greater, which is incorrect.  In order to prevent this, a class needed to be found that exists in version 3.4.3 and above, but **NOT** in version 3.0.0 through 3.4.2. For Couchbase, a new inner class was introduced in version 3.4.3: `com.couchbase.client.java.kv.SamplingScan$Built`. To force the version 3.0.0 module to **NOT** apply to Couchbase 3.4.3 and above, we create a skip class in the 3.0.0 module that references the `Built` inner class:

```
package com.nr.instrumentation.couchbase;

import com.newrelic.api.agent.weaver.SkipIfPresent;

@SkipIfPresent(originalName = "com.couchbase.client.java.kv.SamplingScan$Built")
public class SamplingScan$Built_Skip {
}
```

`@SkipIfPresent` is the annotation that defines the skip class. The `originalName` property must be assigned the fully qualified name of the class that will be used as the skip class.

The convention for the name of the annotated class is `<SkipClassName>_Skip`. It can exist in any package inside the module source tree, but is usually put in a non-framework package (a package that holds utilities or helper classes).

#### How do you find a proper skip class?
By hand. There's not automated way (yet) to discover a proper skip class. Usually, it involves downloading the target artifacts of the framework/library, unzipping them and using some sort of diff tool to compare the folders. The command line utility [diff](https://ss64.com/mac/diff.html) is built in to Mac OS. A simple example of diff'ing two different folder using `diff`:

`diff -rq ./342 ./343 > out.txt`

This compares the `./342` and `./343` folders and dumps the results into the file `out.txt`.


## Weave Violations

Weave violations are reported by the [verifier](#verifier) tool. Weave violations are issues that prevent a `@Weave` class from properly applying to the target class. A full list of violations can be found [here](https://github.com/newrelic/newrelic-java-agent/tree/main/newrelic-weaver/src/main/resources/com/newrelic/weave/violation).

## Common Patterns

## Appendix: All weaver annotations

## FAQ