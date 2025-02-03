# GitHub Wiki for Spring Cloud Microservices Project

This wiki provides comprehensive documentation for the Spring Cloud Microservices project. It serves as a guide to understand, configure, and maintain the project components.

---

## Table of Contents

1. [[Overview](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#overview)](#overview)
2. [[Architecture](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#architecture)](#architecture)
3. [[Prerequisites](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#prerequisites)](#prerequisites)
4. [[Services](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#services)](#services)
   - [[Eureka Server](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#eureka-server)](#eureka-server)
   - [[API Gateway](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#api-gateway)](#api-gateway)
   - [[User Service](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#user-service)](#user-service)
   - [[Spring Boot Admin](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#spring-boot-admin)](#spring-boot-admin)
5. [[Setup Instructions](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#setup-instructions)](#setup-instructions)
6. [[Configuration](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#configuration)](#configuration)
7. [[Troubleshooting](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#troubleshooting)](#troubleshooting)
8. [[FAQs](https://chatgpt.com/c/6799f222-34e4-800d-be54-e60c754c0ca6#faqs)](#faqs)

---

## Overview

The Spring Cloud Microservices project demonstrates how to build a scalable and distributed architecture using the following technologies:
- **Spring Boot** for building services.
- **Spring Cloud** for service discovery, gateway routing, and monitoring.
- **Eureka Server** for service discovery.
- **API Gateway** for routing requests.
- **Spring Boot Admin** for monitoring and management.

---

## Architecture

The project consists of the following components:

- **Eureka Server**: Centralized service registry.
- **API Gateway**: A single entry point to route requests to services.
- **User Service**: A microservice registered with Eureka.
- **Spring Boot Admin**: Monitors all Spring Boot services.

### Diagram
```
[Client] --> [API Gateway] --> [User Service]
                   \
                    --> [Eureka Server] --> [Spring Boot Admin]
```

---

## Prerequisites

- Java 11 or later
- Maven 3.6+
- Docker (optional)
- IDE (e.g., IntelliJ IDEA, Eclipse)

---

## Services

### Eureka Server

- **Port**: 8761
- **Role**: Service registry for microservices.
- **Key Endpoint**: `http://localhost:8761`

### API Gateway

- **Port**: 8080
- **Role**: Routes client requests to appropriate microservices.
- **Key Endpoint**: `http://localhost:8080`

### User Service

- **Port**: 8081
- **Role**: Example microservice for user management.

### Spring Boot Admin

- **Port**: 9090
- **Role**: Monitoring and managing Spring Boot applications.
- **Key Endpoint**: `http://localhost:9090`

---

## Setup Instructions

### Step 1: Clone Repository
```bash
git clone https://github.com/your-repo/microservices-architecture.git
cd microservices-architecture
```

### Step 2: Build Services
```bash
mvn clean install
```

### Step 3: Start Services
Start each service in the following order:
1. **Eureka Server**:
    ```bash
    cd eureka-server
    mvn spring-boot:run
    ```
2. **Spring Boot Admin**:
    ```bash
    cd spring-admin
    mvn spring-boot:run
    ```
3. **API Gateway**:
    ```bash
    cd api-gateway
    mvn spring-boot:run
    ```
4. **User Service**:
    ```bash
    cd user-service
    mvn spring-boot:run
    ```

---

## Configuration

### Eureka Server
```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

### Spring Boot Admin
```yaml
server:
  port: 9090

spring:
  application:
    name: spring-admin

  boot:
    admin:
      discovery:
        enabled: true

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
    register-with-eureka: true
    fetch-registry: true
```

### API Gateway
```yaml
server:
  port: 8080

spring:
  application:
    name: api-gateway

  cloud:
    gateway:
      discovery:
        locator:
          enabled: true
          lower-case-service-id: true
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/users/**

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
    register-with-eureka: true
    fetch-registry: true
```

---

## Troubleshooting

### Common Issues

1. **Service Offline in Spring Boot Admin**
    - Ensure `management.endpoints.web.exposure.include=health,info` is set in the service's `application.yml`.
    - Restart services to refresh stale instances.

2. **Failed to Resolve Hostname**
    - Use `prefer-ip-address: true` in all services' configurations.
    - Verify DNS configuration if not using `localhost`.

---

## FAQs

### Why is Spring Boot Admin showing instances as offline?
Ensure all services are registered with Eureka and the `management.*` endpoints are exposed.

### How do I update the configuration of a service?
Modify the respective `application.yml` file, rebuild the service, and restart it.

