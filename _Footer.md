The Flight Booking Management System is designed using an Event-Driven Microservices Architecture.

The system is composed of independent microservices that:

Own their own database (Database-per-Service pattern)

Communicate asynchronously using events

Can be deployed and scaled independently

Are loosely coupled

Instead of direct service-to-service calls, services communicate through an Event Broker (Kafka / RabbitMQ).

This ensures high scalability, resilience, and flexibility.