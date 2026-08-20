# ClinicAI

**AI-Native Clinic Management Platform**

ClinicAI is a full-stack clinic management platform built with **[ASP.NET](http://ASP.NET) Core, Angular, and AI Agents**.

The goal of this project is to explore how AI Agents can be integrated into a real-world business application and safely interact with business workflows through tools and services.

---

## 🚀 Project Goals

ClinicAI is being built as a production-oriented project to explore:

- AI Agents
- Tool / Function Calling
- Multi-step AI workflows
- RAG (Retrieval-Augmented Generation)
- Agent Memory
- Human-in-the-loop workflows
- Background AI Agents
- AI security and guardrails
- Observability for AI systems
- Full-stack development with .NET and Angular

---

## 🏗️ Architecture

The project follows **Clean Architecture** principles.

```text
ClinicAI
│
├── src
│   ├── ClinicAI.Domain
│   ├── ClinicAI.Application
│   ├── ClinicAI.Infrastructure
│   └── ClinicAI.API
│
├── tests
│   ├── ClinicAI.UnitTests
│   └── ClinicAI.IntegrationTests
│
└── clinic-ai-client

```

### Architecture Overview

```text
Angular
   │
   ▼
ASP.NET Core Web API
   │
   ▼
Application
   │
   ▼
Domain
   │
   ▲
Infrastructure
   │
   ├── SQL Server
   ├── External Services
   └── AI Services

```

---

## 🛠️ Tech Stack

### Backend

- .NET 8
- [ASP.NET](http://ASP.NET) Core Web API
- Entity Framework Core
- SQL Server
- MediatR
- FluentValidation
- xUnit

### Frontend

- Angular
- Angular Material
- SignalR

### AI

Planned AI technologies include:

- LLM APIs
- AI Agents
- Tool Calling
- RAG
- Embeddings
- Vector Database
- Agent Memory

### Infrastructure

Planned infrastructure components:

- Docker
- Redis
- RabbitMQ
- Background Workers
- OpenTelemetry
- Serilog

---

## 📋 Planned Features

### Clinic Management

- Authentication & Authorization
- User and Role Management
- Patient Management
- Doctor Management
- Appointment Management
- Scheduling & Availability
- Notifications
- Reporting

### AI Features

- AI Clinic Assistant
- AI Agent
- Tool Calling
- Multi-step Agent Workflows
- RAG Knowledge Base
- Agent Memory
- Background AI Tasks
- Human-in-the-loop Approval
- AI Guardrails
- AI Observability

---

## 🧪 Testing

ClinicAI uses automated testing at different levels.

### Unit Tests

Located in:

```text
tests/ClinicAI.UnitTests

```

Used to test individual components in isolation.

### Integration Tests

Located in:

```text
tests/ClinicAI.IntegrationTests

```

Used to verify that multiple components work correctly together, including API, application logic, infrastructure, and database interactions.

---

## 🗂️ Project Structure

```text
ClinicAI
│
├── src
│   │
│   ├── ClinicAI.Domain
│   │   ├── Entities
│   │   ├── Enums
│   │   ├── ValueObjects
│   │   └── Exceptions
│   │
│   ├── ClinicAI.Application
│   │   ├── Abstractions
│   │   ├── Patients
│   │   ├── Doctors
│   │   ├── Appointments
│   │   └── Common
│   │
│   ├── ClinicAI.Infrastructure
│   │   ├── Persistence
│   │   ├── Repositories
│   │   ├── Services
│   │   └── AI
│   │
│   └── ClinicAI.API
│       ├── Controllers
│       ├── Middleware
│       ├── Extensions
│       └── Program.cs
│
├── tests
│   ├── ClinicAI.UnitTests
│   └── ClinicAI.IntegrationTests
│
└── clinic-ai-client

```

---

## 🔐 Security

Security is considered an important part of the project, especially when introducing AI Agents.

Planned security capabilities include:

- JWT Authentication
- Role-Based Authorization
- Tool-level authorization
- Input validation
- Prompt injection protection
- Rate limiting
- Audit logging
- Sensitive data protection

---

## 🤖 AI Agent Vision

The main goal is not to build a simple chatbot.

The ClinicAI Agent will eventually be able to understand a user's request, select the appropriate tools, execute business operations, and return a meaningful response.

Example:

```text
User
 │
 │ "Find an available doctor tomorrow
 │  after 5 PM"
 ▼
ClinicAI Agent
 │
 ├── Understand Request
 │
 ├── Find Doctors
 │
 ├── Check Availability
 │
 ├── Select Suitable Slots
 │
 └── Return Result
 ▼
User

```

More advanced workflows will involve multiple tools and human approval when required.

---

## 📈 Project Status

**Current Status:** 🚧 In Development

The project is being developed incrementally, with each major feature introducing a new concept in modern .NET development or AI engineering.

---

## 🎯 Learning Objectives

This project aims to bridge traditional software engineering with modern AI engineering.

The main focus areas are:

```text
Software Engineering
        +
.NET Architecture
        +
Full-Stack Development
        +
AI Engineering
        +
Agentic AI

```

---

## 📚 Documentation

Documentation will be continuously updated as new features are implemented.

Each major feature will include:

- Architecture decisions
- Implementation details
- Testing strategy
- AI considerations where applicable
- Lessons learned

---

## 📄 License

This project is currently intended as a learning and portfolio project.

