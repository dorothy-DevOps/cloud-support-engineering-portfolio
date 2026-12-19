# Docker Container Security Practice

## Overview

This practical explores container security using Docker and Nginx. The main objective was to build and run a custom Nginx image using a non-root user, following the principle of least privilege.

The exercise demonstrates how running containers with reduced privileges can limit the potential impact of a security breach.

## Project Structure

```text
docker-security-practice/
├── Dockerfile
└── nginx/
    └── default.conf

screenshots/docker/security/
├── 01-secure-nginx-build.png
├── 02-secure-nginx-container.png
├── 03-secure-nginx-website.png
└── 04-secure-nginx-non-root.png
```

The Dockerfile defines how the custom image is built. The `nginx/default.conf` file contains the Nginx server configuration, while the screenshots provide evidence of the build, deployment and security verification.

## Dockerfile Configuration

```dockerfile
FROM nginxinc/nginx-unprivileged:alpine

COPY nginx/default.conf /etc/nginx/conf.d/default.conf

USER nginx
```

### Explanation

- `FROM nginxinc/nginx-unprivileged:alpine` — Uses a lightweight Nginx image designed to run without root privileges.
- `COPY nginx/default.conf /etc/nginx/conf.d/default.conf` — Copies our custom Nginx configuration into the image.
- `USER nginx` — Sets the `nginx` user as the default user for subsequent build instructions and container processes.

Using a non-root user follows the principle of least privilege and reduces the potential impact of a compromised container.

## Nginx Configuration

The custom Nginx configuration is stored in `nginx/default.conf`.

```nginx
server {
    listen 8080;
    server_name localhost;

    location / {
        root /usr/share/nginx/html;
        index index.html index.htm;
    }
}
```

### Explanation

- `listen 8080` — Configures Nginx to listen on an unprivileged port.
- `server_name localhost` — Defines the server name.
- `root /usr/share/nginx/html` — Specifies the directory containing website files.
- `index index.html index.htm` — Defines the default website files served by Nginx.

Port 8080 allows Nginx to operate without requiring root privileges to bind to port 80.

## Building and Running the Secure Container

### Build the custom Docker image

```bash
docker build -t dorothy-secure-nginx .
```

This command builds the custom image using the Dockerfile in the current directory.

- `docker build` — Builds a Docker image.
- `-t dorothy-secure-nginx` — Assigns a name (tag) to the image.
- `.` — Specifies the current directory as the build context.

### Run the container

```bash
docker run -d --name dorothy-secure-nginx -p 8087:8080 dorothy-secure-nginx
```

This starts the container in detached mode and maps host port 8087 to container port 8080.

### Verify the website

```bash
curl http://localhost:8087
```

The command returned the Nginx welcome page, confirming that the container was serving HTTP requests successfully.

## Security Verification

### Verify the container user

```bash
docker exec dorothy-secure-nginx whoami
```

Output:

```text
nginx
```

This confirms that commands executed inside the container run as the `nginx` user by default.

### Verify running processes

```bash
docker exec dorothy-secure-nginx ps
```

The process listing showed that the Nginx master process and worker processes were running under the `nginx` user.

### Security benefit

Running the container as a non-root user follows the principle of least privilege. It reduces the privileges available to an attacker if the application or container is compromised.

Running as non-root is an important security measure, but it does not replace image updates, vulnerability scanning, secrets management or other security controls.

## Troubleshooting

### Nginx Port Configuration Mismatch

During the initial deployment, the container was started with the following port mapping:

```bash
-p 8087:8080
```

However, the Nginx configuration was still listening on port 80.

This caused the website request to fail because the container port mapping targeted port 8080 while Nginx was listening on port 80.

### Resolution

1. Inspected the container logs and Nginx configuration.
2. Identified that Nginx was listening on port 80.
3. Updated `nginx/default.conf` to use `listen 8080;`.
4. Rebuilt the custom Docker image.
5. Removed the old container and started a new one.
6. Tested the website again using `curl http://localhost:8087`.

The website responded successfully after the correction.

### Key Learning

The container port in a Docker port mapping must match the port on which the application listens inside the container.