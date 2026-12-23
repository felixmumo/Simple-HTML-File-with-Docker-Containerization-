# Docker Desktop -- Beginner to Practical Guide

**Operating system:** Windows 11\
**Environment:** Docker Desktop\
**Learning project:** My First Website\
**Web server:** Nginx\
**Website address:** http://localhost:8080

------------------------------------------------------------------------

## 1. Introduction to Docker

Docker is a platform for packaging and running applications in
containers. A container includes the application and the components it
needs to run, helping it behave consistently across different
environments.

For example, instead of installing a web server directly on Windows, you
can run it in a Docker container.

### Important Docker terminology

  Term             Meaning
  ---------------- ---------------------------------------------------------
  Docker Desktop   Windows application for managing Docker
  Image            A packaged template used to create containers
  Container        An instance of an image
  Dockerfile       Instructions used to build an image
  Docker Hub       Online registry for sharing and downloading images
  Volume           Storage that can persist beyond a container's lifecycle
  Port             A communication endpoint used to access an application
  Docker Compose   Tool for defining and running multiple containers
  Network          Allows containers to communicate

### The basic Docker workflow

1.  Create application files.
2.  Write a Dockerfile.
3.  Build a Docker image.
4.  Create and start a container.
5.  Access the application through a browser.

**Application → Dockerfile → Image → Container → Browser**

------------------------------------------------------------------------

## 2. Our first Docker project

The project is stored on the Windows Desktop:

``` text
Desktop
└── Docker Projects
    └── My First Website
        ├── index.html
        └── Dockerfile
```

Open PowerShell or the VS Code terminal and navigate to the project:

``` powershell
cd "$HOME\Desktop\Docker Projects\My First Website"
```

Check the current directory:

``` powershell
pwd
```

List the files:

``` powershell
dir
```

### Understanding the Dockerfile

Our `Dockerfile` contains:

``` dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

-   `FROM` selects the base image.
-   `COPY` copies the website file into the image.
-   `EXPOSE` documents the port used by Nginx inside the container.

------------------------------------------------------------------------

## 3. Building a Docker image

Run this command from the folder containing the Dockerfile:

``` powershell
docker build -t my-first-website:1.0 .
```

Command breakdown:

  Part                 Meaning
  -------------------- ---------------------------------------------
  `docker build`       Build an image
  `-t`                 Assign a name and tag
  `my-first-website`   Image name
  `1.0`                Image tag or version
  `.`                  Use the current folder as the build context

List downloaded and locally built images:

``` powershell
docker images
```

Inspect an image:

``` powershell
docker image inspect my-first-website:1.0
```

Remove an image when it is no longer needed:

``` powershell
docker rmi my-first-website:1.0
```

You may need to remove containers that use the image before removing it.

------------------------------------------------------------------------

## 4. Running a Docker container

Create and start a container from the image:

``` powershell
docker run -d --name my-first-website -p 8080:80 my-first-website:1.0
```

Command breakdown:

  Part                     Meaning
  ------------------------ -------------------------------------------
  `docker run`             Create and start a container
  `-d`                     Run in the background
  `--name`                 Set the container's name
  `-p 8080:80`             Map laptop port 8080 to container port 80
  `my-first-website:1.0`   Image used to create the container

Open the website:

**http://localhost:8080**

### Understanding port mapping

``` text
Your Windows laptop             Nginx container
localhost:8080  ------------->  container port 80
```

Port `8080` is on your laptop. Port `80` is inside the container.

------------------------------------------------------------------------

## 5. Managing Docker containers

### View running containers

``` powershell
docker ps
```

Shows containers that are currently running.

### View all containers

``` powershell
docker ps -a
```

Shows running and stopped containers.

### Stop a container

``` powershell
docker stop my-first-website
```

### Start an existing stopped container

``` powershell
docker start my-first-website
```

### Restart a container

``` powershell
docker restart my-first-website
```

### View container logs

``` powershell
docker logs my-first-website
```

Follow new log entries:

``` powershell
docker logs -f my-first-website
```

Press `Ctrl+C` to stop following logs. This does not stop the container.

### Inspect container details

``` powershell
docker inspect my-first-website
```

This displays configuration, networking, mounts and other details.

### Open a shell inside the container

``` powershell
docker exec -it my-first-website sh
```

To leave the container shell:

``` sh
exit
```

------------------------------------------------------------------------

## 6. Updating the website

The HTML file was copied into the image when the image was built.
Editing the file on your laptop does not automatically update the copy
inside the existing container.

To publish an update using this simple setup:

### Step 1: Stop the old container

``` powershell
docker stop my-first-website
```

### Step 2: Remove the old container

``` powershell
docker rm my-first-website
```

### Step 3: Build a new image version

``` powershell
docker build -t my-first-website:1.1 .
```

### Step 4: Start a new container

``` powershell
docker run -d --name my-first-website -p 8080:80 my-first-website:1.1
```

Refresh http://localhost:8080 to see the changes.

------------------------------------------------------------------------

## 7. Docker volumes and persistent data

A container can be removed and recreated. Data stored only in its
writable container layer may be lost when the container is removed.
Volumes provide storage managed by Docker that can persist independently
of a container.

Create a volume:

``` powershell
docker volume create my-database-data
```

List volumes:

``` powershell
docker volume ls
```

Inspect a volume:

``` powershell
docker volume inspect my-database-data
```

Remove a volume:

``` powershell
docker volume rm my-database-data
```

**Warning:** Removing a volume can permanently delete the data stored in
it. Back up important data before removing volumes.

------------------------------------------------------------------------

## 8. Docker networks

Docker networks allow containers to communicate with each other. For
example, a PHP application container can connect to a MySQL container
over a shared Docker network.

Create a network:

``` powershell
docker network create my-development-network
```

List networks:

``` powershell
docker network ls
```

Inspect a network:

``` powershell
docker network inspect my-development-network
```

Remove a network:

``` powershell
docker network rm my-development-network
```

A network cannot normally be removed while containers are still
connected to it. Disconnect or remove those containers first.

------------------------------------------------------------------------

## 9. Docker Compose

Docker Compose lets you define an application made up of multiple
services in a YAML file, commonly named `compose.yaml` or
`docker-compose.yml`.

For example, a development environment could contain:

-   Apache and PHP for the website.
-   MySQL for the database.
-   phpMyAdmin for database administration.

Common commands, run from the folder containing the Compose file:

Start services in the background:

``` powershell
docker compose up -d
```

Build images and start services:

``` powershell
docker compose up -d --build
```

List services:

``` powershell
docker compose ps
```

View logs:

``` powershell
docker compose logs
```

Follow logs:

``` powershell
docker compose logs -f
```

Stop services without removing containers:

``` powershell
docker compose stop
```

Start existing services:

``` powershell
docker compose start
```

Stop and remove the containers and Compose-created network:

``` powershell
docker compose down
```

**Data safety:** `docker compose down` normally preserves named volumes.
Adding `-v` removes the Compose-managed volumes too, which can delete
database data. Do not use `docker compose down -v` unless you intend to
remove that data.

------------------------------------------------------------------------

## 10. Docker command cheat sheet

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `docker --version`                  Check Docker CLI version

  `docker info`                       View Docker engine information

  `docker images`                     List local images

  `docker ps`                         List running containers

  `docker ps -a`                      List all containers

  `docker build`                      Build an image

  `docker run`                        Create and start a container

  `docker start`                      Start a stopped container

  `docker stop`                       Stop a running container

  `docker restart`                    Restart a container

  `docker rm`                         Remove a container

  `docker rmi`                        Remove an image

  `docker logs`                       View container logs

  `docker inspect`                    View detailed configuration

  `docker exec`                       Run a command inside a container

  `docker pull`                       Download an image

  `docker push`                       Upload an image to a registry

  `docker volume ls`                  List volumes

  `docker network ls`                 List networks

  `docker compose up -d`              Start Compose services in the
                                      background

  `docker compose down`               Stop and remove Compose containers
                                      and network
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 11. Troubleshooting common problems

### Error: Container name already in use

Example:

``` text
The container name is already in use.
```

Check all containers:

``` powershell
docker ps -a
```

If you are sure the old container is no longer needed, remove it:

``` powershell
docker rm -f my-first-website
```

Then run the container again.

### Error: Port already allocated

Example:

``` text
Bind for 0.0.0.0:8080 failed: port is already allocated.
```

Use another available laptop port, such as 8081:

``` powershell
docker run -d --name my-first-website -p 8081:80 my-first-website:1.0
```

Open:

**http://localhost:8081**

### Error: Docker daemon is not running

1.  Open Docker Desktop.
2.  Wait for the Docker engine to finish starting.
3.  Retry the command.

### Website is not loading

Check whether the container is running:

``` powershell
docker ps
```

Check its logs:

``` powershell
docker logs my-first-website
```

Confirm the port mapping and check that the browser is using the correct
localhost port.

------------------------------------------------------------------------

## 12. Preparing for PHP, MySQL and Business Central

After learning these commands, the next practical project can be a PHP
and MySQL development environment.

A possible architecture is:

``` text
DOCKER DESKTOP
│
└── PHP DEVELOPMENT ENVIRONMENT
    │
    ├── Apache + PHP
    │   └── PHP applications
    │
    ├── MySQL
    │   └── Application database
    │
    ├── phpMyAdmin
    │   └── Database administration
    │
    └── Docker network
        └── Container communication
```

Business Central requires a different setup from the Nginx website
exercise. Its local development containers use Microsoft's Business
Central container images and Windows-container configuration, together
with the appropriate Business Central artifacts and development tools.
Do not assume that the Nginx Dockerfile or the Linux-container setup can
be reused directly for Business Central.

Before attempting a full local Business Central environment, check the
Windows edition, virtualization, disk space and available memory. An 8
GB laptop is constrained for running Business Central and its supporting
services.

Useful Microsoft documentation:

-   Business Central container development:
    https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-running-container-development
-   Docker Desktop for Windows:
    https://docs.docker.com/desktop/setup/install/windows-install/
-   Docker Compose: https://docs.docker.com/compose/

------------------------------------------------------------------------

## 13. Learning checklist

Use this checklist to track your progress:

-   [ ] Understand Docker images and containers.
-   [ ] Navigate to a project folder using PowerShell.
-   [ ] Create a Dockerfile.
-   [ ] Build an image using `docker build`.
-   [ ] Run a container using `docker run`.
-   [ ] Access a website through localhost.
-   [ ] List running and stopped containers.
-   [ ] Stop, start and restart containers.
-   [ ] Read container logs.
-   [ ] Inspect a container.
-   [ ] Understand port mapping.
-   [ ] Create and inspect Docker volumes.
-   [ ] Create and inspect Docker networks.
-   [ ] Understand Docker Compose.
-   [ ] Prepare for a PHP and MySQL project.
-   [ ] Understand the additional requirements for Business Central
    containers.

**Build. Run. Test. Manage. Deploy.**

*End of guide.*
