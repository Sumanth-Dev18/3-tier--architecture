# Train Reservation Portal

A beginner-friendly three-tier demo application:
- Frontend: HTML, CSS, JavaScript (served by Apache)
- Backend: Java 17 + Spring Boot REST API
- Database: MySQL / Amazon RDS

## Features
- List available trains
- Book a seat
- Generate a PNR
- Look up a reservation by PNR

> Demo/learning project only. It does not implement real railway inventory, payment, authentication, cancellation, or production-grade concurrency controls.

## Repository layout
- `frontend/index.html` - reservation UI
- `frontend/apache-train-portal.conf` - Apache reverse-proxy example
- `backend/` - Spring Boot API

## Backend environment variables
Set these on each private application EC2 instance:
- `DB_HOST` - RDS endpoint hostname (without `jdbc:mysql://`)
- `DB_NAME` - usually `trainportal`
- `DB_USER` - database username
- `DB_PASSWORD` - database password
- `SERVER_PORT` - defaults to `8080`

Example:
```bash
export DB_HOST='your-rds-endpoint'
export DB_NAME='trainportal'
export DB_USER='admin'
export DB_PASSWORD='replace-with-your-password'
```

Build and run:
```bash
cd backend
mvn clean package
java -jar target/train-reservation-api-1.0.0.jar
```

Health check:
```bash
curl http://localhost:8080/api/health
```

## Apache reverse proxy
Edit `frontend/apache-train-portal.conf` and replace `INTERNAL_ALB_DNS_NAME` with the DNS name of your internal ALB. Enable Apache modules `proxy` and `proxy_http`, then enable this site. Keep `/api/` proxied to the internal ALB so browser requests remain same-origin.

## Database
Spring Boot creates the demo tables using Hibernate `ddl-auto=update` and inserts sample trains on first startup. For production, use managed schema migrations, least-privilege DB credentials, secrets management, backups, TLS, authentication, and input/rate limiting.

## GitHub
Create a new empty GitHub repository, then from this project folder:
```bash
git init
git add .
git commit -m "Initial train reservation portal"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```
Never commit real passwords, private keys, `.pem` files, or AWS credentials.
