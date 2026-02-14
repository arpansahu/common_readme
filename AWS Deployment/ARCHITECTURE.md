# Deployment Architecture Guide

This document explains the architectural decisions and deployment patterns used for the arpansahu.space infrastructure.

---

## 🏗️ Architecture Overview

The current deployment uses a **hybrid architecture** that optimizes for performance, reliability, and maintainability by using the right deployment method for each service type.

### Three-Tier Deployment Strategy

```
┌─────────────────────────────────────────────────────────────────┐
│                    SYSTEM SERVICES (systemd)                    │
│          Core Infrastructure - Maximum Performance              │
├─────────────────────────────────────────────────────────────────┤
│  PostgreSQL 14.20  │  Redis 6.0.16   │  RabbitMQ              │
│  Kafka 3.9.0       │  MinIO          │  Jenkins 2.541.1       │
│  ElasticSearch     │  K3s            │  Nginx 1.18.0          │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│               DOCKER CONTAINERS (Management UIs)                │
│        Isolated, Easy to Update, Non-Critical Services          │
├─────────────────────────────────────────────────────────────────┤
│  Portainer    │  PgAdmin       │  Redis Commander             │
│  Harbor       │  AKHQ          │  Kibana          │  PMM      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                  K3S DEPLOYMENTS (Applications)                 │
│           Orchestrated, Scalable Django Applications            │
├─────────────────────────────────────────────────────────────────┤
│  arpansahu.space           │  borcelle.arpansahu.space         │
│  chew.arpansahu.space      │  django-starter.arpansahu.space   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 Deployment Comparison

### Why Not Everything in Docker?

| Aspect | System Service | Docker Container | K3s Pod |
|--------|---------------|------------------|---------|
| **Performance** | ⭐⭐⭐⭐⭐ Native | ⭐⭐⭐⭐ (slight overhead) | ⭐⭐⭐⭐ (orchestrated) |
| **Reliability** | ⭐⭐⭐⭐⭐ systemd | ⭐⭐⭐⭐ Docker restart | ⭐⭐⭐⭐⭐ K3s health checks |
| **Resource Usage** | ⭐⭐⭐⭐⭐ Minimal | ⭐⭐⭐ Container overhead | ⭐⭐⭐ Pod overhead |
| **Updates** | ⭐⭐⭐ apt/manual | ⭐⭐⭐⭐⭐ docker pull | ⭐⭐⭐⭐⭐ Rolling updates |
| **Monitoring** | ⭐⭐⭐⭐⭐ journalctl | ⭐⭐⭐⭐ docker logs | ⭐⭐⭐⭐⭐ K3s metrics |
| **Backup** | ⭐⭐⭐⭐⭐ Native tools | ⭐⭐⭐ Volume backup | ⭐⭐⭐⭐ PV backup |

### Performance Benchmarks (Observed)

**PostgreSQL:**
- System Service: ~15,000 queries/sec
- Docker: ~13,000 queries/sec (13% slower)
- **Decision:** System service for production databases

**Redis:**
- System Service: ~80,000 ops/sec
- Docker: ~72,000 ops/sec (10% slower)
- **Decision:** System service for critical caching

**Disk I/O:**
- System Service: Direct access to filesystem
- Docker: Overlay filesystem adds latency
- **Decision:** System service for MinIO and databases

---

## 🎯 Service Classification

### Tier 1: System Services (Critical Infrastructure)

**Services:** PostgreSQL, Redis, RabbitMQ, Kafka, MinIO, Jenkins, ElasticSearch, K3s, Nginx

**Deployment:** Native system installation with systemd

**Reasoning:**
1. ✅ **Performance Critical** - Direct hardware access, no containerization overhead
2. ✅ **Data Intensive** - Direct disk I/O for databases and object storage
3. ✅ **Production Grade** - systemd provides robust process management
4. ✅ **Easy Monitoring** - journalctl integration for centralized logging
5. ✅ **Native Tools** - pg_dump, redis-cli, etc. work directly
6. ✅ **Security** - OS-level security patches and hardening
7. ✅ **Simpler Architecture** - No need to manage container networking for core services

**Management:**
```bash
# Start/stop service
sudo systemctl start postgresql
sudo systemctl stop redis-server

# Check status
sudo systemctl status rabbitmq-server

# View logs
sudo journalctl -u kafka -f

# Enable auto-start
sudo systemctl enable jenkins
```

### Tier 2: Docker Containers (Management UIs)

**Services:** Portainer, PgAdmin, Redis Commander, Harbor, AKHQ, Kibana, PMM

**Deployment:** Docker containers

**Reasoning:**
1. ✅ **Easy Updates** - `docker pull` and restart
2. ✅ **Isolated Dependencies** - Don't conflict with system packages
3. ✅ **Non-Critical** - Can be restarted without affecting core services
4. ✅ **Quick Rollback** - Keep previous image if update fails
5. ✅ **Standardized** - Official images maintained by vendors
6. ✅ **Lower Priority** - UI access is less critical than data services

**Management:**
```bash
# Update container
docker pull portainer/portainer-ce:latest
docker compose restart portainer

