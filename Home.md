# 1. Introduction
GreenHub labs is an open-source automation and monitoring platform for self-sufficient gardens and chicken coops. The backend is the brain of the system, responsible for processing sensor data, applying business logic, triggering automated actions (like irrigation), and providing APIs for system configuration and monitoring.

This documentation provides a detailed overview of the backend architecture, its core principles, business rules, and how it interacts with the IoT nodes and external clients.

## Core Principles
- Distributed & Resilient: The system is designed with a distributed architecture to ensure scalability and fault tolerance.

- Event-driven: Sensor data and commands are handled through Kafka-based asynchronous events.

- Domain-Driven Design: Business logic is structured into well-defined domains following DDD principles.

- Modular & Extensible: Easily adaptable to new use cases, sensors, and crops.

## What the backend does
- Collects data from IoT nodes via Kafka (e.g., humidity, light, temperature).

- Applies rules to decide when to water, alert, or log actions.

- Provides REST/GraphQL APIs for configuring garden beds, crops, devices, and users.

- Stores and exposes historical data for monitoring and analytics.

- Sends commands to IoT nodes when certain conditions are met (e.g. irrigation needed).

- Manages modes (e.g. “night mode”, maintenance) and error recovery strategies.