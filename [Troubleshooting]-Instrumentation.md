# About

This document provides some tips on how to approach troubleshooting potential issues with Java agent instrumentation.

## Instrumentation Types

At a very high level, the Java agent defines classes to be transformed, intercepts those classes as they are being loaded, transforms the classes by modifying the bytecode to inject agent hooks into them, and then passes the transformed classes to the classloader to be utilized within the JVM. Below are a couple of different ways that it does that.

### Pointcut Instrumentation

Pointcuts are a legacy form of instrumentation where a class to be transformed was defined using the [@PointCut](https://github.com/newrelic/newrelic-java-agent/blob/main/newrelic-agent/src/main/java/com/newrelic/agent/instrumentation/pointcuts/PointCut.java) annotation. When it comes to the Java agent's out of the box instrumentation, pointcuts have largely been phased out in favor of weaver instrumentation modules, however a few legacy [pointcuts](https://github.com/newrelic/newrelic-java-agent/tree/main/newrelic-agent/src/main/java/com/newrelic/agent/instrumentation/pointcuts) remain and may be loaded for an application.

Pointcuts can also be defined via [custom XML instrumentation](https://docs.newrelic.com/docs/apm/agents/java-agent/custom-instrumentation/java-instrumentation-xml/) (e.g. [XML examples](https://docs.newrelic.com/docs/apm/agents/java-agent/custom-instrumentation/java-xml-instrumentation-examples/)) that is loaded from the agent's extensions directory.

When using the [Custom Instrumentation Editor](https://docs.newrelic.com/docs/apm/agents/java-agent/custom-instrumentation/custom-instrumentation-editor-instrument-ui/) in the UI, it essentially generates XML pointcuts and sends them down to the agent to be applied. In this scenario, they are loaded in-memory rather than from the agent's extensions directory.

### Weaver Instrumentation

The New Relic [weaver](https://github.com/newrelic/newrelic-java-agent/tree/main/newrelic-agent/src/main/java/com/newrelic/agent/instrumentation/weaver) was introduced as a more modern and powerful replacement for legacy pointcuts. The weaver provides a comprehensive set of [APIs](https://github.com/newrelic/newrelic-java-agent/tree/main/newrelic-weaver-api/src/main/java/com/newrelic/api/agent/weaver) that are better suited for instrumenting complex frameworks and libraries.

The vast majority of the Java agent's out of the box instrumentation is defined as [weaver instrumentation modules](https://github.com/newrelic/newrelic-java-agent/tree/main/instrumentation).

Custom weaver instrumentation modules can also be loaded from the agent's extensions directory, however writing such instrumentation is highly complex and requires an in-depth understanding of the weaver (see [Working With The Weaver](https://github.com/newrelic/newrelic-java-agent/wiki/Working-With-The-Weaver)).

## How To Find The Supported Range Of A Weaver Instrumentation Module

Each weaver instrumentation module has a `verifyInstrumentation` block defined in its `build.gradle` file that specifies the range of artifacts that the instrumentation module will apply to.

The following example indicates that the module would apply to `org.apache.solr:solr-core` versions `6.4.0` up to, but not including `7.0.0`.

```groovy
verifyInstrumentation {
    passesOnly 'org.apache.solr:solr-core:[6.4.0,7.0.0)'
}
```

If it were instead defined as below it would apply to `org.apache.solr:solr-core` versions `6.4.0` up to the latest version published to Maven Central.

```groovy
verifyInstrumentation {
    passesOnly 'org.apache.solr:solr-core:[6.4.0,)'
}
```

## Compatibility Summary

There is a compatibility doc named [`COMPATIBILITY.md`](https://github.com/newrelic/newrelic-java-agent/blob/main/COMPATIBILITY.md) in the root directory of this project. The doc summarizes the supported ranges of our instrumentation modules, exactly as you'd find them following the instructions in the section above, as well as supported versions of Java. 

`COMPATIBILITY.md` is up-to-date with whatever is on the `main` branch of the Java Agent, **including unreleased features and removals**. To examine the doc for a particular version of the agent, open [`COMPATIBILITY.md`](https://github.com/newrelic/newrelic-java-agent/blob/main/COMPATIBILITY.md), and then select the relevant version of the agent from the **Tags** drop-down. 

*Note: this document was added after agent v8.25.0. It is available for tagged versions of the agent > v8.25.0.* 
 
<img width="902" height="514" alt="compatibility-tags" src="https://github.com/user-attachments/assets/7d6b68eb-4c2c-4309-928f-1e40c12c0e9e" />

## Loaded Instrumentation

One of the first steps in troubleshooting Java agent issues should be assessing which instrumentation is actually being loaded for a given application. Running the following NRQL query will return a list of Supportability metrics showing all `WeaveInstrumentation` and `PointCutInstrumentation` that was loaded (see screenshot below).

```sql
SELECT uniques(metricTimesliceName) FROM Metric WHERE metricTimesliceName LIKE 'Supportability/%/Loaded/%' AND `entity.guid` = 'XYZ' SINCE 2 week ago LIMIT MAX
```

Note that you must set an `entity.guid` for the entity that you are troubleshooting. Also, the time period will affect which metrics show up in the query, typically the instrumentation "Loaded" Supportability metrics are generated shortly after the agent/JVM starts up, as that is when most classloading occurs.

<img width="910" height="764" alt="loaded-inst" src="https://github.com/user-attachments/assets/20371444-656d-4dd1-9f28-1ec5419b5c20" />

## Disabling Instrumentation

There are a number of different approaches for trying to determine if the Java agent's instrumentation is the source of issues.

### Class Transformer

All instrumentation flows through the Java agent's class transformer. If you disable the class transformer then you disable all instrumentation, including any custom instrumentation that may have been added. This is the broadest approach and may be useful as a last resort just to rule out any class transformation conflicts, especially if there is a lot of custom instrumentation involved or other libraries that do bytecode transformation, but it can be difficult to isolate what the actual issue is.

You can disable the class transformer in the following ways:

Yaml
```yaml
common: &default_settings
  class_transformer:
    enabled: false
```

System Property
```console
-Dnewrelic.config.class_transformer.enabled=false
```

Environment Variable
```console
NEW_RELIC_CLASS_TRANSFORMER : false
```

### Lite Mode

The Java agent also has a lite mode that can be enabled, which disables all of the agent's out of the box instrumentation by default but leaves the class transformer enabled. Enabling lite mode can be a quick way to remove the agent's instrumentation from troubleshooting scenarios, however there are a couple of caveats. The first caveat being that it doesn't affect custom instrumentation, which will remain enabled. The second caveat being that the agent's out of the box instrumentation can be explicitly enabled via agent config, meaning it can be loaded even with lite mode enabled. In general, lite mode can be a useful tool for eliminating the agent's out of the box instrumentation as long as you are aware of the caveats.

You can enable lite mode in the following ways:

Yaml
```yaml
common: &default_settings
  lite_mode: true
```

System Property
```console
-Dnewrelic.config.lite_mode=true
```

Environment Variable
```console
NEW_RELIC_LITE_MODE : true
```

### Specific Instrumentation

In many cases, we may have a hunch as to what instrumentation is contributing to issues and it would likely be beneficial to take a more targeted troubleshooting approach when disabling instrumentation. 

If we refer back to the NRQL query that shows us all [loaded instrumentation](https://github.com/newrelic/newrelic-java-agent/wiki/Instrumentation#loaded-instrumentation) and the screenshot with some example query results, we can see that the following two metrics related to Tomcat server instrumentation are present:

```
Supportability/WeaveInstrumentation/Loaded/com.newrelic.instrumentation.tomcat-8.5.2/1
Supportability/WeaveInstrumentation/Loaded/com.newrelic.agent.instrumentation.pointcuts.container.tomcat.PrepareResponsePointCut
```

Now, let's imagine that we're troubleshooting an issue related to the Tomcat server. A logical place to start is with disabling any agent instrumentation that is related to Tomcat, in this case that would be the `com.newrelic.instrumentation.tomcat-8.5.2` weaver module and the `com.newrelic.agent.instrumentation.pointcuts.container.tomcat.PrepareResponsePointCut` pointcut.

You can disable specific instrumentation in the following ways:

Yaml
```yaml
common: &default_settings
  class_transformer:
    com.newrelic.instrumentation.tomcat-8.5.2:
      enabled: false
    com.newrelic.agent.instrumentation.pointcuts.container.tomcat.PrepareResponsePointCut:
      enabled: false
```

System Property
```console
-Dnewrelic.config.class_transformer.com.newrelic.instrumentation.tomcat-8.5.2.enabled=false

-Dnewrelic.config.class_transformer.com.newrelic.agent.instrumentation.pointcuts.container.tomcat.PrepareResponsePointCut.enabled=false
```

Environment Variable
```console
NEW_RELIC_CLASS_TRANSFORMER_COM_NEWRELIC_INSTRUMENTATION_TOMCAT_8_5_2_ENABLED : false

NEW_RELIC_CLASS_TRANSFORMER_COM_NEWRELIC_AGENT_INSTRUMENTATION_POINTCUTS_CONTAINER_TOMCAT_PREPARERESPONSEPOINTCUT_ENABLED : false
```

## Instrumentation Exclusions

Sometimes disabling entire instrumentation modules/pointcuts is too broad of an option and what you really want is to just prevent certain problematic classes from being instrumented. The class transformer has an `excludes` option that allows you to specify classes or entire packages of classes that should not be instrumented (the agent also has a list of [default excludes](https://github.com/newrelic/newrelic-java-agent/blob/main/newrelic-agent/src/main/resources/META-INF/excludes)). Additionally, it has a `classloader_excludes` which prevents all classes loaded by the specified classloaders from being instrumented.

You can configure instrumentation exclusions in the following ways:

Yaml
```yaml
common: &default_settings
  class_transformer:
    # Classes/packages in this list will not be instrumented.
    excludes: ^java/security/.*,^net/sf/saxon.*,^java/net/SocketOutputStream

    # Classes loaded by classloaders in this list will not be instrumented.
    classloader_excludes:
      groovy.lang.GroovyClassLoader$InnerLoader,
      org.codehaus.groovy.runtime.callsite.CallSiteClassLoader,
      com.collaxa.cube.engine.deployment.BPELClassLoader,
      org.springframework.data.convert.ClassGeneratingEntityInstantiator$ObjectInstantiatorClassGenerator,
      org.mvel2.optimizers.impl.asm.ASMAccessorOptimizer$ContextClassLoader,
      gw.internal.gosu.compiler.SingleServingGosuClassLoader,
```

System Property
```console
-Dnewrelic.config.class_transformer.excludes=^java/security/.*,^net/sf/saxon.*,^java/net/SocketOutputStream

-Dnewrelic.config.class_transformer.classloader_excludes=groovy.lang.GroovyClassLoader$InnerLoader,
      org.codehaus.groovy.runtime.callsite.CallSiteClassLoader
```

Environment Variable
```console
NEW_RELIC_CLASS_TRANSFORMER_EXCLUDES : ^java/security/.*,^net/sf/saxon.*,^java/net/SocketOutputStream

NEW_RELIC_CLASS_TRANSFORMER_CLASSLOADER_EXCLUDES : groovy.lang.GroovyClassLoader$InnerLoader,
      org.codehaus.groovy.runtime.callsite.CallSiteClassLoader
```

## Instrumentation Tests

Instrumentation tests can be used to verify the functionality of weaved code. When writing instrumentation tests, the [Introspector](https://github.com/newrelic/newrelic-java-agent/blob/bae9e039aa5734994cd18ab061e0cd8cbdec865b/instrumentation-test/src/main/java/com/newrelic/agent/introspec/Introspector.java#L15-L19) collects the transaction data seen by the agent and allows for making assertions against the instrumented code.

Instrumentation tests are configurable via the following test class annotations:
* [@RunWith(InstrumentationTestRunner.class)](https://github.com/newrelic/newrelic-java-agent/blob/bae9e039aa5734994cd18ab061e0cd8cbdec865b/instrumentation-test/src/main/java/com/newrelic/agent/introspec/InstrumentationTestRunner.java#L19) - Initializes the `Introspector`.
* [@Category({ Java8IncompatibleTest.class, Java11IncompatibleTest.class })](https://github.com/newrelic/newrelic-java-agent/tree/main/test-annotations/src/main/java/com/newrelic/test/marker) - Used to mark tests as incompatible with specific Java versions.
* [@InstrumentationTestConfig(includePrefixes = { "org.springframework.ai.chat.client" }, configName = "llm_enabled.yml")](https://github.com/newrelic/newrelic-java-agent/blob/bae9e039aa5734994cd18ab061e0cd8cbdec865b/instrumentation-test/src/main/java/com/newrelic/agent/introspec/InstrumentationTestConfig.java#L23) - The `includePrefixes` option defines packages that contain weaved classes, sometimes it is also necessary to include packages that contain instrumentation utility classes. The `configName` option defines a custom yaml config file that should be used by the test.

When writing an instrumentation module that isn't compatible with older Java versions, the `build.gradle` should explicitly define the Java requirements via [Gradle Toolchains](https://docs.gradle.org/current/userguide/toolchains.html). Additionally, a test configuration should be defined to prevent the tests from running on older incompatible Java versions.

```groovy
java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}

test {
    // These instrumentation tests only run on Java 17+ regardless of the -PtestN gradle property that is set.
    onlyIf {
        !project.hasProperty('test8') && !project.hasProperty('test11')
    }
}
```

> [!WARNING]
> One gotcha to be aware of when locally running instrumentation tests that require a newer Java version is that you must run the test with the appropriate gradle test property (e.g. `-Ptest17`). In the above example, if the `-Ptest17` property isn't added then the agent will use Java 8 by default, which will prevent the instrumentation under test from actually loading. The tests will still run and you can debug into the test application code but the instrumentation will not actually apply and thus the `Introspector` will not see any of the data expected from the instrumentation.
> 
> <img width="1000" height="311" alt="gradle-prop" src="https://github.com/user-attachments/assets/d006798f-6723-4cea-a35d-ad16bb163b4c" />

## Running the Verifier For a Module

To run the verifier against a module, run the following gradle task from the root directory:

`newrelic-java-agent % ./gradlew :instrumentation:your-module-name:verifyInstrumentation`

This will write verifier results to the `your-module-name/build/verifier` directory in files named `passes.txt` and `failures.txt`. These files contain:
- `passes.txt`: these library versions should have weaved and did, or should not have weaved and didn't
- `failures.txt`: these library versions should have weaved and didn't, or should not have weaved and did


> [!WARNING]
> If you are running the verifier and your module uses a toolchain to set the Java version, you must switch to that version of Java (or higher) before running the verifier task.
>
> For example, if your project uses a J17 toolchain: 
>
> ```
> java {
>   toolchain {
>      languageVersion.set(JavaLanguageVersion.of(17))
>     }
>  }
>  ```
> Then check out J17 (or higher) before running `verifyInstrumentation`:
>
> ```
> % sdk use java 17.0.1-tem
> % ./gradlew :instrumentation:my-module:verifyInstrumentation
> ```
>
> This is required because the toolchain in the `java` task instructs gradle to *compile* your module with Java 17, but it does **not** tell gradle to run the `verifyInstrumentation` task with Java 17. Gradle will still run `verifyInstrumentation` with whatever version of Java is running locally in your shell. If your shell version is <17, this will throw `INCOMPATIBLE_BYTECODE_VERSION` errors from the weaver when you verify (because your local JVM version is less than the classfile versions in your instrumentation and library bytecode). 


