# MachoMen — Plataforma E-commerce con Microservicios

Sistema de e-commerce distribuido construido con **Spring Boot** y **Spring Cloud**, compuesto por 7 microservicios con seguridad centralizada, comunicación asíncrona, tolerancia a fallos y monitoreo en tiempo real.

> Proyecto desarrollado como capstone de la carrera de Desarrollo de Software (Cibertec).

---

## Arquitectura

| Microservicio | Puerto | Descripción |
|---------------|--------|-------------|
| **eureka-server** | 8761 | Service Discovery (registro de servicios) |
| **api-gateway** | 8080 | Punto de entrada único; valida JWT y enruta peticiones |
| **ms-auth** | 8081 | Autenticación, registro, login JWT y OAuth2 con Google |
| **ms-productos** | 8082 | Gestión del catálogo de productos |
| **ms-usuarios** | 8083 | Gestión de usuarios |
| **ms-boletas** | 8084 | Generación de boletas / órdenes de compra |
| **ms-notificaciones** | 8085 | Notificaciones vía RabbitMQ |

### Tecnologías

- **Backend:** Java 17, Spring Boot, Spring Cloud (Eureka, Gateway), Spring Security
- **Seguridad:** JWT centralizado en el Gateway, BCrypt, OAuth2 (Google)
- **Comunicación:** OpenFeign (síncrona) + Resilience4j Circuit Breaker, RabbitMQ (asíncrona)
- **Base de datos:** MySQL
- **Monitoreo:** Actuator + Prometheus + Grafana
- **Infraestructura:** Docker Compose, Kubernetes
- **Frontend:** Angular (repositorio aparte)
- **Testing:** JUnit 5, Mockito

---

## Requisitos previos

- Java 17+
- Maven 3.8+
- MySQL 8
- Docker y Docker Compose (para RabbitMQ, Prometheus y Grafana)

---

## Configuración

Las credenciales se gestionan mediante **variables de entorno** (no se incluyen en el código).

1. Copia `.env.example` a `.env` y completa los valores:

```bash
cp .env.example .env
```

2. Variables necesarias:

| Variable | Descripción |
|----------|-------------|
| `DB_PASSWORD` | Contraseña de MySQL (por defecto `123456`) |
| `JWT_SECRET` | Clave secreta JWT (idéntica en todos los servicios) |
| `GOOGLE_CLIENT_ID` | Client ID de Google OAuth2 (solo ms-auth) |
| `GOOGLE_CLIENT_SECRET` | Client Secret de Google OAuth2 (solo ms-auth) |

> Las credenciales de Google se obtienen en [Google Cloud Console](https://console.cloud.google.com/apis/credentials).

---

## Cómo ejecutar

### Orden de arranque (importante)

```
eureka-server → api-gateway → ms-auth → ms-productos → ms-usuarios → ms-boletas → ms-notificaciones
```

### En local (desde STS o terminal)

```bash
# Para cada microservicio, en su carpeta:
mvn spring-boot:run
```

En STS, define las variables de entorno en **Run Configurations → Environment**.

### Servicios de infraestructura (Docker)

```bash
docker-compose up -d
```

Esto levanta RabbitMQ, Prometheus y Grafana.

---

## Monitoreo

- **Eureka:** http://localhost:8761
- **Prometheus:** http://localhost:9090
- **Grafana:** http://localhost:3000

---

## Características destacadas

- Arquitectura de microservicios con Service Discovery (Eureka)
- API Gateway como punto único de entrada con validación JWT centralizada
- Comunicación asíncrona desacoplada mediante RabbitMQ
- Tolerancia a fallos con Resilience4j (Circuit Breaker) sobre llamadas Feign
- Autenticación tradicional (JWT) y social (OAuth2 Google)
- Monitoreo de métricas con Prometheus y dashboards en Grafana
- Despliegue con Docker Compose y manifiestos de Kubernetes

---

## Autor

**Jesús Christian Huarcaya Palacios**
Estudiante de Desarrollo de Software — Cibertec
[LinkedIn](https://www.linkedin.com/in/christian-huarcaya-palacios) · [GitHub](https://github.com/krizz50)
