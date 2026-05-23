# Eureka Service Discovery Server

A standalone Netflix Eureka Server built with Spring Boot and Spring Cloud, providing dynamic service registration and discovery for microservices.

---

## Table of Contents
- [What is Eureka Server?](#what-is-eureka-server)
- [Why Do We Need a Eureka Server?](#why-do-we-need-a-eureka-server)
- [Project Configuration & Setup](#project-configuration--setup)
- [Dependencies Used](#dependencies-used)
- [Application Properties Explained (`application.yaml`)](#application-properties-explained-applicationyaml)
- [Troubleshooting & AI Fixes (Startup Resolution)](#troubleshooting--ai-fixes-startup-resolution)
- [How to Run](#how-to-run)

---

## What is Eureka Server?

**Netflix Eureka** is a REST-based service registry and discovery tool. In a microservices architecture, a Eureka Server acts as a central phonebook or directory of all active service instances. 
* **Registry:** A database storing the network locations (IP address, port, and status) of all microservice instances.
* **Clients:** The microservices themselves (e.g., Order Service, Payment Service) that register with the server and query it to locate other services.

---

## Why Do We Need a Eureka Server?

In monolithic applications, services call each other via local calls. In microservices, services reside on different host names and ports, often dynamically scaling up or down, or recovering on new IP addresses.

Without Eureka (Service Discovery):
* **Hardcoded Endpoints:** You would have to hardcode service URLs in configuration files. If an instance IP changes or auto-scales, calls will fail.
* **Load Balancing Complexity:** It is difficult to distribute load dynamically across multiple instances without a separate load balancer.

With Eureka (Service Discovery):
1. **Dynamic Service Registration:** As soon as a microservice instance boots up, it automatically registers its current host and port with the Eureka Server.
2. **Dynamic Service Discovery:** When Service A wants to call Service B, it doesn't need to know Service B's exact IP address. It queries the Eureka Server by service name (e.g., `payment-service`) to obtain the current dynamic location.
3. **Decoupled Architecture:** Eliminates the need for manual configuration updates when services scale up or down.
4. **Health Monitoring:** Eureka Server expects heartbeats from registered clients. If an instance stops sending heartbeats, it is automatically removed from the registry, preventing bad requests.

---

## Project Configuration & Setup

This Eureka Server is configured as a **standalone instance** (ideal for development and testing) where the server does not attempt to cluster or replicate registry data with other peer Eureka servers.

### Steps to Configure the Server:
1. **Bootstrap Spring Boot:** Set up a Spring Boot project with Java 25.
2. **Add Spring Cloud BOM:** Include `spring-cloud-dependencies` in `dependencyManagement` to manage versions safely.
3. **Add Eureka Server Dependency:** Add the `spring-cloud-starter-netflix-eureka-server` starter.
4. **Annotate the Entrypoint:** Add the `@EnableEurekaServer` annotation to the main application class.
5. **Configure application.yaml:** Adjust server settings, ports, and turn off self-registration.

---

## Dependencies Used

The application manages dependencies using Maven (`pom.xml`).

| Dependency Group & Artifact | Description |
| :--- | :--- |
| **`org.springframework.boot:spring-boot-starter-parent:4.0.6`** | Provides baseline configurations, dependency versions, and compiler defaults. |
| **`org.springframework.cloud:spring-cloud-dependencies:2025.1.1`** | Spring Cloud Release Train BOM for dependency version alignment. |
| **`org.springframework.cloud:spring-cloud-starter-netflix-eureka-server`** | The core starter that bundles the Eureka Server, Spring Cloud Netflix integration, and Jersey HTTP client. |
| **`org.springframework.boot:spring-boot-starter-test`** | Base testing starter for unit and integration testing. |

---

## Application Properties Explained (`application.yaml`)

Here is the exact contents of our [`src/main/resources/application.yaml`](file:///Users/ganesh/Documents/Peronal/eureka/src/main/resources/application.yaml):

```yaml
server:
  port: 8761

spring:
  application:
    name: eureka

eureka:
  client:
    registerWithEureka: false
    fetchRegistry: false
```

### Property Details:

* #### `server.port: 8761`
  Configures the embedded Tomcat server to run on port `8761`. Port `8761` is the conventional, community-standard port designated for Eureka dashboards and API endpoints.

* #### `spring.application.name: eureka`
  Defines the logical name of this Spring Boot application. This identifier will appear on the Eureka Dashboard as the name of the service.

* #### `eureka.client.registerWithEureka: false`
  * **Default:** `true`
  * **Why `false`?** By default, every Eureka instance is also a Eureka Client and will attempt to register itself with the server registry. Because this application *is* the Eureka Server and we are running a standalone setup (no peer clustering), we set this to `false` to prevent the server from registering with itself.

* #### `eureka.client.fetchRegistry: false`
  * **Default:** `true`
  * **Why `false`?** When `true`, the local client cache pulls the registry database periodically from peer Eureka Servers. Since this is a standalone server instance and has no peer registry to mirror, setting this to `false` avoids unnecessary background polling.

---

## Troubleshooting & AI Fixes (Startup Resolution)

### The Startup Crash:
Initially, the application failed to start with a severe `NoSuchBeanDefinitionException` and a cascading `NullPointerException`:

```text
Caused by: org.springframework.beans.factory.NoSuchBeanDefinitionException: No qualifying bean of type 'com.netflix.discovery.shared.transport.jersey.TransportClientFactories<?>' available...

Caused by: java.lang.NullPointerException: Cannot invoke "org.springframework.cloud.netflix.eureka.CloudEurekaClient.getApplications()" because the return value of "org.springframework.cloud.netflix.eureka.serviceregistry.EurekaRegistration.getEurekaClient()" is null
```

### The Root Cause:
The application had Eureka Server dependencies on the classpath, but the main Spring Boot entrypoint class [`EurekaApplication.java`](file:///Users/ganesh/Documents/Peronal/eureka/src/main/java/com/ganeshpandey/eureka/EurekaApplication.java) was only annotated with `@SpringBootApplication`. 

Without the specific `@EnableEurekaServer` annotation, Spring did not boot the registry engine or initialize the server-side beans. As a result, the application tried to auto-configure as a generic *Eureka Client* instead. However, since the client components were explicitly deactivated in `application.yaml` (`registerWithEureka: false` and `fetchRegistry: false`), the required auto-wired beans (like Jersey's transport factories) were never created, leading to context initialization failure.

### The AI Solution:
I updated [`EurekaApplication.java`](file:///Users/ganesh/Documents/Peronal/eureka/src/main/java/com/ganeshpandey/eureka/EurekaApplication.java) to include `@EnableEurekaServer`:

```diff
package com.ganeshpandey.eureka;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
+import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
+@EnableEurekaServer
public class EurekaApplication {

	public static void main(String[] args) {
		SpringApplication.run(EurekaApplication.class, args);
	}

}
```

This properly triggers Spring Boot's autoconfiguration for Eureka Server contexts, resolving all startup exceptions.

---

## How to Run

To build and start the Eureka Server, open your terminal at the root of the project and execute:

```bash
mvn clean spring-boot:run
```

Once the application is up, navigate to the Eureka Dashboard web interface:
👉 **[http://localhost:8761/](http://localhost:8761/)**
