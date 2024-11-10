# Paralax Framework

## Overview
**Paralax Framework** is an open-source .NET framework designed for building scalable and resilient microservice architectures. Optimized for .NET 9.0, it provides essential components for high-performance distributed systems, including modules for encryption, CQRS, logging, messaging, persistence, cloud integration, and HTTP services. Its modular design allows developers to use only the components they need, making it flexible and easy to integrate into any microservice project.

## Key Features
- **Modular & Extensible**: Customize your services by selecting only the necessary modules.
- **Security-First**: Includes encryption, hashing, signing, and secrets management.
- **Advanced CQRS & Event Sourcing**: Full support for scalable applications with the CQRS pattern.
- **Message Brokering**: Integration with RabbitMQ, Kafka, and other message brokers.
- **HTTP & Web API**: Includes a robust HTTP client, server support, and API gateway integration.
- **Cloud-Native**: Optimized for Kubernetes and Docker.
- **Observability**: Logging, metrics, and distributed tracing through OpenTelemetry and Jaeger.
- **Persistence**: Integrations with MongoDB, Redis, and Consul.
- **API Documentation**: Automatic API documentation with Swagger and ReDoc.

## Getting Started

### Prerequisites
- **.NET 9.0 SDK** or **.NET 8.x SDK**
- A container platform (e.g., Docker, Kubernetes) for cloud-native applications.

### Installation
Install the core framework and its components via NuGet:
```bash
dotnet add package Paralax
dotnet add package Paralax.Auth
dotnet add package Paralax.CQRS
dotnet add package Paralax.Logging
dotnet add package Paralax.MessageBrokers
```
For additional features:
```bash
dotnet add package Paralax.HTTP
dotnet add package Paralax.WebAPI
dotnet add package Paralax.MessageBrokers.RabbitMQ
dotnet add package Paralax.Tracing.Jaeger
```

## Usage
To configure Paralax in your microservices project, add the components in `Program.cs`:
```csharp
public static void Main(string[] args)
{
    var builder = WebApplication.CreateBuilder(args);

    // Add Paralax components
    builder.Services.AddParalaxLogging();
    builder.Services.AddParalaxTracing();
    builder.Services.AddParalaxCQRS();
    builder.Services.AddParalaxMessageBrokerRabbitMQ();

    var app = builder.Build();

    // Middleware setup
    app.UseParalax();

    app.Run();
}
```

## Components

### Paralax.Auth
The **Paralax.Auth** module provides comprehensive authentication and authorization support, including JWT-based authentication and OAuth2 integrations.

### Paralax.CQRS
The **CQRS** module supports the Command-Query Responsibility Segregation pattern for scalable, event-driven microservices.
- **Commands**: For handling write operations.
- **Queries**: For handling read operations.
- **Events**: For event sourcing.

### Paralax.MessageBrokers
Supports popular messaging systems like RabbitMQ and Kafka, allowing asynchronous communication between microservices.

```csharp
services.AddParalaxMessageBrokerRabbitMQ(options =>
{
    options.HostName = "rabbitmq.example.com";
});
```

### Paralax.HTTP
Provides a robust HTTP client and server integration, supporting binary serialization for performance-critical services.

### Paralax.WebAPI
A streamlined framework built on ASP.NET Core Web API, optimized for minimal overhead and efficient binary communication.

### Paralax.Logging
Integrated logging with multiple sink support, including Console and Elasticsearch, ensuring visibility into microservices.

### Paralax.Tracing
Distributed tracing with OpenTelemetry and Jaeger, allowing for detailed monitoring and diagnostics of service calls.

## Contributing
We welcome contributions! Please refer to our **Contributing Guide** for information on how to get started. 

### Reporting Issues
Encounter issues? Report them on the [GitHub Issues](https://github.com/itsharppro/Paralax/issues) page.

## License
The Paralax Framework is licensed under the **Apache-2.0 License**. See the [LICENSE](https://github.com/itsharppro/Paralax/blob/main/LICENSE) file for more details.

## Credits
Paralax is maintained by ITSharpPro, with contributions from developers worldwide. 

For more details and resources, visit [itsharppro.com](https://www.itsharppro.com).