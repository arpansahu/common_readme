# AWS Deployment Documentation - Recommended Installation Order

This guide provides the **recommended sequence** for installing all services on your home server. Services are organized by dependencies and prerequisites.

---

## 🏗️ Architecture Overview

**Current deployment uses a hybrid architecture for optimal performance:**

### System Services (systemd)
Core infrastructure services run natively for:
- ✅ Better performance (direct system access, no containerization overhead)
- ✅ Production-grade reliability (systemd management)
- ✅ Easy monitoring (journalctl integration)
- ✅ Native backup/restore tools

**Services:** PostgreSQL, Redis, RabbitMQ, Kafka, MinIO, Jenkins, ElasticSearch, K3s, Nginx

### Docker Containers
Management UIs only, run in Docker for:
- ✅ Easy updates (pull new image)
- ✅ Isolated dependencies
- ✅ Can restart without affecting core services

**Services:** Portainer, PgAdmin, Redis Commander, Harbor, AKHQ, Kibana, PMM

### K3s Deployments
Django applications run in K3s for:
- ✅ Container orchestration
- ✅ Easy scaling and rolling updates
- ✅ Service discovery

---

## 📋 Installation Phases

### Phase 1: Foundation (Required First)

**1. Nginx with SSL**
- **Guide:** [02-nginx/README.md](02-nginx/README.md)
- **Why First:** Provides HTTPS for all web services and reverse proxy
- **Prerequisites:** Domain name, DNS configured
- **Time:** 20 minutes
- **Status:** System Service (systemd)

**2. Docker & Docker Compose**
- **Guide:** [01-docker/docker_installation.md](01-docker/docker_installation.md)
- **Why:** Needed for management UI containers only (not core services)
- **Time:** 10 minutes
- **Verification:**
  ```bash
  docker --version
  docker compose version
  ```

---

### Phase 2: Core Data Services (System Services)

**3. PostgreSQL**
- **Guide:** [03-postgres/README.md](03-postgres/README.md)
- **Prerequisites:** None (installs directly on system)
- **Why:** Primary database for Django applications
- **Time:** 15 minutes
- **Port:** 5432 (local), 9552 (TLS via Nginx)
- **Status:** System Service (systemd)

**4. Redis**
- **Guide:** [04-redis/README.md](04-redis/README.md)
- **Prerequisites:** None (installs directly on system)
- **Why:** Caching and session storage
- **Time:** 10 minutes
- **Port:** 6379 (local), 9551 (TLS via Nginx)
- **Status:** System Service (systemd)

---

### Phase 3: Management UI Tools (Docker Containers)

**5. Portainer** (Docker UI)
- **Guide:** [05-portainer/README.md](05-portainer/README.md)
- **Prerequisites:** Docker installed
- **Why:** Makes Docker container management visual and easier
- **Time:** 10 minutes
- **Access:** https://portainer.arpansahu.space
- **Status:** Docker Container

**6. PgAdmin** (PostgreSQL UI)
- **Guide:** [06-pgadmin/README.md](06-pgadmin/README.md)
- **Prerequisites:** Docker installed, PostgreSQL server running
- **Time:** 10 minutes
- **Access:** https://pgadmin.arpansahu.space
- **Status:** Docker Container

**7. Redis Commander** (Redis UI)
- **Guide:** [07-redis_commander/README.md](07-redis_commander/README.md)
- **Prerequisites:** Redis running, Docker installed
- **Time:** 10 minutes
- **Access:** https://redis.arpansahu.space
- **Status:** Docker Container

---

### Phase 4: Object Storage & Registry (Hybrid)

**8. MinIO** (S3-compatible storage)
- **Guide:** [08-minio/README.md](08-minio/README.md)
- **Prerequisites:** None (installs directly on system)
- **Why:** Store Django media files, backups
- **Time:** 15 minutes
- **Access:** https://minio.arpansahu.space (console)
- **API:** https://minioapi.arpansahu.space
- **Status:** System Service (systemd)

