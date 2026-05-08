# Booking System

Ett skalbart bokningssystem byggt med Spring Boot, PostgreSQL, Docker och Nginx load balancer.

## Tekniker
- Spring Boot 3.2.5
- PostgreSQL 16
- Docker & Docker Compose
- Nginx (load balancer)
- Java 17

## Arkitektur
- 2 instanser av Spring Boot-applikationen
- 1 PostgreSQL-databas
- 1 Nginx load balancer som fördelar trafik mellan apparna

## Köra projektet

### Förutsättningar
- Docker Desktop installerat och igång

### Steg 1: Skapa .env-fil
Skapa en fil som heter `.env` i projektets rotmapp med följande innehåll:

```
DB_NAME=bookingdb
DB_USER=postgres
DB_PASSWORD=secret123
```

### Steg 2: Starta projektet
```
docker-compose up --build
```

Applikationen körs nu på `http://localhost`.

## API Endpoints

| Metod | URL | Beskrivning |
|-------|-----|-------------|
| GET | `/bookings` | Hämta alla bokningar |
| GET | `/bookings/{id}` | Hämta en specifik bokning |
| POST | `/bookings` | Skapa en ny bokning |
| PUT | `/bookings/{id}` | Uppdatera en bokning |
| DELETE | `/bookings/{id}` | Radera en bokning |

## Exempel: Skapa bokning (POST)

```json
{
  "name": "Anna Andersson",
  "email": "anna@example.com",
  "dateTime": "2026-06-15T18:00:00",
  "numberOfPeople": 4
}
```