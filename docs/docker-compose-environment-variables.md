# Docker Compose: Environment Variables and .env Files

## 1. Introduction

Environment variables allow us to configure applications without hardcoding configuration values directly into application files.

In Docker Compose, environment variables are useful for managing settings such as:

- Application environment (development, testing, production).
- Application ports.
- Database configuration.
- Application settings and credentials.

Using environment variables makes applications easier to configure across different environments.

In this practical exercise, we used Docker Compose with a `.env` file to manage application configuration.
## 2. Understanding the .env File

A `.env` file stores environment variable values that Docker Compose can use when processing the Compose configuration.

Example:

```env
APP_ENV=testing
APP_PORT=7070

In this exercise:
- APP_ENV defines the application environment.
- APP_PORT defines the application port value.
Docker Compose reads these values from the .env file when processing compose.yaml.

Important: A .env file does not automatically pass every variable into a container. We must explicitly reference the variables in the Compose configuration using environment: or env_file:.

## 3. Configuring Environment Variables in compose.yaml

Docker Compose uses variable substitution to insert values from the `.env` file into the Compose configuration.

Our `compose.yaml` file:

```yaml
services:
  app:
    image: busybox:1.36
    environment:
      APP_ENV: ${APP_ENV}
      APP_PORT: ${APP_PORT}
    command: sleep 3600
    Explanation:
- image: Specifies the BusyBox image used to create the container.
- environment: Passes environment variables into the container.
- ${APP_ENV}: Tells Docker Compose to substitute the value of APP_ENV from the environment.
- ${APP_PORT}: Tells Docker Compose to substitute the value of APP_PORT.
- command: Keeps the container running for practical testing.
We used docker compose config to verify that Docker Compose correctly substituted the variable values.

## 4. Validating the Compose Configuration

Before starting the container, we used:

```bash
docker compose config

This command validates and displays the resolved Docker Compose configuration.

It confirmed that Docker Compose successfully substituted the values from our .env file.

For example:

environment:
  APP_ENV: testing
  APP_PORT: "7070"

  This helped us verify that the configuration was correct before starting the container.

  ## 5. Inspecting Environment Variables Inside a Container

We used the following command to inspect environment variables inside the running container:

```bash
docker compose exec app env

Explanation:
- docker compose exec: Executes a command inside an existing running service container.
- app: Identifies the Compose service.
- env: Displays the environment variables available inside the container.

Our output confirmed that the container received:
APP_ENV=testing
APP_PORT=7070

This verified that Docker Compose successfully passed the configuration values into the container.

## 6. Updating Environment Variables

When we changed the values in `.env`, the existing container continued using its original environment variables.

This is because changing the `.env` file does not automatically update an already-created container.

To apply the updated configuration, we used:

```bash
docker compose up -d --force-recreate

Explanation:
- docker compose up: Creates or starts the services defined in the Compose file.
- -d: Runs the containers in detached mode (background).
- --force-recreate: Forces Docker Compose to recreate the containers, even if their configuration has not otherwise changed.

After recreating the container, we verified the new values using:

docker compose exec app env
The container successfully received the updated values:

APP_ENV=testing
APP_PORT=7070

Important: Stopping and restarting an existing container does not update its environment variables. Recreating the container applies the updated configuration.

## 7. Protecting Environment Variables with Git

Environment files may contain sensitive information such as:

- Database passwords.
- API keys.
- Access tokens.
- Application credentials.

Committing real secrets to a public GitHub repository can expose them to unauthorized users.

To prevent this, we created a `.gitignore` file containing:

```gitignore
.env

This instructs Git to ignore the .env file.

We verified the rule using:

git check-ignore -v .env

git check-ignore -v .env


The output confirmed that .env was ignored by the rule in .gitignore.
Understanding .env.example
The .env.example file provides sample configuration values for other developers.

Unlike .env, it can be committed to GitHub, provided it contains no real secrets.

Example:
APP_ENV=production
APP_PORT=9090

Security best practice: Never commit real passwords, API keys, access tokens or other secrets to GitHub.

## 8. Key Takeaways

1. Environment variables allow applications to use configurable values instead of hardcoded settings.
2. Docker Compose uses `.env` for variable substitution.
3. The `environment:` section passes variables into the container.
4. Existing containers retain their original environment variables until recreated.
5. `docker compose up -d --force-recreate` applies updated configuration.
6. `.gitignore` helps prevent sensitive environment files from being committed.
7. `.env.example` provides a template for other developers without exposing real secrets.

##9. Practical Project

**Project:** Docker Compose Environment Variables Practice

**Image:** `busybox:1.36`

**Service:** `app`

**Configuration:** Environment variables managed through `.env`.

**Verification:** `docker compose config` and `docker compose exec app env`.

**Outcome:** Successfully changed application configuration and recreated the container to apply the new environment variables.