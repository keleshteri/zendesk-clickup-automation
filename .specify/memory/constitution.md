<!--
Sync Impact Report:
Version: 1.0.0 (Initial constitution creation)
Modified principles: N/A (Initial constitution)
Added sections: 
  - Core Principles (5 principles focused on NestJS, SOLID, TDD, Modular Architecture, Observability)
  - Technology Standards (TypeScript, NestJS best practices)
  - Code Quality Gates (ESLint, testing, architecture requirements)
  - Governance (compliance and amendment procedures)
Removed sections: N/A
Templates requiring updates: 
  ✅ plan-template.md - Updated Constitution Check section with specific gates
  ✅ plan-template.md - Updated version reference to v1.0.0
  ✅ spec-template.md - Compatible (testable requirements align with constitution)
  ✅ tasks-template.md - Compatible (TDD enforcement aligns with constitution)
Follow-up TODOs: None - All placeholders filled, all dependencies updated
-->

# Zendesk-ClickUp Automation System Constitution

## Core Principles

### I. NestJS Best Practices (NON-NEGOTIABLE)
All development MUST follow official NestJS documentation and guidelines. Before implementing any feature:
- Research NestJS documentation for the specific domain (authentication, database, validation, etc.)
- Use NestJS-recommended patterns and decorators
- Follow TypeScript best practices with strong typing
- Implement proper dependency injection using NestJS IoC container
- Use DTOs for all request/response payloads with validation

**Rationale**: Ensures maintainable, scalable code that leverages NestJS framework capabilities and prevents common architectural mistakes.

### II. SOLID Principles Enforcement
Every class, module, and service MUST adhere to SOLID principles:
- **Single Responsibility**: Each class has one reason to change
- **Open/Closed**: Open for extension, closed for modification
- **Liskov Substitution**: Derived classes must be substitutable for base classes
- **Interface Segregation**: Clients should not depend on interfaces they don't use
- **Dependency Inversion**: Depend on abstractions, not concretions

**Rationale**: Creates loosely coupled, highly cohesive code that is easier to test, maintain, and extend.

### III. Test-First Development (NON-NEGOTIABLE)
TDD cycle strictly enforced for all features:
- Write tests first → Tests fail → Implement minimal code → Tests pass → Refactor
- Unit tests for all services, controllers, and utility functions
- Integration tests for API endpoints and database operations
- E2E tests for critical automation workflows (Zendesk → ClickUp → Slack → Email)

**Rationale**: Ensures code correctness, prevents regressions, and enables confident refactoring.

### IV. Modular Architecture
System MUST be organized into clear, purpose-driven modules:
- Separate modules for Zendesk, ClickUp, Slack, and Email integrations
- Shared modules for common utilities, DTOs, and configurations
- Each module is self-contained with its own services, controllers, and tests
- Clear module boundaries with defined interfaces

**Rationale**: Enables parallel development, easier testing, and maintainable code organization.

### V. Observability & Documentation
All code MUST include comprehensive logging and documentation:
- Structured logging using NestJS Logger with proper context
- API documentation using Swagger/OpenAPI decorators
- Code documentation with TSDoc comments for all public methods
- Configuration documentation for environment variables and setup

**Rationale**: Enables effective debugging, monitoring, and onboarding of new developers.

## Technology Standards

TypeScript MUST be used exclusively with strict compiler options enabled. All external integrations (Zendesk API, ClickUp API, Slack API) MUST use official SDKs or well-typed HTTP clients. Database operations MUST use TypeORM or Prisma with proper entity definitions and migrations. Environment-specific configurations MUST be managed through NestJS ConfigModule with validation schemas.

## Code Quality Gates

All code MUST pass ESLint with no warnings, Prettier formatting checks, TypeScript compilation with strict settings, and comprehensive test coverage (minimum 80% for services, 100% for critical automation logic). No direct database queries in controllers - all data access through service layer. All API responses MUST use consistent error handling with proper HTTP status codes.

## Governance

This constitution supersedes all other development practices and guidelines. All pull requests MUST demonstrate compliance with these principles. Any deviation requires explicit justification and approval from technical lead. Amendments to this constitution require documentation of impact, approval process, and migration plan for existing code.

**Version**: 1.0.0 | **Ratified**: 2025-09-23 | **Last Amended**: 2025-09-23