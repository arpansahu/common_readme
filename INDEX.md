# Complete Server Documentation Index

This directory contains comprehensive documentation for the complete restoration and management of the arpansahu.space production server.

---

## 📋 Main Documentation Files

### 1. [ARCHITECTURE.md](AWS%20Deployment/ARCHITECTURE.md) ⭐ NEW
**Hybrid Deployment Architecture explained**
- Why system services vs Docker vs K3s
- Performance comparisons and benchmarks
- Service classification and deployment patterns
- Traffic flow and security architecture
- Resource allocation and best practices
- Migration guides between deployment types

**Use this for:** Understanding architectural decisions and deployment strategy.

---

### 2. [INSTALLATION_ORDER.md](AWS%20Deployment/INSTALLATION_ORDER.md)
**Recommended installation sequence**
- Phase-by-phase installation with dependencies
- System services vs Docker containers clearly marked
- Time estimates for each service
- Complete dependency tree
- Summary by deployment type

**Use this for:** Following the correct installation sequence.

---

### 3. [README.md](AWS%20Deployment/README.md)
**Quick overview and service list**
- Core services (system services)
- Management tools (Docker containers)
- Quick start guides
- Prerequisites and setup

**Use this for:** Getting started and quick reference.

---

### 4. [Intro.md](AWS%20Deployment/Intro.md)
**Deployment evolution and options**
- Deployment history (Heroku → AWS → Home Server)
- Comparison: AWS vs Hostinger vs Home Server
- Current hybrid architecture diagram
- Home server improvements (2026)

**Use this for:** Understanding deployment options and evolution.

---

## 📂 Service-Specific Documentation

Located in `AWS Deployment/` directory:

### Core Infrastructure (System Services)
- [01-docker/](AWS%20Deployment/01-docker/) - Docker Installation (for management UIs only)
- [02-nginx/](AWS%20Deployment/02-nginx/) - Nginx Setup with SSL
- [03-postgres/](AWS%20Deployment/03-postgres/) - PostgreSQL 14.20 (systemd) ⚡
- [04-redis/](AWS%20Deployment/04-redis/) - Redis 6.0.16 (systemd) ⚡
- [08-minio/](AWS%20Deployment/08-minio/) - MinIO Object Storage (systemd) ⚡
- [09-rabbitmq/](AWS%20Deployment/09-rabbitmq/) - RabbitMQ Message Broker (systemd) ⚡
- [10-kafka/](AWS%20Deployment/10-kafka/) - Kafka 3.9.0 Event Streaming (systemd) ⚡
- [12-jenkins/](AWS%20Deployment/12-jenkins/) - Jenkins 2.541.1 CI/CD (systemd) ⚡
- [15-elasticsearch/](AWS%20Deployment/15-elasticsearch/) - ElasticSearch (systemd) ⚡
- [kubernetes_k3s/](AWS%20Deployment/kubernetes_k3s/) - K3s Kubernetes (systemd) ⚡

⚡ = System service for maximum performance

### Management Tools (Docker Containers)
- [05-portainer/](AWS%20Deployment/05-portainer/) - Docker & K3s Management UI 🐳
- [06-pgadmin/](AWS%20Deployment/06-pgadmin/) - PostgreSQL Admin UI 🐳
- [07-redis_commander/](AWS%20Deployment/07-redis_commander/) - Redis UI 🐳
- [11-harbor/](AWS%20Deployment/11-harbor/) - Private Container Registry 🐳
- [10-kafka/AKHQ.md](AWS%20Deployment/10-kafka/AKHQ.md) - Kafka Management UI 🐳
- [14-pmm/](AWS%20Deployment/14-pmm/) - PostgreSQL Monitoring 🐳

🐳 = Docker container for easy updates

### Network & Utilities
- [airtel/](AWS%20Deployment/airtel/) - Router Admin via Nginx Proxy
- [ssh-web-terminal/](AWS%20Deployment/ssh-web-terminal/) - Browser-based SSH Access
- [home_server/](AWS%20Deployment/home_server/) - Home Server Setup Guide

---

