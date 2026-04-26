# INET 4031 Test Lab 12 — Docker Ticket Application

**Author:** Ararso Goshe  
**Last Updated:** 4/25/2026  

---

## Overview

This project demonstrates how to run a three-tier application using Docker Compose. The system is split into separate services so each part runs independently but still works together.

The application includes:

- A Flask backend that handles requests  
- A MariaDB database that stores ticket data  
- An Apache server that provides the web interface  

Users can create and view tickets through a browser, and the backend processes and stores that data.

---

## Architecture

- **Database (MariaDB):** Stores ticket information using persistent storage  
- **Backend (Flask):** Handles API requests and communicates with the database  
- **Frontend (Apache):** Displays the interface and routes requests to the backend  

---

## Starting the Application

Build and start all services:

```bash
docker compose up --build
```
Run in the background:
```bash
docker compose up -d --build
```
## Checking the System

Verify that all containers are running:
```bash
docker compose ps
```
You should see all services running without errors.

## Testing the API
Check system status
```bash
curl http://localhost/health
```
This should return a response showing the system and database are working.

## View tickets
```bash
curl http://localhost/api/tickets
```
This returns a list of tickets in JSON format.

## Create a ticket
```bash
curl -X POST http://localhost/api/tickets \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Ticket","description":"Created from API"}'
```
This should return a confirmation message that the ticket was created.

## Web Access

Open a browser and go to:
```
http://<your-vm-ip>
```
You should be able to:

View tickets
Create new tickets
See system status

## Data Storage

The database uses a Docker volume, so data remains even after restarting containers.

Test persistence:
```
docker compose stop db
docker compose start db
```
Then run:
```
curl http://localhost/api/tickets
```
Your data should still be there.

Port Setup

The application uses port 80. Make sure it is not already in use.

If needed, stop Apache:
```
sudo systemctl stop apache2
```
## Validation Script

Run the verification script:
```
chmod +x check-lab.sh
./check-lab.sh
```
A successful run means all services are working correctly.
