# Backend Food Delivery Project

This project contains the backend services for the food delivery application, organized into microservices and an API gateway.

## Directory Structure

```
backend/
├── api-gateway/                   # Kong/Traefik configuration
│   ├── kong.yml                   # Kong declarative config
│   └── traefik.yml                # Traefik dynamic config
│
├── user-service/                  # FastAPI microservice
│   ├── src/
│   │   ├── api/                  # API routes (auth, users)
│   │   ├── models/               # Pydantic/SQLAlchemy models
│   │   ├── database/             # PostgreSQL setup
│   │   └── main.py               # Service entry point
│   ├── Dockerfile
│   └── requirements.txt
│
├── restaurant-service/            # Similar structure to user-service
├── order-service/
├── payment-service/
└── notification-service/
│
├── infrastructure/
│   ├── docker-compose.yml         # Local dev with containers
│   ├── kubernetes/                # Production manifests
│   │   ├── user-service-deployment.yaml
│   │   └── kong-ingress.yaml
│   └── terraform/                 # Cloud provisioning (AWS/GCP)
│
├── scripts/                       # Utility scripts
│   ├── deploy.sh
│   └── migrate-db.sh
│
├── monitoring/                    # Prometheus, Grafana, ELK configs
└── README.md                      # Project setup guide