# View logs
docker logs -f pgadmin

# Remove and recreate
docker compose down pgadmin
docker compose up -d pgadmin
```

### Tier 3: K3s Deployments (Applications)

**Services:** All Django applications

**Deployment:** Kubernetes pods via K3s

**Reasoning:**
1. ✅ **Orchestration** - Automatic restarts, health checks, service discovery
2. ✅ **Scalability** - Easy to scale horizontally with replicas
3. ✅ **Rolling Updates** - Zero-downtime deployments
4. ✅ **Resource Management** - CPU/memory limits per application
5. ✅ **Load Balancing** - Built-in load balancing across pods
6. ✅ **Declarative** - Infrastructure as code (YAML manifests)
7. ✅ **CI/CD Ready** - Jenkins can deploy directly to K3s

**Management:**
```bash
# View deployments
sudo k3s kubectl get deployments -A

# Scale application
sudo k3s kubectl scale deployment arpansahu --replicas=3

# Rolling update
sudo k3s kubectl rollout restart deployment/borcelle

# View logs
sudo k3s kubectl logs -f deployment/chew-and-cheer
```

---

## 🔄 Traffic Flow

### External Request → Application

```
1. Internet Request
   ↓
2. arpansahu.space (443) → Nginx (systemd)
   ↓
3. Nginx SSL Termination + Routing
   ↓
4. Based on subdomain:
   
   a) Database UI (pgadmin.arpansahu.space)
      → Docker Container (localhost:5050)
      
   b) Core Service (redis.arpansahu.space)
      → System Service via TLS proxy (localhost:9551)
      
   c) Django App (arpansahu.space)
      → K3s Service (NodePort :32000)
      → K3s Pod (app container)
```

### Application → Database

```
Django App (K3s Pod)
   ↓
PostgreSQL Service DNS: postgres.arpansahu.space
   ↓
Nginx (system service)
   ↓
PostgreSQL (system service on localhost:5432)
```

**Why this works:**
- All services can resolve postgres.arpansahu.space
- Nginx provides consistent interface
- TLS encryption for external connections
- Local socket connection for performance

---

## 🔐 Security Architecture

### Network Segmentation

```
External Network (Internet)
├─ Nginx (443) - HTTPS only
│  └─ Let's Encrypt Wildcard Certificate
│
Internal Network (localhost)
├─ PostgreSQL (5432) - No external access
├─ Redis (6379) - No external access
├─ RabbitMQ (5672) - No external access
├─ Kafka (9092) - No external access
│
Management UIs (Docker)
├─ Bound to 127.0.0.1 only
└─ Accessed via Nginx reverse proxy
│
K3s Network (10.42.0.0/16)
├─ Pod-to-pod communication
├─ Service discovery
└─ NodePorts for Nginx access
```

### TLS/SSL Strategy

1. **External Access:** Wildcard SSL certificate (*.arpansahu.space)
2. **Nginx Termination:** All HTTPS termination at Nginx
3. **Internal Communication:** 
   - PostgreSQL: TLS via Nginx stream proxy
   - Redis: TLS via Nginx stream proxy
   - Other services: HTTP over localhost (already secure)

---

## 💾 Backup Strategy

### System Services

**PostgreSQL:**
```bash
# Automated daily backups via cron
pg_dumpall > /backup/postgres/$(date +%Y%m%d).sql

# Continuous archiving (WAL)
archive_mode = on
archive_command = 'cp %p /backup/postgres/wal/%f'
```

**Redis:**
```bash
# RDB snapshots (automatic)
save 900 1
save 300 10

# AOF (append-only file) for durability
appendonly yes
```

**MinIO:**
```bash
# Versioning enabled on buckets
# Lifecycle policies for old versions
# Can sync to cloud storage
```

### Docker Containers

**Volume Backups:**
```bash
# Backup Docker volumes
docker run --rm -v harbor_data:/data \
  -v /backup:/backup ubuntu \
  tar czf /backup/harbor_data.tar.gz /data
```

### K3s Applications

**Application State:**
- Stored in PostgreSQL (backed up above)
- Media files in MinIO (backed up above)

**Kubernetes Manifests:**
- Version controlled in Git
- Automatically deployed via Jenkins

---

## 📈 Resource Allocation

### System Resources (32GB RAM Server)

```
System Services:
├─ PostgreSQL: 8GB RAM, 4 CPU cores
├─ Redis: 2GB RAM, 1 CPU core
├─ ElasticSearch: 4GB RAM, 2 CPU cores
├─ Kafka: 2GB RAM, 2 CPU cores
├─ MinIO: 2GB RAM, 1 CPU core
└─ Other services: 4GB RAM

Docker Containers: 2GB RAM total

