# GLPI Deployment with Docker Compose

Deployment of GLPI (IT asset management and helpdesk) on Ubuntu, for demonstration purposes.

## Environment
| Component | Version |
|---|---|
| Host OS | Ubuntu 26.04 LTS |
| GLPI | 12.0.3 (image `glpi/glpi:12.0.3`) |
| PHP | 8.5.13 |
| Database | MySQL 8.4 |

## Architecture
```mermaid
flowchart LR
    U[Browser] -->|port 8080| G[glpi container]
    G -->|port 3306| D[(db container: MySQL)]
```

The database port is not published on the host.

## Repository content
- `docker-compose.yml`: definition of the two services
- `.env.example`: variables to set
- `.gitignore`: keeps the `.env` file out of Git

## Getting started
```bash
git clone https://github.com/edohkaka13/glpi-deploiement-lab.git
cd glpi-deploiement-lab
cp .env.example .env      # then set your own passwords
docker compose up -d
```

Open `http://localhost:8080`.

## Useful commands
```bash
docker compose ps             # service status
docker compose logs -f glpi   # application logs
docker compose down           # stop and remove the containers
```

## Skills demonstrated
- Deploying a multi-container application with Docker Compose
- Keeping passwords out of version control
- Versioning and documenting a project with Git and GitHub
## Screenshots
### Dashboard
![Dashboard](captures/dashboard.png)

### Ticket
![Ticket](captures/ticket.png)
