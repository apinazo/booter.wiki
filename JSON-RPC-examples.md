# Overview

JSON-RPC could be more useful than REST in inter-service communications, since it will reduce the traffic overload and gives a simple way to expose services, avoiding all the REST verbosity.

Here is an example of how to use it.

# Configuration

## Dependencies

I'll be using a third party library as it's easy and simple. Just add this dependency to the `pom.xml`.

```xml
<!-- jsonrpc4j
For creating JSON-RPC services.
https://github.com/briandilley/jsonrpc4j -->
<dependency>
    <groupId>com.github.briandilley.jsonrpc4j</groupId>
    <artifactId>jsonrpc4j</artifactId>
    <version>1.5.3</version>
</dependency>
```

## Service

First of all, let's define the service. In order for this to work, there must be both an interface and an implementations. It won't work with a single class.

The interface just define the service's methods.

```java
public interface SampleRPCService {

    String sayHelloWorld(@JsonRpcParam(value = "name") String name);
}
```
The `@JsonRpcParam(value = "name")` gives a name to the parameter, in the JSON-RPC requests.

The implementation of the service could be this one:

```java
@Service
public class SampleRPRCServiceImpl implements SampleRPCService {

    public String sayHelloWorld(String name) {
        return "Hello world, " + name;
    }
}
```

Note that the service is declared as a Spring `bean`, annotated with `@Service`. This is mandatory to inject it as shown later.

## Configuration

The configuration is a normal `@Configuration`, defining a `@Bean` for each service class to expose through JSON-RPC. The bean will be of type `JsonServiceExporter` and will be built using the service interface declared above, so the `@Service` implementation is injected.

```Java
@Configuration
public class RPCConfiguration {

    @Bean(name = "/rpc/sample")
    public JsonServiceExporter jsonServiceExporter(SampleRPCService sampleRPCService) {
        JsonServiceExporter exporter = new JsonServiceExporter();
        exporter.setService(sampleRPCService);
        exporter.setServiceInterface(SampleRPCService.class);
        return exporter;
    }
}
```
The `name = "/rpc/sample"` declares the path the service will have in the context.

# Consuming the service

Once the app is up, consuming the service is very similar to doing so with a REST service. 

* The path is the one defined in the bean. In this example: `/rpc/sample`.
* The payload will content the name

     * Example request:
     * curl -v -H "Content-Type: application/json" -d "{\"id\":0, \"method\":\"sayHelloWorld\", \"params\":[\"John Doe\"]}" http://localhost:8001/rpc/sample
     *
     * Request using named params:
     * curl -i -H "Content-Type: application/json" -d "{\"id\":0, \"method\":\"sayHelloWorld\", \"params\":{\"name\":\"John Doe\"} }" http://localhost:8001/rpc/sample






