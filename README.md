# Convex Self-Hosted Setup

This directory contains a self-hosted Convex backend setup using Docker.

## 🚀 Quick Start

```bash
# Start the services
docker compose up -d

# Generate admin key (run once)
docker compose exec backend ./generate_admin_key.sh

# Check status
docker compose ps
```

## 📋 Prerequisites

- Docker
- npm/Node.js
- Access to ports 3210, 3211, and 6791

## 🔗 Access Points

- **Backend API**: http://localhost:3210
- **HTTP Actions**: http://localhost:3211
- **Dashboard**: http://localhost:6791

## ⚙️ Configuration

### Environment Variables for Your Projects

Add these to your project's `.env.local`:

```bash
CONVEX_SELF_HOSTED_URL='http://localhost:3210'
CONVEX_SELF_HOSTED_ADMIN_KEY='your-generated-admin-key-here'
```


## 🛠️ Management Commands

### Service Management
```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# Restart services
docker compose restart

# View logs
docker compose logs -f

# View logs for specific service
docker compose logs -f backend
docker compose logs -f dashboard
```

### Status Checks
```bash
# Check container status
docker compose ps

# Test backend connectivity
curl http://localhost:3210/version

# Test dashboard accessibility
curl -I http://localhost:6791
```

### Data Management
```bash
# View persistent data volume
docker volume ls | grep convex

# Backup data volume (optional)
docker run --rm -v convex_data:/data -v $(pwd):/backup alpine tar czf /backup/convex-backup.tar.gz -C /data .

# Restore data volume (optional)
docker run --rm -v convex_data:/data -v $(pwd):/backup alpine tar xzf /backup/convex-backup.tar.gz -C /data
```

## 🔍 Troubleshooting

### Common Issues

1. **Port conflicts:**
   ```bash
   # Check what's using the ports
   sudo netstat -tulpn | grep :3210
   sudo netstat -tulpn | grep :6791
   ```

2. **Services won't start:**
   ```bash
   # Check logs for errors
   docker compose logs
   
   # Restart with fresh pull
   docker compose down
   docker compose pull
   docker compose up -d
   ```

3. **Can't generate admin key:**
   ```bash
   # Make sure backend is healthy
   docker compose ps
   
   # Wait a moment for startup, then retry
   docker compose exec backend ./generate_admin_key.sh
   ```

### Health Checks
```bash
# Verify all services are running
docker compose ps

# Expected output should show:
# - convex-backend-1: Up X minutes (healthy)
# - convex-dashboard-1: Up X minutes
```

## 📚 Database Options

By default, Convex uses SQLite. For production, consider:

### PostgreSQL Setup
```bash
# Add to docker-compose.yml or use external Postgres
POSTGRES_URL="postgresql://user:password@localhost:5432/convex_self_hosted"
```

### MySQL Setup
```bash
# Add to docker-compose.yml or use external MySQL
MYSQL_URL="mysql://user:password@localhost:3306/convex_self_hosted"
```

## 🔒 Security Notes

1. **Change default admin key** in production
2. **Use HTTPS** in production environments
3. **Secure database connections** with proper credentials
4. **Regular backups** of your data volume
5. **Network security** - consider firewall rules for ports

## 📖 Additional Resources

- [Official Convex Self-Hosting Guide](https://github.com/get-convex/convex-backend/blob/main/self-hosted/README.md)
- [Convex Documentation](https://docs.convex.dev/)
- [Discord Community](https://discord.gg/convex) - #self-hosted channel

## 🏗️ Project Integration

To use this self-hosted backend in your Convex projects:

1. **Install Convex CLI:**
   ```bash
   npm install -g convex
   ```

2. **Initialize project:**
   ```bash
   npx convex dev --url http://localhost:3210 --admin-key "your-admin-key"
   ```

3. **Configure environment:**
   ```bash
   # In your project's .env.local
   CONVEX_SELF_HOSTED_URL=http://localhost:3210
   CONVEX_SELF_HOSTED_ADMIN_KEY=your-admin-key
   ```

---

**Status**: ✅ Setup completed on Aug 13, 2025
**Last Updated**: Aug 13, 2025