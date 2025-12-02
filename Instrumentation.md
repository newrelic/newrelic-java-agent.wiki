# About

This document details how to troubleshoot and configure the instrumentation being loaded for an application monitored by the New Relic Java agent.

At a very high level, the Java agent defines classes to be transformed, intercepts those classes as they are being loaded, transforms the classes by modifying the bytecode to inject agent hooks into them, and then passes the transformed classes to the classloader to be utilized within the JVM.

## Instrumentation Types

### Pointcut Instrumentation

Pointcuts are a legacy form of instrumentation where a class to be transformed was defined using the [@PointCut](https://github.com/newrelic/newrelic-java-agent/blob/main/newrelic-agent/src/main/java/com/newrelic/agent/instrumentation/pointcuts/PointCut.java) annotation. When it comes to the Java agent's out of the box instrumentation, pointcuts have largely been phased out in favor of weave instrumentation modules, however a few legacy [pointcuts](https://github.com/newrelic/newrelic-java-agent/tree/main/newrelic-agent/src/main/java/com/newrelic/agent/instrumentation/pointcuts) remain and may be loaded for an application.

Pointcuts can also be defined via [custom XML instrumentation](https://docs.newrelic.com/docs/apm/agents/java-agent/custom-instrumentation/java-instrumentation-xml/) (e.g. [XML examples](https://docs.newrelic.com/docs/apm/agents/java-agent/custom-instrumentation/java-xml-instrumentation-examples/)) that is loaded from the agent's extensions directory.

When using the [Custom Instrumentation Editor](https://docs.newrelic.com/docs/apm/agents/java-agent/custom-instrumentation/custom-instrumentation-editor-instrument-ui/) in the UI, it essentially generates XML pointcuts and sends them down to the agent to be applied. In this scenario, they are loaded in-memory rather than from the agent's extensions directory.

### Weaver Instrumentation

The New Relic [weaver](https://github.com/newrelic/newrelic-java-agent/tree/main/newrelic-agent/src/main/java/com/newrelic/agent/instrumentation/weaver) was introduced as a more modern and powerful replacement for legacy pointcuts. The weaver provides a comprehensive set of [APIs](https://github.com/newrelic/newrelic-java-agent/tree/main/newrelic-weaver-api/src/main/java/com/newrelic/api/agent/weaver) that are better suited for instrumenting complex frameworks and libraries.

The vast majority of the Java agent's out of the box instrumentation is defined as [weaver instrumentation modules](https://github.com/newrelic/newrelic-java-agent/tree/main/instrumentation).

Custom weaver instrumentation modules can also be loaded from the agent's extensions directory, however writing such instrumentation is highly complex and requires an in-depth understanding of the weaver (see [Working With The Weaver](https://github.com/newrelic/newrelic-java-agent/wiki/Working-With-The-Weaver)).

## How To Find Instrumentation Supported Range

## Loaded Instrumentation

## Disabling Instrumentation

### Class Transformer

### Lite Mode

### Config


