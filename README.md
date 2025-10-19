# ☁️ Spring Boot Microservices Project with Eureka, Admin Server, and API Gateway

This project demonstrates a **Spring Cloud microservices architecture** built with **Eureka Server**, **Admin Server**, **API Gateway**, and two microservices (**Producer** and **Consumer**) communicating with each other.  
The setup showcases **service discovery**, **centralized monitoring**, and **API routing** in a clean microservices ecosystem.

---

## 🏗️ Project Overview

| Component | Purpose |
|------------|----------|
| **Eureka Server** | Acts as a Service Registry where all services register themselves and discover others. |
| **Producer Service** | Exposes REST endpoints that provide data to the consumer. |
| **Consumer Service** | Calls the producer service through Eureka for inter-service communication. |
| **Admin Server** | Provides a web dashboard to monitor and manage all registered microservices. |
| **API Gateway** | Serves as a single entry point to route and filter all incoming requests to microservices. |

---

## ⚙️ 1. Eureka Server

### Purpose  
Eureka Server acts as a **Service Registry** that allows microservices to **register themselves** and **discover** other services dynamically without hardcoding their locations.

### Dependencies  
- eureka-server

### Important Properties  
- `server.port` – Port for Eureka server  
- `eureka.client.register-with-eureka=false`  
- `eureka.client.fetch-registry=false`  
- `eureka.instance.hostname=localhost`

---

## ⚙️ 2. Producer & Consumer Microservices

### Purpose  
These two services demonstrate **service-to-service communication** via Eureka.  
- The **Producer** provides data.  
- The **Consumer** fetches data from the Producer using service discovery.  
Both also act as **Admin Clients** to register themselves with the Admin Server.

### Dependencies  
- spring-web  
- eureka-client  
- actuator  
- spring-boot-admin-client  
- spring-cloud-starter-gateway (for API Gateway integration if used as a client)

### Important Properties  
- `server.port` – Unique port for each microservice  
- `spring.application.name` – Logical name for each service  
- `eureka.client.service-url.defaultZone` – Eureka registration URL  
- `spring.boot.admin.client.url` – URL of Admin Server  
- `management.endpoints.web.exposure.include=*` – To expose all actuator endpoints for health checks and monitoring

---

## ⚙️ 3. Admin Server

### Purpose  
Admin Server provides a **central monitoring dashboard** where all microservices (Producer, Consumer, Gateway, etc.) can register and be monitored for their health, metrics, and logs.

### Dependencies  
- spring-boot-admin-server  
- eureka-client

### Important Properties  
- `server.port` – Port for Admin Server  
- `spring.application.name=admin-server`  
- `eureka.client.service-url.defaultZone` – Eureka registration URL  
- `spring.boot.admin.discovery.enabled=true` – Enables discovery of clients via Eureka

---

## ⚙️ 4. API Gateway

### Purpose  
API Gateway acts as a **single entry point** for all client requests.  
It routes, filters, and authenticates requests before forwarding them to the respective microservices (Producer or Consumer).

### Dependencies  
- spring-cloud-starter-gateway  
- eureka-client  
- actuator  
- spring-boot-admin-client

### Important Properties  
- `server.port` – Gateway port  
- `spring.application.name=api-gateway`  
- `eureka.client.service-url.defaultZone` – Eureka registration URL  
- `spring.cloud.gateway.routes` – Routing configuration for microservices  
- `management.endpoints.web.exposure.include=*`

---

## 🚀 Project Startup Order

1. **Start Eureka Server**  
   - Acts as the registry for all services.  
2. **Start Producer and Consumer Services**  
   - Both will register with Eureka and communicate with each other.  
3. **Start Admin Server**  
   - Automatically discovers all registered microservices for monitoring.  
4. **Start API Gateway**  
   - Acts as the entry point for routing requests to the backend services.

---

## 🌿 Author

**Rumaesa**  
*Java Spring Boot & Angular Fullstack Developer*  
💻 Practicing Service Discovery, API Gateway Routing, and Centralized Monitoring in Microservices