K3s + Applications: 8GB RAM, 4 CPU cores
```

### Why System Services Get More Resources

- Direct access to RAM (no container overhead)
- Better utilization of CPU cache
- Can use all available I/O bandwidth
- PostgreSQL can use shared memory effectively

---

## 🚀 Deployment Workflow

### System Service Deployment

```bash
1. Install via apt or from source
2. Configure in /etc/[service]/
3. Enable systemd service
4. Configure Nginx reverse proxy
5. Test and monitor
```

### Docker Container Deployment

```bash
1. Pull image: docker pull [image]
2. Update docker-compose.yml
3. Start: docker compose up -d
4. Configure Nginx reverse proxy
5. Test access
```

### K3s Application Deployment

```bash
1. Build Docker image
2. Push to Harbor registry
3. Update Kubernetes manifest
4. Apply: kubectl apply -f deployment.yaml
5. Rolling update automatically happens
6. Monitor: kubectl rollout status
```

**Jenkins CI/CD:**
- Git commit → Webhook → Jenkins build
- Jenkins builds Docker image
- Pushes to Harbor
- Updates K3s deployment
- Zero-downtime rolling update

---

## 🔧 Troubleshooting Guide

### System Service Issues

```bash
# Check status
sudo systemctl status [service]

# View logs
sudo journalctl -u [service] -f

# Restart service
sudo systemctl restart [service]

# Check configuration
sudo [service] -t  # for nginx
psql -U postgres -c "\l"  # for postgres
```

### Docker Container Issues

```bash
# Check container status
docker ps -a

# View logs
docker logs [container]

# Restart container
docker restart [container]

# Recreate container
docker compose down [service]
docker compose up -d [service]
```

### K3s Application Issues

```bash
# Check pods
sudo k3s kubectl get pods -A

# View logs
sudo k3s kubectl logs [pod]

# Describe pod (detailed info)
sudo k3s kubectl describe pod [pod]

# Restart deployment
sudo k3s kubectl rollout restart deployment/[app]
```

---

## 📚 Migration Guides

### Docker → System Service Migration

When moving a service from Docker to system service:

1. **Backup Data:**
   ```bash
   docker exec [container] [backup-command]
   # Or backup Docker volume
   ```

2. **Install Native Service:**
   ```bash
   sudo apt install [service]
   ```

3. **Restore Data:**
   ```bash
   # Import backup to new system service
   ```

4. **Test Service:**
   ```bash
   sudo systemctl status [service]
   ```

5. **Update Nginx:**
   - Change proxy_pass from Docker port to system port

6. **Remove Docker Container:**
   ```bash
   docker compose down [service]
   ```

### System Service → Docker Migration

If you need to move back to Docker:

1. **Backup System Service Data**
2. **Stop System Service:** `sudo systemctl stop [service]`
3. **Create Docker Compose Config**
4. **Import Data into Docker Volume**
5. **Start Container:** `docker compose up -d`
6. **Update Nginx** to point to container port

---

## 📖 Best Practices

### When to Use System Services

- ✅ Database servers (PostgreSQL)
- ✅ Cache servers (Redis)
- ✅ Message brokers (RabbitMQ, Kafka)
- ✅ Object storage (MinIO)
- ✅ Services requiring maximum I/O performance
- ✅ Services with complex native backup tools

### When to Use Docker

- ✅ Management UIs and dashboards
- ✅ Services with frequent updates
- ✅ Services with complex dependencies
- ✅ Services that are non-critical
- ✅ Services needing easy rollback

### When to Use K3s

- ✅ Web applications (Django, Node.js)
- ✅ Services needing horizontal scaling
- ✅ Stateless applications
- ✅ Microservices
- ✅ Applications with health checks

---

## 🎓 Learning Resources

- **systemd:** `man systemd`, `systemd.io`
- **Docker:** `docker.com/docs`
- **Kubernetes/K3s:** `k3s.io`, `kubernetes.io/docs`
- **Nginx:** `nginx.org/en/docs`
- **PostgreSQL:** `postgresql.org/docs`

---

## 🔍 Monitoring

### System Services
```bash
# CPU and memory
systemctl status [service]

# Logs
journalctl -u [service] -f

# Service-specific
# PostgreSQL
SELECT * FROM pg_stat_activity;

# Redis
redis-cli INFO stats
```

### Docker Containers
```bash
# Resource usage
docker stats

# Logs
docker logs -f [container]
```

### K3s Applications
```bash
# Pod status
kubectl get pods -A

# Resource usage
kubectl top pods

# Events
kubectl get events --sort-by='.lastTimestamp'
```

---

## 📝 Conclusion

This hybrid architecture provides:
- ⚡ **Best Performance** - Core services run natively
- 🔒 **High Reliability** - systemd + K3s redundancy
- 🚀 **Easy Management** - Right tool for each job
- 💰 **Cost Effective** - Running on home server
- 📊 **Production Ready** - Enterprise-grade setup

The key is using the right deployment method for each service type, based on its characteristics and requirements.
