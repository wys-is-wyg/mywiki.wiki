# TALL Stack Docker - File Structure Guide

## Complete Directory Structure

```
tallkiwi/                    # Your project root directory
│
├── Dockerfile                      # Place in root
├── docker-compose.yml              # Place in root
├── .env                           # Laravel environment file (root)
├── .gitignore                     # Standard Laravel gitignore (root)
│
├── docker/                        # Create this directory
│   ├── apache/
│   │   └── 000-default.conf      # Apache virtual host config
│   └── supervisor/
│       └── supervisord.conf      # Supervisor config
│
└── [Laravel files will go here]   # app/, config/, public/, etc.
```

## Step-by-Step Setup

### 1. Create Project Directory
```bash
mkdir tallkiwi
cd tallkiwi
```

### 2. Create Docker Configuration Directories
```bash
mkdir -p docker/apache
mkdir -p docker/supervisor
```

### 3. Create Files in Root Directory

**Create: `Dockerfile`** (in project root)
**Create: `docker-compose.yml`** (in project root)

### 4. Create Configuration Files

**Create: `docker/apache/000-default.conf`**
- Full path: `tallkiwi/docker/apache/000-default.conf`

**Create: `docker/supervisor/supervisord.conf`**
- Full path: `tallkiwi/docker/supervisor/supervisord.conf`

### 5. Your Final Structure Before Laravel Installation

```
tallkiwi/
├── Dockerfile
├── docker-compose.yml
└── docker/
    ├── apache/
    │   └── 000-default.conf
    └── supervisor/
        └── supervisord.conf
```

## Installation Commands (Run in Git Bash)

```bash
# 1. Start just the database first
docker-compose up -d db

# 2. Install Laravel (this creates all Laravel files in root)
# Note: In Git Bash, use $(pwd) for current directory
docker run --rm -v "$(pwd):/app" composer create-project laravel/laravel .

# 3. Build and start all containers
docker-compose up -d --build

# 4. Install Filament
docker exec -it tall_app composer require filament/filament:"^3.0"
docker exec -it tall_app php artisan filament:install --panels

# 5. Install NPM dependencies
docker exec -it tall_app npm install
docker exec -it tall_app npm run build

# 6. Setup application
docker exec -it tall_app php artisan key:generate
docker exec -it tall_app php artisan migrate
docker exec -it tall_app php artisan filament:user
```

## After Laravel Installation, Your Structure Will Look Like:

```
tallkiwi/
├── Dockerfile
├── docker-compose.yml
├── .env
├── artisan
├── composer.json
├── package.json
├── docker/
│   ├── apache/
│   │   └── 000-default.conf
│   └── supervisor/
│       └── supervisord.conf
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
├── resources/
├── routes/
├── storage/
├── tests/
└── vendor/
```

## Important Notes

- **Root Directory**: `Dockerfile` and `docker-compose.yml` must be in the root
- **Docker Configs**: The `docker/` folder structure must match exactly for volume mounts to work
- **Permissions**: After Laravel installation, you may need to fix permissions:
  ```bash
  docker exec -it tall_app chown -R www-data:www-data /var/www/html/storage
  docker exec -it tall_app chown -R www-data:www-data /var/www/html/bootstrap/cache
  ```

## Quick Start Script for Git Bash

Save this as `setup.sh` in your project root and run it in Git Bash:

```bash
#!/bin/bash

# Create directories
mkdir -p docker/apache docker/supervisor

# Start database
docker-compose up -d db

# Install Laravel
docker run --rm -v "$(pwd):/app" composer create-project laravel/laravel .

# Build containers
docker-compose up -d --build

# Install Filament
docker exec -it tall_app composer require filament/filament:"^3.0"
docker exec -it tall_app php artisan filament:install --panels

# Build assets
docker exec -it tall_app npm install
docker exec -it tall_app npm run build

# Setup app
docker exec -it tall_app php artisan key:generate
docker exec -it tall_app php artisan migrate
docker exec -it tall_app php artisan filament:user

echo "Setup complete! Visit http://tallcms.test"
```

Make it executable and run:
```bash
chmod +x setup.sh
./setup.sh
```