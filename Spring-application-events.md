# Overview

# Spring application live cycle

As stated in the Spring reference guide, the application events are sent in this order:

* **ApplicationStartingEvent**: at the start of a run but before any processing, except for the registration of listeners and initializers.
* **ApplicationEnvironmentPreparedEvent**: when the Environment to be used in the context is known but before the context is created.
* **ApplicationPreparedEvent**: just before the refresh is started but after bean definitions have been loaded.
* **ApplicationStartedEvent**: after the context has been refreshed but before any application and command-line runners have been called.
* **ApplicationReadyEvent**: after any application and command-line runners have been called. It indicates that the application is ready to service requests.
* **ApplicationFailedEvent**: is sent if there is an exception on startup.


# Implementing application listeners

## ApplicationStartingEvent

## ApplicationEnvironmentPreparedEvent

## ApplicationPreparedEvent

## ApplicationStartedEvent

## ApplicationReadyEvent

## ApplicationFailedEvent


# References

* [Spring application events and listeners](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-spring-application.html#boot-features-application-events-and-listeners).

