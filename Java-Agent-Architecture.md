# About

The Java Agent is responsible for instrumenting applications running on the Java Virtual Machine (JVM). The agent extracts performance and analytic information from the JVM and sends it to data services. While the overall architecture here is largely accurate there are some aspects that will drift out of sync over time.

<img alt="image" src="https://github.com/user-attachments/assets/6d124ed3-2ffb-4d72-a34f-4f1fd997adb7" />

## Instrumentation

The Java agent adds instrumentation by intercepting classes as they are loading and modifying the actual bytes.

<img alt="image" src="https://github.com/user-attachments/assets/2b558012-91aa-4af9-b7f9-ce7d5b6b0d6a" />

The Java agent uses the `-javaagent` [flag](https://docs.oracle.com/javase/7/docs/api/java/lang/instrument/package-summary.html) to tell the JVM an agent is running. This causes the agent's `premain` method to run prior to the main application. In the `premain`, the Java agent reads its configuration file, sets up services, and registers [ClassFileTransformers](https://docs.oracle.com/javase/7/docs/api/java/lang/instrument/ClassFileTransformer.html) with the JVM. Each `ClassFileTransformer` receives the bytes of every class prior to the class being fully loaded into the JVM. This allows the Java agent to add instrumentation before and after every method of interest.

<img alt="image" src="https://github.com/user-attachments/assets/a9ad5656-8265-4ddb-9263-3b7a3da59740" />

While the agent has many `ClassFileTransformer`s, the main transformer is the `InstrumentationContextManager`. This transformer hooks up the weaver, the code responsible for adding the instrumentation to classes. For the other transformers, see the [ClassTransformerService](https://github.com/newrelic/newrelic-java-agent/blob/main/newrelic-agent/src/main/java/com/newrelic/agent/instrumentation/ClassTransformerService.java).