**9. Harbor** (Docker Registry)
- **Guide:** [11-harbor/harbor.md](11-harbor/harbor.md)
- **Prerequisites:** Docker, Docker Compose
- **Why:** Private Docker image registry
- **Time:** 20 minutes
- **Access:** https://harbor.arpansahu.space
- **Status:** Docker Container

---

### Phase 5: Message Queue & Streaming (System Services)

**10. RabbitMQ**
- **Guide:** [09-rabbitmq/README.md](09-rabbitmq/README.md)
- **Prerequisites:** None (installs directly on system)
- **Why:** Message broker for Celery tasks
- **Time:** 15 minutes
- **Access:** https://rabbitmq.arpansahu.space (management UI)
- **Port:** 5672 (AMQP), 15672 (Management)
- **Status:** System Service (systemd)

**11. Kafka + AKHQ**
- **Guide:** [10-kafka/README.md](10-kafka/README.md)
- **Prerequisites:** Java installed, Docker for AKHQ UI
- **Why:** Event streaming platform
- **Time:** 25 minutes
- **Access:** https://kafka.arpansahu.space (via AKHQ UI)
- **Port:** 9092 (Kafka)
- **Status:** Kafka (systemd), AKHQ (Docker)

---

### Phase 6: CI/CD & Container Orchestration

**12. Jenkins**
- **Guide:** [12-jenkins/README.md](12-jenkins/README.md)
- **Prerequisites:** Java 17
- **Why:** CI/CD automation for building and deploying applications
- **Time:** 20 minutes
- **Access:** https://jenkins.arpansahu.space
- **Status:** System Service (systemd)

