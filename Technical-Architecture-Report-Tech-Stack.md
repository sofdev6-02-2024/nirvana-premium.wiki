# Technical Architecture Report Tech Stack

## Table of Contents

<!--toc:start-->

- [Technical Architecture Report](#technical-architecture-report-tech-stack)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [System Architecture Overview](#system-architecture-overview)
  - [1. Frontend (Next.js)](#1-frontend-nextjs)
  - [2. API Gateway (Ocelot)](#2-api-gateway-ocelot)
  - [3. Service Registry and Discovery (Consul)](#3-service-registry-and-discovery-consul)
  - [4. Microservices](#4-microservices)
    - [Shared Architecture](#shared-architecture)
    - [Individual Services](#individual-services)
  - [5. Message Bus (RabbitMQ)](#5-message-bus-rabbitmq)
  - [6. Logging Service (Seq)](#6-logging-service-seq)
  - [7. Monitoring and Observability (OpenTelemetry)](#7-monitoring-and-observability-opentelemetry)
  - [8. Databases](#8-databases)
  - [9. Containerization (Docker)](#9-containerization-docker)
  - [10. CI/CD and Deployment](#10-cicd-and-deployment)
  - [11. Additional Technical Considerations](#11-additional-technical-considerations)
    - [Data Persistence](#data-persistence)
    - [Inter-Service Communication](#inter-service-communication)
    - [Security](#security)
    - [Scalability](#scalability)
    - [API Documentation](#api-documentation)
    - [Error Handling and Resilience](#error-handling-and-resilience)
    - [Performance Optimization](#performance-optimization)
  - [Conclusion](#conclusion)
  - [References](#references)
  <!--toc:end-->

---

## Introduction

This technical report outlines the high-level architecture of our software
system, detailing each component, its responsibilities, technologies used, and
interactions within the ecosystem. The architecture is designed to ensure
scalability, maintainability, security, and optimal performance, leveraging
modern frameworks and best practices.

## System Architecture Overview

The system comprises a frontend built with Next.js, an API Gateway using Ocelot,
a service registry and discovery mechanism with Consul, consolidated
microservices handling distinct business capabilities, and supporting
infrastructure components such as a message bus, logging service, and monitoring
tools. The entire ecosystem is containerized using Docker and managed through
CI/CD pipelines for streamlined deployments.

## 1. Frontend (Next.js)

- **Framework**: [Next.js](https://nextjs.org/) (React)
- **Responsibilities**:
  - **User Interface (UI)**: Provides an interactive and responsive interface
    for users.
  - **Server-Side Rendering (SSR)**: Enhances performance and SEO by rendering
    pages on the server.
  - **Routing**: Manages both dynamic and static routes for seamless navigation.
  - **SEO Optimization**: Implements best practices to improve search engine
    visibility.
  - **API Integration**: Communicates with backend services via RESTful APIs.
  - **Authentication**: Integrates directly with Firebase Authentication for
    user management and authentication.
- **Deployment**: [Vercel](https://vercel.com/)
  - **Features**:
    - Automatic deployments on every push.
    - Preview deployments for pull requests.
    - Optimized performance and global CDN distribution.

## 2. API Gateway (Ocelot)

- **Technology**: [Ocelot](https://github.com/ThreeMammals/Ocelot) running on
  ASP.NET Core
- **Responsibilities**:
  - **Single Entry Point**: Acts as the main access point for all client
    requests.
  - **Request Routing**: Directs incoming HTTP requests to the appropriate
    microservices.
  - **Authentication Validation**: Validates JWT tokens issued by Firebase
    Authentication.
  - **Rate Limiting**: Implements rate limiting to prevent API abuse.
  - **Retry Policies**: Utilizes Polly for implementing retry policies and
    circuit breakers.
- **Integration**:
  - **Service Discovery**: Connects with Consul to dynamically discover service
    instances.

## 3. Service Registry and Discovery (Consul)

- **Technology**: [Consul](https://www.consul.io/)
- **Responsibilities**:
  - **Dynamic Service Registration**: Automatically registers microservices as
    they become available.
  - **Service Discovery**: Enables services to locate each other without
    hard-coded addresses.
  - **Health Monitoring**: Performs health checks to ensure services are
    operational.
  - **Configuration Storage**: Maintains key-value pairs for distributed
    configuration management.

## 4. Microservices

### Shared Architecture

All microservices share a common architectural foundation to ensure consistency,
scalability, and maintainability.

- **Framework**: [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/)
- **Object-Relational Mapping (ORM)**:
  [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)
- **Validation**: [FluentValidation](https://fluentvalidation.net/) for
  enforcing business rules.
- **Object Mapping**: [AutoMapper](https://automapper.org/) for transforming
  data between layers.
- **Mediator Pattern**: [MediatR](https://github.com/jbogard/MediatR) to
  decouple request handling.
- **Logging**: [Serilog](https://serilog.net/) for structured logging with
  [Seq](https://datalust.co/seq) integration.
- **Metrics and Tracing**: [OpenTelemetry](https://opentelemetry.io/) for
  observability.
- **Service Registration**: Integrated with Consul for dynamic discovery.
- **Database**: [PostgreSQL](https://www.postgresql.org/)
- **Caching**: [Redis](https://redis.io/) for distributed caching

### Individual Services

1. **Users & Jobs Service**

   - **Functions**:
     - User registration, authentication, and profile management
     - Role-based access control (RBAC)
     - Job posting and management
     - Job search with advanced filters
     - Application tracking
   - **Database**: PostgreSQL

2. **Communication Service**

   - **Functions**:
     - Real-time messaging using WebSockets
     - Push notifications for mobile and desktop
     - Email notifications
     - Message and notification history management
   - **Database**: PostgreSQL
   - **Additional Technologies**:
     - [SignalR](https://dotnet.microsoft.com/apps/aspnet/signalr) for real-time
       communication
     - [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
       for push notifications

3. **AI Service**
   - **Functions**:
     - AI-based CV and profile suggestions
     - Content moderation for job postings and user-generated content
     - Skill recommendation based on market trends
   - **Database**: PostgreSQL
   - **Additional Technologies**:
     - Integration with OpenAI API or similar language models
     - [ML.NET](https://dotnet.microsoft.com/apps/machinelearning-ai/ml-dotnet)
       for custom machine learning models

## 5. Message Bus (RabbitMQ)

- **Technology**: [RabbitMQ](https://www.rabbitmq.com/)
- **Function**: Facilitates asynchronous communication between microservices
  through message queues, enabling loose coupling, improved scalability, and
  enhanced fault tolerance.

## 6. Logging Service (Seq)

- **Technology**: [Seq](https://datalust.co/seq)
- **Function**: Centralizes and visualizes structured logs from all
  microservices, allowing for real-time log analysis, troubleshooting, and
  monitoring.

## 7. Monitoring and Observability (OpenTelemetry)

- **Technology**: [OpenTelemetry](https://opentelemetry.io/)
- **Functions**:
  - **Metrics Collection**: Gathers performance metrics from various components.
  - **Distributed Tracing**: Tracks the flow of requests across microservices to
    identify bottlenecks and performance issues.
  - **Data Export**: Sends collected data to observability backends for analysis
    and visualization.
- **Integration**: [Grafana](https://grafana.com/) and
  [Prometheus](https://prometheus.io/) for metrics visualization and alerting.

## 8. Databases

- **PostgreSQL**:
  - **Usage**: Primary database for all microservices.
  - **Advantages**: Robust support for complex queries, transactions, and data
    integrity.
- **Redis**:
  - **Usage**: Distributed caching to improve performance and reduce database
    load.
  - **Functions**: Session storage, request caching, and distributed locking.

## 9. Containerization (Docker)

- **Technology**: [Docker](https://www.docker.com/)
- **Function**: Packages microservices and infrastructure components into
  containers, ensuring consistency across development, testing, and production
  environments. Facilitates scalable and efficient deployments.
- **Orchestration**: [Kubernetes](https://kubernetes.io/) for container
  orchestration and management in production.

## 10. CI/CD and Deployment

- **Continuous Integration/Continuous Deployment (CI/CD)**:
  - **Tool**: [GitHub Actions](https://github.com/features/actions)
  - **Functions**:
    - Automates build, test, and deployment pipelines.
    - Ensures code quality through automated testing and static code analysis.
    - Enables rapid and reliable deployments.
- **Deployment Targets**:
  - **Backend**: [Render](https://render.com/) handles the deployment of
    microservices, offering features like auto-scaling and zero-downtime
    deployments.
  - **Frontend**: [Vercel](https://vercel.com/) manages the deployment of the
    Next.js frontend, providing seamless integration with GitHub and instant
    rollbacks.

## 11. Additional Technical Considerations

### Data Persistence

- **Entity Framework Core**:
  - Utilized as the ORM for interacting with PostgreSQL databases.
  - Implements the repository and unit of work patterns for data access
    abstraction.
  - Manages database migrations to maintain schema versioning and consistency.
- **Database Optimization**:
  - Implements indexes tailored to each microservice's query patterns.
  - Employs query optimization techniques to enhance performance.
  - Utilizes database partitioning for large-scale data management.

### Inter-Service Communication

- **Asynchronous Communication**:
  - Managed by RabbitMQ, allowing microservices to communicate via message
    queues without tight coupling.
  - Implements the outbox pattern for ensuring message delivery and maintaining
    data consistency across services.
- **Synchronous Communication**:
  - Handled through HTTP calls facilitated by the Ocelot API Gateway, enabling
    real-time interactions.
  - Implements retry policies and circuit breakers using Polly to enhance
    resilience.

### Security

- **Authentication**:
  - Managed via Firebase Authentication, issuing and validating JWT tokens to
    secure API endpoints.
  - Implements refresh token rotation for enhanced security.
- **Data Protection**:
  - All communications are secured using HTTPS/TLS to ensure data
    confidentiality and integrity.
  - Sensitive data within databases is encrypted at rest and in transit.
  - Implements data masking for sensitive information in logs and error
    messages.
- **API Security**:
  - Implements rate limiting and throttling to prevent abuse.
  - Uses OAuth 2.0 and OpenID Connect for secure authorization flows.

### Scalability

- **Horizontal Scaling**:
  - Microservices are designed to be stateless, facilitating horizontal scaling
    by adding or removing instances based on demand.
  - Utilizes Kubernetes horizontal pod autoscaler for automatic scaling based on
    CPU and memory metrics.
- **Database Scaling**:
  - Implements read replicas for PostgreSQL to distribute read traffic.
  - Utilizes database sharding for high-volume data services.

### API Documentation

- **OpenAPI (Swagger)**:
  - Each microservice utilizes OpenAPI to generate interactive and up-to-date
    API documentation.
  - Implements API versioning to manage changes and ensure backward
    compatibility.

### Error Handling and Resilience

- **Centralized Error Handling**:
  - Implements a global exception handling middleware in each microservice.
  - Utilizes Polly for implementing retry policies, circuit breakers, and
    bulkheads.

### Performance Optimization

- **Caching Strategy**:
  - Implements a multi-level caching strategy using Redis and in-memory caching.
  - Utilizes cache-aside and write-through patterns for data consistency.
- **Asynchronous Processing**:
  - Leverages asynchronous programming models in ASP.NET Core for improved
    throughput.

## Conclusion

The updated architecture leverages modern technologies and best practices to
build a scalable, maintainable, and secure system. By consolidating
microservices and improving the overall structure, we've enhanced system
efficiency while maintaining modularity. The direct integration of Firebase
Authentication with the frontend simplifies the authentication flow. The
implementation of advanced caching strategies, robust security measures, and
comprehensive monitoring ensures the system remains performant, secure, and
observable as it scales to meet future demands.

---

## References

- [Next.js Documentation](https://nextjs.org/docs)
- [Ocelot Documentation](https://ocelot.readthedocs.io/en/latest/)
- [Consul Documentation](https://www.consul.io/docs)
- [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Redis Documentation](https://redis.io)
- [RabbitMQ Documentation](https://www.rabbitmq.com/documentation.html)
- [Seq Documentation](https://docs.datalust.co/docs)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Render Documentation](https://render.com/docs)
- [Vercel Documentation](https://vercel.com/docs)
- [Polly Documentation](https://github.com/App-vNext/Polly)
- [Redis Documentation](https://redis.io/documentation)
- [Linkerd Documentation](https://linkerd.io/2.11/getting-started/)
