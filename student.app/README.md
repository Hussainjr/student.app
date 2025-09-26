## Student App - Dockerized Spring Boot + MySQL

Containerized Spring Boot REST API that serves student data from MySQL. The app exposes GET `/getStudents` on port 8080.

### Prerequisites
- Java 17 + Maven
- Docker and Docker Compose v2

### Build (JAR)
```bash
mvn -DskipTests clean package
```

### Build Docker image
```bash
docker build -t student-app:latest .
```

### Run with Docker Compose
Starts the application and a MySQL 8 database on a shared bridge network. The app waits until MySQL is healthy.
```bash
docker compose up -d
```

Verify services:
```bash
docker compose ps
docker compose logs app --tail=100
```

### Test the API
```bash
curl http://localhost:8080/getStudents
```

### Configuration
- App config: `src/main/resources/application.properties`
  - Uses `jdbc:mysql://mysql:3306/telusko`
  - Username: `admin`, Password: `test`
  - `spring.jpa.hibernate.ddl-auto=update`
  - `spring.jpa.defer-datasource-initialization=true` enables `data.sql` after schema
- Compose: `docker-compose.yml`
  - Maps `8080:8080`
  - MySQL root password `root`, database `telusko`
  - Healthcheck ensures DB is ready before app starts

### Common issues
- Container exits immediately:
  - Check logs: `docker compose logs app --tail=200`
  - Ensure ports are free (8080)
  - Ensure image is rebuilt after code changes: `docker compose build --no-cache && docker compose up -d`
- DB auth failures:
  - Keep credentials in `application.properties` aligned with `docker-compose.yml`

### Clean up
```bash
docker compose down -v
```