## 🎯 Quick Navigation by Use Case

### "I'm about to format the server"
1. Save [creds.txt](creds.txt) securely (that's all you need!)
2. Format and install fresh Ubuntu 22.04 LTS

### "I just installed fresh Ubuntu"
1. Follow: [FRESH_INSTALLATION_GUIDE.md](FRESH_INSTALLATION_GUIDE.md) from Phase 1
2. Use [creds.txt](creds.txt) for all passwords
3. Refer to service-specific docs in `AWS Deployment/` as needed
4. Use [QUICK_REFERENCE.md](QUICK_REFERENCE.md) for commands
5. After installation, run Django migrations and create superuser

### "Service X is down, how do I fix it?"
1. Check: [QUICK_REFERENCE.md](QUICK_REFERENCE.md) - Section: Quick Troubleshooting
2. Check logs: `docker logs <container>` or `journalctl -u <service>`
3. Refer to service-specific doc in `AWS Deployment/`

### "What's the password for X?"
1. Check: [creds.txt](creds.txt)
2. Or check: [QUICK_REFERENCE.md](QUICK_REFERENCE.md) - Web Access URLs table

### "How do I start/stop X?"
1. Check: [QUICK_REFERENCE.md](QUICK_REFERENCE.md) - Service Start/Stop Commands

### "How do I connect to database/Kafka/Redis?"
1. Check: [QUICK_REFERENCE.md](QUICK_REFERENCE.md) - Database Connection Strings

---

## 🔄 Server Architecture Summary

### Services Distribution

**systemd services (5):**
- Nginx (web server + reverse proxy)
- PostgreSQL 16 (database)
- Jenkins (CI/CD)
- K3s (Kubernetes)
- MinIO (object storage)

**Docker containers (10):**
- redis-external (Redis cache)
- rabbitmq (message broker)
- kafka-kraft (event streaming)
- akhq (Kafka UI)
- harbor-log (+ 8 other Harbor containers)
- portainer (container management)
- portainer_agent (K3s agent)
- guacamole (+ guacd, guacamole-db)

**PM2 process (1):**
- redis-commander (Redis UI)

**Standalone (1):**
- PgAdmin (Python virtualenv)

**K3s deployments (5):**
- arpansahu-dot-me-app (main Django app)
- coredns
- local-path-provisioner
- metrics-server
- portainer-agent

### Network Ports

| Port | Service | Access |
|------|---------|--------|
| 22 | SSH | Public |
| 80 | HTTP (→443) | Public |
| 443 | HTTPS (Nginx) | Public |
| 5432 | PostgreSQL | LAN only |
| 9550 | PostgreSQL TLS | Public (Nginx stream) |
| 6380 | Redis | Localhost |
| 9551 | Redis TLS | Public (Nginx stream) |
| 9092 | Kafka SASL_SSL | Public |
| 9000 | MinIO API | Public |
| 9002 | MinIO Console | Public |
| 8080 | Jenkins | Localhost (Nginx proxy) |
| 15672 | RabbitMQ UI | Localhost (Nginx proxy) |
| 8086 | AKHQ | Localhost (Nginx proxy) |
| 8602 | Harbor | Localhost (Nginx proxy) |
| 9998 | Portainer | Localhost (Nginx proxy) |
| 5050 | PgAdmin | Localhost (Nginx proxy) |
| 8085 | Guacamole | Localhost (Nginx proxy) |
| 9996 | Redis Commander | Localhost (Nginx proxy) |
| 32000 | K3s NodePort | LAN (Nginx proxy) |

---

## ⏱️ Installation Timeline

```
Phase 1: Base System (30 min)
  ├── Ubuntu 22.04 LTS
  ├── Essential tools
  ├── UFW firewall
  ├── Docker
  └── Docker DNS/MTU fix

Phase 2: Nginx + SSL (20 min)
  ├── Nginx
  ├── acme.sh + wildcard SSL
  ├── Nginx configs (arpansahu, services)
  └── Nginx stream (PostgreSQL/Redis TLS)

Phase 3: Databases (15 min)
  ├── PostgreSQL 16
  ├── Redis (Docker)
  └── Redis Commander (PM2)

Phase 4: DevOps Tools (30 min)
  ├── Jenkins
  ├── K3s (--disable=traefik)
  ├── Portainer
  └── Harbor

Phase 5: Application Services (20 min)
  ├── RabbitMQ (Docker)
  ├── Kafka + AKHQ (Docker)
  ├── MinIO (systemd)
  ├── PgAdmin (standalone)
  └── Guacamole (Docker)

Phase 6: Deploy Applications (15 min)
  ├── Build Docker image (Jenkins)
  ├── Push to Harbor
  ├── Deploy to K3s
  └── Configure router proxy

Phase 7: Verification (10 min)
  ├── Service health checks
  ├── SSL verification
  ├── Database connectivity
  └── Web access test

Total: ~2 hours 20 minutes
```

---

## 🎓 Learning Path

### For Beginners
1. Read [Introduction](AWS%20Deployment/Intro.md) first
2. Understand [Docker Installation](AWS%20Deployment/Docker%20Readme/docker_installation.md)
3. Learn [Nginx basics](AWS%20Deployment/nginx.md)
4. Follow [RESTORATION_CHECKLIST.md](RESTORATION_CHECKLIST.md) step by step

### For Experienced Users
1. Skim [SERVER_STATE_DOCUMENTATION.md](SERVER_STATE_DOCUMENTATION.md) for architecture
2. Use [QUICK_REFERENCE.md](QUICK_REFERENCE.md) for commands
3. Refer to specific service docs only when needed

---

## 🔐 Security Notes

1. **creds.txt** - Never commit to public repo, backup securely
2. **SSL certificates** - Backup `~/.acme.sh/` with API tokens
3. **Passwords** - All use strong passwords (see creds.txt)
4. **Firewall** - UFW enabled with minimal open ports
5. **Services** - Most behind Nginx reverse proxy (not directly exposed)
6. **TLS** - PostgreSQL and Redis use TLS via Nginx stream
7. **SASL_SSL** - Kafka uses SASL/PLAIN over TLS

---

## 🆘 Emergency Contacts

**AI Assistant:** Available for restoration assistance with:
- Access to all documentation
- Knowledge of current server state
- Can guide through restoration process
- Provide when needed: passwords from creds.txt, backup files

**Required from you:**
- Fresh Ubuntu 22.04 server ready
- Server IP and SSH access
- Backup files (if restoring data)
- creds.txt for passwords

---

## 📝 Maintenance Schedule

### Daily
- Monitor service health
- Check disk space
- Review error logs

### Weekly
- Check for security updates
- Verify backups
- Review SSL certificate expiry

### Monthly
- Update Docker images
- PostgreSQL vacuum
- Clean old logs

### Every 60 Days
- SSL certificate auto-renewal (acme.sh cron)

---

## 📞 Quick Help

**Issue:** Service won't start  
**Solution:** [QUICK_REFERENCE.md](QUICK_REFERENCE.md) → Troubleshooting → Service Down

**Issue:** Can't access website  
**Solution:** [QUICK_REFERENCE.md](QUICK_REFERENCE.md) → Troubleshooting → Cannot Access Website

**Issue:** SSL error  
**Solution:** [QUICK_REFERENCE.md](QUICK_REFERENCE.md) → SSL Certificate Management

**Issue:** Database connection failed  
**Solution:** [QUICK_REFERENCE.md](QUICK_REFERENCE.md) → Database Connection Strings

**Need to restore server:**  
**Solutioninstall fresh server:**  
**Solution:** [FRESH_INSTALLATION_GUIDE.md](FRESH_INSTALLATION_GUIDE
---

## 🎉 System Status

**Current Server:** arpansahu.space (122.176.93.72)  
**OS:** Ubuntu 22.04 LTS  
**Last Documented:** 31 January 2026  
**Total Services:** 22 services  
**Uptime Target:** 99.9%  
**Estimated Restoration Time:** 2 hours  

---

**All documentation is complete and ready for server restoration! 🚀**
