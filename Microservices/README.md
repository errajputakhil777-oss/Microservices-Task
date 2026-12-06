
# Microservices Application Using Docker and Docker Compose

## Project Overview

This project demonstrates the containerization and orchestration of a Node.js microservices-based application using Docker and Docker Compose.

The application consists of four independent microservices connected through a shared Docker bridge network.

## Author

- Name: Akhil Kumar
- Project: Microservices Containerization
- GitHub Repository: https://github.com/errajputakhil777-oss/Microservices-Task

## Technologies Used

- Node.js 22
- Express.js
- Axios
- Docker
- Docker Compose
- Git and GitHub
- Visual Studio Code

## Microservices

| Service | Port | Endpoint |
|---------|------|----------|
| User Service | 3000 | /users |
| Product Service | 3001 | /products |
| Order Service | 3002 | /orders |
| Gateway Service | 3003 | /health |

## Application Architecture

The Gateway Service communicates with the User, Product, and Order services using Docker's internal DNS and service names.

```text
           Client / Browser
                  |
           Gateway Service
              Port 3003
                  |
     Docker Shared Bridge Network
        /         |         \
 User Service  Product     Order Service
   Port 3000   Port 3001    Port 3002
```

## Project Structure

```text
Microservices/
├── user-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── product-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── order-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── gateway-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── screenshots/
│   ├── 01-dockerfiles.png
│   ├── 02-running-containers.png
│   ├── 03-network-config.png
│   ├── 04-network-containers.png
│   └── 05-api-testing.png
├── docker-compose.yml
└── README.md
```

## Prerequisites

Before running this project, ensure that the following tools are installed:

- Docker Desktop or Docker Engine
- Docker Compose
- Git

Verify the installation:

```bash
docker --version
docker compose version
git --version
```

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/errajputakhil777-oss/Microservices-Task.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Microservices-Task/Microservices
```

### Step 3: Validate Docker Compose Configuration

```bash
docker compose config
```

### Step 4: Build and Start the Containers

```bash
docker compose up --build -d
```

This command builds the Docker images, creates the shared network, and starts all four microservices.

### Step 5: Verify Running Containers

```bash
docker ps
```

Alternatively:

```bash
docker compose ps
```

## Dockerfile Configuration

Each microservice contains an individual Dockerfile.

Example Dockerfile for the User Service:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

The other microservices use the same configuration with their respective ports.

## Docker Networking

All four microservices communicate through a shared bridge network.

Network name:

```text
microservices_microservices-network
```

To list Docker networks:

```bash
docker network ls
```

To inspect the shared network:

```bash
docker network inspect microservices_microservices-network
```

### Observed Network Configuration

| Parameter | Value |
|-----------|-------|
| Network Driver | bridge |
| Network Scope | local |
| Subnet | 172.24.0.0/16 |
| Network Gateway | 172.24.0.1 |
| Connected Containers | 4 |

### Observed Container IP Addresses

| Service | IP Address |
|---------|------------|
| User Service | 172.24.0.4 |
| Product Service | 172.24.0.3 |
| Order Service | 172.24.0.2 |
| Gateway Service | 172.24.0.5 |

These IP addresses are dynamically assigned and may change when containers are recreated. Docker service names are used for reliable inter-container communication.

## API Testing and Validation

The following endpoints were tested successfully on the local machine.

| Service | URL | Result |
|---------|-----|--------|
| User Service | http://localhost:3000/users | Passed |
| Product Service | http://localhost:3001/products | Passed |
| Order Service | http://localhost:3002/orders | Passed |
| Gateway Health | http://localhost:3003/health | Passed |
| Gateway Users | http://localhost:3003/api/users | Passed |
| Gateway Products | http://localhost:3003/api/products | Passed |
| Gateway Orders | http://localhost:3003/api/orders | Passed |

### Test Using Windows PowerShell

```powershell
curl.exe http://localhost:3000/users
curl.exe http://localhost:3001/products
curl.exe http://localhost:3002/orders
curl.exe http://localhost:3003/health
curl.exe http://localhost:3003/api/users
curl.exe http://localhost:3003/api/products
curl.exe http://localhost:3003/api/orders
```

### User Service Response

```json
[
  {
    "id": 1,
    "name": "John Doe"
  },
  {
    "id": 2,
    "name": "Jane Smith"
  }
]
```

### Product Service Response

```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 999
  },
  {
    "id": 2,
    "name": "Phone",
    "price": 699
  }
]
```

### Order Service Response

```json
[]
```

The empty array indicates that no orders were present at the time of testing.

### Gateway Health Response

```json
{
  "status": "Gateway Service is healthy"
}
```

## Screenshots

### 1. Dockerfile Creation

All four Dockerfiles were created inside their respective microservice directories.

![Dockerfiles](screenshots/01-dockerfiles.png)

### 2. Running Docker Containers

All four Docker containers were successfully built and started.

![Running Containers](screenshots/02-running-containers.png)

### 3. Docker Network Configuration

The shared Docker bridge network was successfully created.

![Network Configuration](screenshots/03-network-config.png)

### 4. Connected Network Containers

All four microservices were connected to the same Docker network.

![Network Containers](screenshots/04-network-containers.png)

### 5. API Testing

All seven GET endpoints returned the expected JSON responses, including requests routed through the Gateway Service.

![API Testing](screenshots/05-api-testing.png)

## Useful Docker Commands

| Command | Description |
|---------|-------------|
| docker ps | List running containers |
| docker ps -a | List all containers |
| docker images | List Docker images |
| docker network ls | List Docker networks |
| docker compose ps | Check service status |
| docker compose logs | View application logs |
| docker compose restart | Restart services |
| docker compose stop | Stop services |
| docker compose down | Stop and remove containers and the Compose network |

## Troubleshooting

### Docker Engine Is Not Running

Start Docker Desktop and verify:

```bash
docker info
```

### Port Already in Use

Check existing containers:

```bash
docker ps
```

Stop the conflicting container if appropriate, or change the host port in docker-compose.yml.

### Container Fails to Start

Check the container logs:

```bash
docker compose logs
```

For a specific service:

```bash
docker compose logs gateway-service
```

### Gateway Cannot Communicate with Other Services

Ensure all services are connected to the same Docker network and that the Gateway uses Docker service names instead of localhost.

### Rebuild Docker Images

```bash
docker compose down
docker compose up --build -d
```

## Stop the Application

```bash
docker compose down
```

## Testing Summary

- Four Dockerfiles created.
- Docker Compose configuration implemented.
- Four Docker images successfully built.
- Four Docker containers successfully started.
- Shared bridge network successfully configured.
- Seven GET API endpoints successfully tested.
- Gateway-to-service communication verified.
- Screenshots captured for documentation.

## Conclusion

The Node.js microservices application was successfully containerized using Docker and orchestrated using Docker Compose.

All four services were running successfully, connected through a shared bridge network, and accessible through their respective localhost ports. The Gateway Service successfully communicated with the User, Product, and Order services.

This project demonstrates practical knowledge of Docker containerization, Docker Compose orchestration, container networking, API testing, and application deployment.
