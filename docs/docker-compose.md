
# Docker Compose Practical

## 1. Overview

Docker Compose is a tool used to define and manage multi-container applications using a YAML configuration file.

Instead of creating, starting, and managing each container separately, Docker Compose allows us to define multiple services in one file and manage them together.

In this practical, I used Docker Compose to deploy a simple application consisting of two services:

- **Web:** An Nginx web server.
- **Helper:** A BusyBox container used to test communication between services.

The practical demonstrated how Docker Compose simplifies container management, automatically creates project networks, and enables communication between services using service names.


## 2. Learning Objectives

The objectives of this practical were to:

1. Understand the purpose of Docker Compose.
2. Create and configure a `compose.yaml` file.
3. Define multiple services within one Compose configuration.
4. Validate Compose configuration using `docker compose config`.
5. Start and manage multiple services using `docker compose up`.
6. Inspect running services using `docker compose ps`.
7. View application logs using `docker compose logs`.
8. Test communication between services using Docker's internal DNS.
9. Understand automatic network creation by Docker Compose.
10. Stop and remove application containers and networks using `docker compose down`.


## 3. Project Structure and Configuration

The practical was organised in a dedicated project directory:

```text
docker-compose-practice/
└── compose.yaml
```

The initial Compose configuration defined an Nginx web service.

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8085:80"
```

### Configuration Explanation

- `services`: Defines the application services.
- `web`: The name of the Nginx service.
- `image`: Specifies the Docker image used by the service.
- `ports`: Defines port mapping between the host and the container.
- `8085:80`: Maps host port 8085 to container port 80.

The configuration was validated using:

```bash
docker compose config
```

This command displayed the resolved configuration and confirmed that Docker Compose could successfully read the YAML file.


## 4. Starting and Inspecting Services

After validating the Compose configuration, I started the application using:

```bash
docker compose up -d
```

The command created the project network and started the Nginx container.

The `-d` option runs the containers in detached mode, allowing them to continue running in the background.

### Checking Running Services

I verified the application using:

```bash
docker compose ps
```

The output confirmed that the Nginx service was running and that host port 8085 was mapped to container port 80.

I also used:

```bash
docker ps
```

This displayed the running container across the Docker environment.

### Accessing the Web Application

I opened the following address in my browser:

```text
http://localhost:8085
```

The Nginx welcome page loaded successfully, confirming that the web service was accessible from the host machine.


## 5. Managing Multiple Services

I extended the Compose configuration by adding a second service named `helper`.

The updated configuration was:

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8085:80"

  helper:
    image: busybox:1.36
    command: sleep 3600
```

### Service Explanation

**Web service**
- Uses the `nginx:latest` image.
- Publishes host port 8085 to container port 80.
- Serves the Nginx welcome page.

**Helper service**
- Uses the `busybox:1.36` image.
- Runs sleep 3600 to keep the container running for 3,600 seconds (one hour), unless it is stopped earlier.
- Does not require published ports.

I started both services using:

```bash
docker compose up -d
```

I verified that both containers were running using:

```bash
docker compose ps
```

### Testing Communication Between Services

I tested communication from the helper service to the web service using:

```bash
docker compose exec helper wget -qO- http://web
```

The command successfully returned the Nginx welcome page HTML.

This confirmed that:

- Both services were connected to the same Compose default network.
- Docker's internal DNS resolved the service name `web`.
- The helper container could communicate with the Nginx container without publishing the Nginx port specifically for container-to-container communication.

### Important Networking Concept

Inside the helper container, `localhost` refers to the helper container itself.

Using `http://web` allows the helper service to reach the Nginx service through Docker Compose service-name resolution.

Docker Compose creates a default network for the project when no custom network is specified. Services in that project are connected to this network by default.


## 6. Viewing Logs and Troubleshooting

I inspected the Nginx service logs using:

```bash
docker compose logs web
```

The logs confirmed that:

- Nginx completed its startup configuration.
- Nginx started successfully.
- Worker processes were running.
- The browser successfully requested the home page.

### Understanding HTTP Status Codes

The logs showed:

```text
GET / HTTP/1.1" 200
```

HTTP status code `200` confirmed that the Nginx server successfully served the home page.

The logs also showed:

```text
GET /favicon.ico HTTP/1.1" 404
```

This indicated that the browser requested a favicon file that was not present in the Nginx web directory.

The missing favicon did not affect the availability of the main website.

### Troubleshooting Lesson

Application logs help identify startup problems, failed requests, missing files and other issues.

An individual HTTP error does not necessarily mean the entire application is unavailable. Engineers should examine the context of the error before deciding whether an application has failed.


## 7. Stopping and Removing Services

After completing the practical, I stopped and removed the application using:

```bash
docker compose down
```

Docker Compose successfully removed:

- The Nginx web container.
- The BusyBox helper container.
- The project default network.

### Verifying Cleanup

I checked the project containers using:

```bash
docker compose ps
```

No project containers were listed.

I also checked the available Docker images using:

```bash
docker images
```

The `nginx:latest` and `busybox:1.36` images were still available.

### Important Lesson

The `docker compose down` command removes the project's containers and Compose-created networks by default, but does not normally delete the images or the Compose configuration file.

This allows the application to be started again without necessarily downloading its images again.


## 8. Key Lessons Learned

Through this practical, I learned that:

1. Docker Compose simplifies the management of multi-container applications.
2. A `compose.yaml` file defines the services required by an application.
3. Docker Compose can automatically create a project-specific network.
4. Services within the same Compose network can communicate using service names.
5. Containers do not need published ports for internal communication over their shared network.
6. The `docker compose ps` command helps inspect services managed by a Compose project.
7. The `docker compose logs` command helps troubleshoot application behaviour.
8. The `docker compose down` command removes project containers and networks without normally deleting images.
9. Configuration files make application deployment more consistent and repeatable.

## 9. Practical Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 |
| Linux Environment | Ubuntu on WSL2 |
| Editor | Visual Studio Code |
| Container Platform | Docker Desktop |
| Docker Compose | v5.1.4 |
| Web Server | Nginx |
| Helper Image | BusyBox 1.36 |
| Project Directory | docker-compose-practice |
| Host Port | 8085 |

## 10. Screenshots and Evidence

Practical evidence is available in the repository:

`screenshots/docker/compose/`

The screenshots document:

1. Compose configuration.
2. Configuration validation.
3. Both services running.
4. Successful browser access to Nginx.
5. Communication between Compose services.
6. Service and network cleanup.