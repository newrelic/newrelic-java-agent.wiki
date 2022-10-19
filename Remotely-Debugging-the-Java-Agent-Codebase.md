# Debugging With the Java Agent

This document details how to remotely debug the Java agent codebase with [IntelliJ IDEA](https://www.jetbrains.com/idea/), which is the IDE of choice for developers on the Java agent team. Instructions should be somewhat similar for other IDEs but you will need to refer to their documentation.

This documentation is provided as general guidance for those interested in better understanding the Java agent codebase or actively contributing to the project. The Java agent team cannot directly assist users following this guide but we encourage you to file an issue if any mistakes or points of clarification need to be addressed.

## Prerequisites

The following requirements must be met before you can remotely debug the Java agent codebase:
* You must [clone the Java agent repo](https://github.com/newrelic/newrelic-java-agent).
* You must [install a compatible JDK](https://github.com/newrelic/newrelic-java-agent#jdk-requirements).
* You must [install IntelliJ IDEA](https://www.jetbrains.com/idea/) (the free Community Edition is sufficient).
* You must be able to [build the Java agent with gradle](https://github.com/newrelic/newrelic-java-agent#building).
* You must [setup IntelliJ IDEA for the Java agent project](https://github.com/newrelic/newrelic-java-agent#intellij-idea-setup).
* You must have a Java agent jar, whether built yourself from source code or downloaded from the [officially published versions](https://download.newrelic.com/newrelic/java-agent/newrelic-agent/). **Note:** If you want to debug one of the officially published versions of the Java agent then you must make sure to also check out the tag for that version (e.g. `git checkout v7.10.0`) in the cloned agent repo or else you may encounter a source code mismatch between the jar and repo while debugging.
* You must [configure the Java agent](https://docs.newrelic.com/docs/apm/agents/java-agent/configuration/java-agent-configuration-config-file/) with a valid license key and app name. This can be done via the agent yaml file, system properties, or environment variable.

## Attach Java Agent to an Application and Remotely Debug the Agent Codebase

This example illustrates how to attach the Java agent to the [Spring Boot Pet Clinic](https://github.com/spring-projects/spring-petclinic) application and remotely debug into the agent code as the Pet Clinic application is exercised.

### Agent Project in IntelliJ IDEA

First, create a `Remote JVM Debug` [run configuration](https://www.jetbrains.com/help/idea/run-debug-configuration.html) for the Java agent project. This will generate a command line argument that any Java application can be started with which will allow the agent project to remotely connect to it. 

**Note:** By default the command line argument specifies `suspend=n` which means that the application will not wait for another process to remotely connect to it before starting up. If you want to debug early lifecycle agent logic then instead set `suspend=y` which will prevent your application from starting until the agent's remote debugger has been attached to the process.

<img width="900" alt="agent-remote-debug-run-config" src="https://user-images.githubusercontent.com/3496648/196562381-e99959c8-3f62-4d8d-b8e9-ab07f5c51201.png">

### Application Project in IntelliJ IDEA

Now, create a [run configuration](https://www.jetbrains.com/help/idea/run-debug-configuration.html) for the Pet Clinic application. If you simply run the application a run config will automatically be created (see screenshot). Alternatively, a run config can be manually created.

<img width="900" alt="create-pet-clinic-run-config" src="https://user-images.githubusercontent.com/3496648/196554608-5372ac1c-429c-4db1-a511-2ad879d3060e.png">

Choose `Modify options` in the `PetClinicApplication` run config and select `Add VM options`. Add the `-agentlib` remote debug option, the `-javaagent` option to attach the agent jar, and system properties to configure the agent with a license key and app name (see screenshot).

<img width="900" alt="update-pet-clinic-run-config" src="https://user-images.githubusercontent.com/3496648/196566201-ea4bf564-070d-49d1-b5e5-e9f7961adceb.png">

### Debugging in IntelliJ IDEA

At this point, everything is ready to start debugging.

Run the `PetClinicApplication` application using the run config created earlier. You should see log output indicating that it is listening for a remote debugger to attach as well as startup logging from the Java agent. **Note:** If you encounter an error stating `Cannot load this JVM TI agent twice` see the [Caveats](#caveats) section below for details on a fix.

<img width="900" alt="start-pet-clinic" src="https://user-images.githubusercontent.com/3496648/196567835-93b61250-2377-4ead-be5b-3d50a409ac00.png">

Add debug breakpoints to any code of interest in the Java agent project. Start the debugger in the agent project using the previously created run config. You should see console output indicating that the debugger has attached to the remote application process. Exercise code paths in the application to hit your debug breakpoints.

<img width="900" alt="debug-agent" src="https://user-images.githubusercontent.com/3496648/196568936-b30d6452-a3a3-43bb-8077-bf0efce9e387.png">

## Caveats

* You cannot add debug breakpoints to weaved framework/library classes in instrumentation modules, as the debugger will not stop on them, however you can add them to any New Relic utility classes that may exist in instrumentation modules.
* If you encounter the error `Cannot load this JVM TI agent twice, check your java command line for duplicate jdwp options.` when starting your application then go to the IntelliJ IDEA `Preferences` menu and change the gradle settings to `Build and run using IntelliJ IDEA` (see screenshot).

<img width="900" alt="jvm-ti-agent" src="https://user-images.githubusercontent.com/3496648/196569147-574454fc-89c6-4f45-af2f-283e299ad27e.png">