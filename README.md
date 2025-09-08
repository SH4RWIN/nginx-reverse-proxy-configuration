# NGINX Reverse Proxy Examples

This repository provides simple and clear examples of how to configure NGINX as a reverse proxy using Docker. It includes two common scenarios: path-based routing and subdomain-based routing.

## Overview

A reverse proxy is a server that sits in front of one or more web servers, intercepting requests from clients. This is useful for distributing load, routing traffic to different backend services, and providing a single point of contact for your application stack.

This project demonstrates:
1.  **Path-Based Routing**: Directing traffic to different backend services based on the URL path (e.g., `/login` goes to the login service, `/home` goes to the home service).
2.  **Subdomain-Based Routing**: Directing traffic based on the subdomain (e.g., `login.yourdomain.com` goes to the login service, `home.yourdomain.com` goes to the home service).

## Why is this useful?

Using NGINX as a reverse proxy is a powerful technique for building scalable and maintainable web applications. Key benefits include:

-   **Load Balancing**: Distribute incoming traffic across multiple backend servers to improve performance and reliability.
-   **Simplified URLs**: Present multiple microservices, running on different ports or servers, under a single, clean domain name.
-   **Centralized Management**: Handle SSL termination, caching, and logging in one place.
-   **Enhanced Security**: Hide the identity and characteristics of your backend servers.

## Project Structure

The repository is structured to be simple and easy to understand:

```
.
├── docker-compose.yml          # Docker setup to run all services
├── nginx.conf                  # NGINX configuration for path-based routing
├── nginx-subdomain-based.conf  # NGINX configuration for subdomain-based routing
├── home/
│   └── index.html              # Sample page for the 'home' service
├── login/
│   └── index.html              # Sample page for the 'login' service
└── welcome/
    └── index.html              # Sample page for the root '/' path
```

-   `docker-compose.yml`: Defines the services, including the main NGINX proxy and several backend web servers (e.g., `login`, `home`, `welcome`).
-   `nginx.conf` / `nginx-subdomain-based.conf`: The core NGINX configuration files.
-   Service Directories (`home/`, `login/`, etc.): Contain simple `index.html` files served by the backend NGINX services.

## Core Configuration

### Path-Based Routing (`nginx.conf`)

This configuration routes requests to backend services based on the URL path.

**Core Code:**
The `location` block is used to match URL paths and proxy the request to the appropriate upstream service. The `rewrite` directive strips the prefix from the path before forwarding it.

```nginx
# Proxy /login → login service, stripping the /login/ prefix
location ^~ /login/ {
    rewrite ^/login/(.*)$ /$1 break;
    proxy_pass http://login;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

To use this, ensure your `docker-compose.yml` maps `nginx.conf`:
```yaml
services:
  nginx:
    # ...
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
```

### Subdomain-Based Routing (`nginx-subdomain-based.conf`)

This configuration routes requests based on the requested subdomain.

**Core Code:**
A separate `server` block is defined for each subdomain, using the `server_name` directive to match the host.

```nginx
server {
    listen 80;
    server_name login.vbox.local;

    location / {
        proxy_pass http://login;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

To use this, update your `docker-compose.yml` to map `nginx-subdomain-based.conf`:
```yaml
services:
  nginx:
    # ...
    volumes:
      - ./nginx-subdomain-based.conf:/etc/nginx/nginx.conf:ro
```

**Important Note:** For subdomain-based routing to work on a local machine, you must add DNS entries for your subdomains to your system's `hosts` file.

-   **Linux/macOS**: `/etc/hosts`
-   **Windows**: `C:\Windows\System32\drivers\etc\hosts`

Add entries like this, pointing your custom subdomains to your local machine:
```
127.0.0.1   login.vbox.local home.vbox.local dvwa.vbox.local
```

## How to Run

1.  Choose your desired configuration (`nginx.conf` or `nginx-subdomain-based.conf`) and make sure it's the one mapped in `docker-compose.yml`.
2.  Run Docker Compose from the root of the project:
    ```sh
    docker-compose up -d
    ```
3.  Access the services:
    -   For **path-based**: `http://localhost/login/`, `http://localhost/home/`
    -   For **subdomain-based**: `http://login.vbox.local/`, `http://home.vbox.local/` (after editing your hosts file).

## Where Can You Use This?

-   **Microservices Architecture**: As an API gateway to route requests to various microservices.
-   **Hosting Multiple Apps**: Host multiple applications (e.g., a blog, a documentation site, and a web app) on a single server with one IP address.
-   **Development Environments**: Simulate a production environment locally with multiple services running behind a single entry point.
