# smartdrop-shared

[![CI](https://github.com/smartdrop-w/smartdrop-shared/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/smartdrop-w/smartdrop-shared/actions/workflows/ci.yml)

> **SmartDrop - IoT Liquid Monitoring & Quality Management**  
> *UPC - Fundamentos de Arquitectura de Software (1ASI0657, 2026-20)*  
> *Autor Responsable:* **Angel Jose Pariona Chacca**

---

## Descripción General

Biblioteca compartida transversal (**Shared Kernel**) empaquetada como artefacto JAR reutilizable por los 5 microservicios de SmartDrop. Centraliza auditoría JPA, contratos base de Outbox, seguridad HTTP, políticas CORS, manejo global de excepciones, OpenAPI y sonda de salud (`HealthController`).

## Resumen Técnico

| Dato | Valor |
| --- | --- |
| Artefacto | `com.smart.drop:smartdrop-shared:1.0.0` (JAR) |
| Stack | Java 21, Spring Boot 4.0, Spring Data JPA, Spring Security |
| Distribución | Repositorio Maven local embebido (`.m2-repo/`) en cada microservicio |
| Health Probe | `GET /api/v1/health` y `GET /health` |

## Componentes Principales

- **Auditoría y dominio:** `AuditableAbstractAggregateRoot`, `AuditableModel`, `SnakeCaseWithPluralizedTablePhysicalNamingStrategy`.
- **Mensajería confiable:** `OutboxMessage`, `OutboxMessageRepository`, `OutboxPublisherService`, `OutboxStatus`.
- **Infraestructura web y seguridad:** `SecurityConfig`, `WebConfig` (CORS), `OpenApiConfiguration`, `GlobalExceptionHandler`, `MessageResource`.
- **Observabilidad:** `HealthController` (`Liveness Probe` reutilizado por Docker Compose / Azure VM).

## Compilación y Pruebas

```powershell
# Compilar e instalar en el repositorio Maven local (~/.m2)
./mvnw clean install

# Ejecutar pruebas automatizadas
./mvnw -B test
```

## Decisiones Arquitectónicas (v1.2)

- **Repositorio Maven embebido (`.m2-repo/`):** Cada microservicio consumidor versiona el JAR compilado dentro de `.m2-repo/` y declara `file://${project.basedir}/.m2-repo` en su `pom.xml`. Esto garantiza builds 100 % deterministas y offline tanto en Docker multi-stage como en GitHub Actions sin depender de un registry privado de Maven.