**13. K3s Kubernetes** (Recommended for Applications)
- **Guide:** [kubernetes_k3s/README.md](kubernetes_k3s/README.md)
- **Prerequisites:** None (lightweight Kubernetes)
- **Why:** Container orchestration for Django applications with scaling and rolling updates
- **Time:** 30 minutes
- **Note:** Applications run as K3s deployments, not standalone Docker containers
- **Status:** System Service (systemd)
- **Management:** Via Portainer (https://portainer.arpansahu.space)

---

### Phase 7: Monitoring & Search (Optional)

**14. ElasticSearch + Kibana**
- **Guide:** [15-elasticsearch/README.md](15-elasticsearch/README.md)
- **Prerequisites:** Java installed, Docker for Kibana
- **Why:** Search engine and log visualization
- **Time:** 25 minutes
- **Access:** https://kibana.arpansahu.space (UI)
- **Status:** ElasticSearch (systemd), Kibana (Docker)

**15. PMM (Percona Monitoring)**
- **Guide:** [14-pmm/README.md](14-pmm/README.md)
- **Prerequisites:** Docker installed, PostgreSQL running
- **Why:** PostgreSQL performance monitoring
- **Time:** 15 minutes
- **Access:** https://pmm.arpansahu.space
- **Status:** Docker Container

---

### Phase 8: Network Utilities & Access Tools

**16. SSH Web Terminal**
- **Guide:** [ssh-web-terminal/README.md](ssh-web-terminal/README.md)
- **Prerequisites:** Nginx with SSL, Node.js
- **Why:** Browser-based SSH access to server
- **Time:** 15 minutes
- **Access:** https://ssh.arpansahu.space
- **Status:** Can be systemd or Docker

**17. Airtel Router Admin** (via nginx proxy)
- **Guide:** [airtel/README.md](airtel/README.md)
- **Prerequisites:** Nginx with SSL
- **Why:** Easy HTTPS access to router admin panel
- **Time:** 10 minutes
- **Access:** https://airtel.arpansahu.space
- **Status:** Nginx Reverse Proxy

---

## 🔄 Service Dependencies Tree

```
System Services (systemd):
├── Nginx (SSL) - Reverse proxy for all services
├── PostgreSQL 14.20 - Primary database
├── Redis 6.0.16 - Cache and sessions
├── RabbitMQ - Message broker
├── Kafka 3.9.0 - Event streaming
├── MinIO - S3-compatible object storage
├── Jenkins 2.541.1 - CI/CD automation
├── ElasticSearch - Search and logs
└── K3s - Kubernetes for application orchestration
    └── Django Apps (deployed as K3s pods)
        ├── arpansahu.space
        ├── borcelle.arpansahu.space
        ├── chew.arpansahu.space
        └── django-starter.arpansahu.space

Docker Containers (Management UIs):
├── Portainer - Manage Docker & K3s
├── PgAdmin - PostgreSQL UI
├── Redis Commander - Redis UI
├── Harbor - Docker registry
├── AKHQ - Kafka UI
├── Kibana - ElasticSearch UI
└── PMM - PostgreSQL monitoring
```

---

## 📊 Summary by Deployment Type

### System Services (Native - systemd)
**Total: 9 services**
- Nginx, PostgreSQL, Redis, RabbitMQ, Kafka, MinIO, Jenkins, ElasticSearch, K3s

**Advantages:**
- Best performance (no containerization overhead)
- Direct system access
- Easy backup with native tools
- Production-grade management via systemd

### Docker Containers
**Total: 7 services (Management UIs only)**
- Portainer, PgAdmin, Redis Commander, Harbor, AKHQ, Kibana, PMM

**Advantages:**
- Easy updates (pull new image)
- Isolated dependencies
- Can restart without affecting core services

### K3s Deployments
**All Django Applications**

**Advantages:**
- Container orchestration
- Easy scaling
- Rolling updates
- Service discovery
- Resource limits

---

---

## ⏱️ Total Installation Time

- **Minimal Setup** (Docker + PostgreSQL + Redis + MinIO): ~1 hour
- **Standard Setup** (Add Portainer, PgAdmin, Redis Commander): ~1.5 hours  
- **Complete Setup** (All services): ~3 hours

---

## 🎯 Recommended Starting Point

### For Development
1. Docker
2. PostgreSQL
3. Redis
4. MinIO
5. Portainer (for management)

### For Production
1. Docker
2. Nginx SSL
3. Portainer
4. PostgreSQL + PgAdmin
5. Redis + Redis Commander
6. MinIO
7. Harbor
8. RabbitMQ
9. Kafka (if needed for event streaming)

---

## 📝 Notes

- **Always install Docker first** - it's a prerequisite for almost everything
- **Nginx SSL should be second** - provides HTTPS for all web UIs
- **Install management tools early** (Portainer, PgAdmin) - makes debugging easier
- **Data services before applications** - databases must exist before apps connect
- **Kubernetes is optional** - only needed for container orchestration at scale

---

## 🔍 Quick Reference

| Service | Guide | Port/Access | Dependencies |
|---------|-------|-------------|--------------|
| Docker | [docker/](docker/) | - | None |
| Nginx | Existing setup | 80, 443 | None |
| Portainer | [portainer/](portainer/) | https://portainer.arpansahu.space | Docker |
| PostgreSQL | [postgres/](postgres/) | 5432 | Docker |
| PgAdmin | [pgadmin/](pgadmin/) | https://pgadmin.arpansahu.space | Docker, PostgreSQL |
| Redis | [redis/](redis/) | 6380 | Docker |
| Redis Commander | [redis_commander/](redis_commander/) | https://redis.arpansahu.space | Redis, Node.js/Docker |
| MinIO | [minio/](minio/) | https://minio.arpansahu.space | Docker |
| Harbor | [harbor/](harbor/) | https://harbor.arpansahu.space | Docker, Docker Compose |
| RabbitMQ | [rabbitmq/](rabbitmq/) | https://rabbitmq.arpansahu.space | Docker |
| Kafka | [kafka/](kafka/) | https://kafka.arpansahu.space | Docker, Nginx SSL |
| K3s | [kubernetes/](kubernetes/) | - | Portainer |
| Airtel Router | [airtel/](airtel/) | https://airtel.arpansahu.space | Nginx SSL |

---

## 🆘 Need Help?

- **Can't find a guide?** Check the [INDEX.md](../INDEX.md) for all documentation
- **Installation failed?** Each service README has a detailed troubleshooting section
- **Want quick commands?** See [QUICK_REFERENCE.md](../QUICK_REFERENCE.md)
