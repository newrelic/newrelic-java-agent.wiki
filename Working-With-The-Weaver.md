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

## Skip Classes and the Verifier

## Weave Violations

## Common Patterns

## Appendix: All weaver annotations

## FAQ