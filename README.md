# Simple Website — Docker + Jenkins + Nginx + EC2

A static portfolio site served by Nginx in Docker, deployed to an EC2 instance through Jenkins, with a free DuckDNS subdomain.

## Local Development

```bash
# Option 1: just open the file
open index.html        # macOS
start index.html       # Windows

# Option 2: run via Docker (matches production)
docker build -t simple-website .
docker run -d --name simple-website -p 8080:80 simple-website
# visit http://localhost:8080
```

## Deployment Flow

1. Push code to GitHub
2. Pull on EC2 (or let Jenkins do it via webhook)
3. Jenkins builds Docker image and runs container on port 8080
4. Host Nginx reverse-proxies your DuckDNS domain to localhost:8080

See the project conversation / instructions for the full command list.
