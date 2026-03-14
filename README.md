# Modo Energy Data Platform POC

Production-ready data platform demonstrating API design, infrastructure-as-code, workflow orchestration, and cloud deployment patterns for high-performance energy market data systems.

## Architecture

- **Python APIs**: FastAPI-based REST endpoints with versioned contracts, async processing, and comprehensive OpenAPI documentation
- **Infrastructure-as-Code**: Terraform modules for AWS/GCP cloud provisioning, networking, container orchestration, and monitoring
- **Workflow Orchestration**: Apache Airflow DAGs for data pipeline automation, scheduling, and dependency management
- **Cloud Deployment**: Docker containerization, Kubernetes manifests, CI/CD automation, and environment parity (dev/staging/prod)
- **Observability**: Prometheus metrics, Grafana dashboards, structured logging, and alerting for production systems

## Technology Stack

- **Backend**: Python 3.11+, FastAPI, Pydantic, SQLAlchemy
- **Infrastructure**: Terraform, AWS (EC2, RDS, S3, CloudWatch) / GCP (Compute Engine, Cloud SQL, GCS, Cloud Monitoring)
- **Orchestration**: Apache Airflow, Celery, Redis
- **Containerization**: Docker, Kubernetes, Helm
- **Monitoring**: Prometheus, Grafana, OpenTelemetry
- **CI/CD**: GitHub Actions, pre-commit hooks, automated testing

## Key Features

### 1. High-Performance APIs

- FastAPI endpoints serving energy market datasets with sub-200ms p95 latency
- Versioned API contracts (v1, v2) with backward compatibility
- Async request handling, connection pooling, and caching strategies
- Comprehensive OpenAPI/Swagger documentation
- Rate limiting, authentication, and error handling

### 2. Infrastructure-as-Code

- Terraform modules for cloud resource provisioning (VPC, subnets, load balancers, databases, storage)
- Environment-specific variable files (dev/staging/prod) for infrastructure parity
- Remote state management with S3/GCS backend
- Automated validation, cost estimation, and security scanning

### 3. Data Pipeline Orchestration

- Apache Airflow DAGs for ETL workflows: data ingestion, transformation, validation, and loading
- Sensor-based task dependencies, retries, and failure handling
- Dynamic DAG generation from configuration files
- Monitoring dashboards for pipeline execution, SLAs, and resource usage

### 4. Cloud Deployment

- Docker multi-stage builds for optimized container images
- Kubernetes deployment manifests with horizontal pod autoscaling
- ConfigMaps and Secrets for environment configuration
- Health checks, readiness probes, and graceful shutdown handling

### 5. Observability & Monitoring

- Prometheus metrics export (request latency, throughput, error rate, resource usage)
- Grafana dashboards for API performance, infrastructure health, and pipeline metrics
- Structured JSON logging with correlation IDs for distributed tracing
- Alerting rules for critical thresholds (API latency >500ms, error rate >1%, CPU >80%)

## Sample Use Cases

- **Energy Market Data APIs**: Real-time and historical energy price data endpoints with aggregation, filtering, and time-series queries
- **Data Pipeline Automation**: Scheduled workflows for ingesting market data from external sources, transforming to standardized schemas, and loading to data warehouse
- **Cloud Infrastructure Management**: Automated provisioning of scalable, secure cloud environments with infrastructure-as-code best practices

## Development Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Run local API server
uvicorn api.main:app --reload --port 8000

# Access API documentation
# http://localhost:8000/docs (Swagger UI)
# http://localhost:8000/redoc (ReDoc)

# Run Airflow locally
airflow db init
airflow webserver --port 8080
airflow scheduler

# Provision infrastructure (Terraform)
cd infrastructure/
terraform init
terraform plan -var-file=environments/dev.tfvars
terraform apply -var-file=environments/dev.tfvars
```

## Production Deployment

- Kubernetes manifests for scalable deployment with horizontal pod autoscaling
- Terraform modules for cloud infrastructure (AWS EKS / GCP GKE)
- CI/CD pipeline with GitHub Actions (build, test, deploy)
- Monitoring stack with Prometheus + Grafana

## Project Structure

```
modo-energy-data-platform-poc/
├── api/                        # FastAPI application
│   ├── main.py                 # API entry point
│   ├── routers/                # API endpoints
│   ├── models/                 # Pydantic models
│   └── services/               # Business logic
├── infrastructure/             # Terraform modules
│   ├── main.tf                 # Root module
│   ├── variables.tf            # Input variables
│   ├── outputs.tf              # Output values
│   └── environments/           # Environment-specific configs
├── airflow/                    # Airflow DAGs
│   ├── dags/                   # Workflow definitions
│   └── plugins/                # Custom operators
├── k8s/                        # Kubernetes manifests
│   ├── deployment.yaml         # App deployment
│   ├── service.yaml            # Service definition
│   └── hpa.yaml                # Horizontal pod autoscaler
├── monitoring/                 # Observability config
│   ├── prometheus.yml          # Prometheus scrape config
│   └── grafana-dashboards/     # Grafana dashboard JSON
├── requirements.txt            # Python dependencies
└── Dockerfile                  # Container image definition
```
