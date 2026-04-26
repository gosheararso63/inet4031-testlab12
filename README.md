# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.

The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.

> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview

In this project, I containerized a three-tier web application using Docker and Docker Compose. The application is made up of three main components: Apache, Flask, and MariaDB. Apache serves as the web server, Flask handles the application logic, and MariaDB stores the database data. Each component runs in its own container, and they communicate with each other to function as a complete system. The user interacts with the application through a web browser, while the backend services work together in the background to process requests and store data.

---

# Prerequisites

Before running this lab, I needed to make sure the following were installed and configured on my VM:

- Ubuntu Linux
- Docker
- Docker Compose
- Git
- Access to the project repository
- A working internet connection

I also needed to make sure Docker was running properly before starting the containers.

---

# Getting Started

To run this project from a fresh clone, I followed these steps:

First, I cloned the repository and moved into the project directory:

git clone https://github.com/gosheararso63/inet4031-testlab12.git

cd inet4031-testlab12

Next, I created the .env file to store the database configuration:

nano .env

Then I added the required variables:

DB_ROOT_PASSWORD=RootPass123!
DB_NAME=ticketdb
DB_USER=ticketuser
DB_PASSWORD=TicketPass123!

After saving the file, I built and started the containers:

docker compose up -d --build

To confirm everything started correctly, I checked the running containers:

docker compose ps

If needed, I could stop the containers using:

docker compose down

---

# Configuration

In this lab, I used a .env file to store environment variables that are required for the application to run. The .env file is used by Docker Compose to pass configuration values into the containers, especially for the database setup.

The .env file contains the following variables:

DB_ROOT_PASSWORD - the root password for the MariaDB database
DB_NAME - the name of the database used by the application
DB_USER - the database user for the application
DB_PASSWORD - the password for that database user

This file is not included in the repository, so a teammate who clones this project would need to create their own .env file and provide these values before running the containers.

---

# Verification

To verify that the stack was running correctly, I first used the command:

docker compose ps

This allowed me to confirm that all containers were running.

I then ran the provided check script:

./check.sh

A successful run of the script confirmed that the containers were working properly and that the application was able to connect to the database.

Finally, I verified the application by opening the VM’s IP address in a browser and confirming that the web page loaded successfully.

=======
# inet4031-testlab12
INET 4031 Test Lab 12 - Linux lab work and Git version control.
