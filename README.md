# Workflow Templates - Quarkus Native

[![Quarkus](https://img.shields.io/badge/-Quarkus-4695EB?logo=quarkus&logoColor=white)](https://quarkus.io)
[![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![GraalVM](https://img.shields.io/badge/-GraalVM_native-F29111?logo=oracle&logoColor=white)](https://www.graalvm.org)

Central repository of reusable GitHub Actions templates to build and deploy native Quarkus applications.

🇪🇸 [Leer en español](./README.es.md)

## 📦 Contents

### 🔧 Main workflows
- **`.github/workflows/smart-pipeline.yml`** - Smart dynamic pipeline
- **`.github/workflows/build.yml`** - Native image build
- **`.github/workflows/push.yml`** - Push to a registry (GHCR/Docker Hub)
- **`.github/workflows/deploy.yml`** - Deploy to your server
- **`.github/workflows/test.yml`** - Unit and integration tests
- **`.github/workflows/quality-check.yml`** - Code quality analysis
- **`.github/workflows/security-scan.yml`** - Security scan

### 📁 Examples and guides
- **`examples/microservice-workflow.yml`** - Ready-to-copy workflow
- **`examples/migration-guide.md`** - Step-by-step migration guide
- **`examples/README.md`** - Examples documentation

### 🛠️ Utility scripts
- **`scripts/deploy.sh`** - Deployment script
- **`scripts/healthcheck.sh`** - Health check
- **`scripts/status.sh`** - Show app status
- **`scripts/validate-setup.sh`** - Validate configuration

## 🚀 Smart dynamic workflow

### One file that adapts automatically

- **PULL REQUEST** → Fast tests (3-5 min)
- **MAIN** → Production deploy (5-8 min)
- **DEVELOP/FEATURE** → Full pipeline (15-20 min)

### 🧠 Automatic detection
- Detects the branch and event automatically
- Runs only what each environment needs
- Uses development or production secrets accordingly
- Smart fallback if you do not have separate environments

## 📁 Using it in your project

### 🔄 If you already have a workflow
👉 **See `examples/migration-guide.md`** for a step-by-step migration

### 🆕 If it is a new project
👉 **Copy `examples/microservice-workflow.yml`** into your project

### ⚡ Quick start

1. **Copy** `examples/microservice-workflow.yml`
2. **Paste it** as `.github/workflows/ci-cd.yml` in your microservice
3. **Configure** the required secrets
4. **Push** and you are done

**Full example:** `examples/microservice-workflow.yml`

## 🎯 Automatic behavior

| Event | Branch | Pipeline | Time | Actions |
|--------|------|----------|--------|----------|
| **Pull Request** | any | Basic tests | 3-5 min | Unit tests only |
| **Push** | `main` | Production | 5-8 min | Build → Push → Deploy |
| **Push** | `develop`, `feature/*` | Development | 15-20 min | Tests → Quality → Security → Build → Deploy |

## 🔒 Security

- ✅ **Protected secrets** - Never exposed as outputs
- ✅ **Smart fallback** - Uses production secrets when development ones are missing
- ✅ **Automatic detection** - Identifies which secrets are available

## 📋 Secrets required in your project

### Required secrets (minimum to work)
| Secret | Description | Example |
|--------|------------|---------|
| `SSH_HOST` | Production server IP or domain | `192.168.1.100` |
| `SSH_USER` | Production SSH user | `ubuntu` |
| `SSH_PRIVATE_KEY` | SSH private key | `-----BEGIN...` |
| `DEPLOY_PATH` | Path on the production server | `/opt/apps/my-app` |

### Optional secrets for separate environments
| Secret | Description | Example |
|--------|------------|---------|
| `DEV_SSH_HOST` | Development server | `192.168.1.101` |
| `DEV_SSH_USER` | Development SSH user | `ubuntu` |
| `DEV_SSH_PRIVATE_KEY` | Development SSH key | `-----BEGIN...` |
| `DEV_DEPLOY_PATH` | Path on the development server | `/opt/apps-dev/my-app` |
| `DEV_DB_USERNAME` | Development DB user | `dev_user` |
| `DEV_DB_PASSWORD` | Development DB password | `dev_pass` |

### Secrets for GitHub Container Registry (GHCR)
**Option A: Automatic (recommended)**
- No extra secrets needed
- Uses `GITHUB_TOKEN` and `github.actor` automatically
- Works out of the box

**Option B: Personal Access Token (more control)**
| Secret | Description | Example |
|--------|------------|---------|
| `GHCR_USERNAME` | Your GitHub username | `carlosorbegoso` |
| `GHCR_PAT` | Personal Access Token with `write:packages` | `ghp_xxxx` |

### Secrets for Docker Hub (alternative)
| Secret | Description | Example |
|--------|------------|---------|
| `DOCKER_USERNAME` | Docker Hub user | `migueldocker` |
| `DOCKER_PASSWORD` | Docker Hub token | `dckr_pat_xxxx` |

### Optional secrets
| Secret | Description | Example |
|--------|------------|---------|
| `DB_USERNAME` | Database user | `app_user` |
| `DB_PASSWORD` | Database password | `secure_password` |

### Variables available in docker-compose.yml
| Variable | Description | Default |
|----------|-------------|-------------------|
| `${DOCKER_IMAGE}` | Docker image to deploy | Generated automatically |
| `${PROJECT_NAME}` | Project name | Repository name |
| `${APP_NAME}` | Application name | Same as PROJECT_NAME |
| `${DB_USERNAME}` | Database user | From the secret |
| `${DB_PASSWORD}` | Database password | From the secret |
| `${DB_JDBC_URL}` | Database connection URL | `jdbc:postgresql://localhost:5432/${PROJECT_NAME}` |

## 📝 File required in your project

### `docker-compose.yml`

Each project needs its own `docker-compose.yml` at the root:
```yaml
version: '3.8'

services:
  app:
    image: ${DOCKER_IMAGE}
    container_name: ${APP_NAME}
    ports:
      - "8080:8080"  # Change the first port as needed
    environment:
      - QUARKUS_HTTP_HOST=0.0.0.0
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

## 🔄 Execution flow

1. **Build** - Detects Maven or Gradle and builds the native image
2. **Push** - Pushes the image to the registry
3. **Deploy** - Connects to the server over SSH, copies the files and runs the deploy

## 🛠️ Using the scripts on the server
```bash
# Show the status of all apps
bash /tmp/deploy-scripts/status.sh

# Check the health of an app
bash /tmp/deploy-scripts/healthcheck.sh app1 quarkus-app1

# Restart an app manually
cd /opt/apps/quarkus-app1
docker-compose restart

# Show logs
docker-compose logs -f

# Remove stopped containers
docker container prune -f
```

## 🔐 Generating credentials

### Docker Hub token
1. Go to https://hub.docker.com/settings/security
2. Click "New Access Token"
3. Name it, for example "github-actions"
4. Copy the full token into `DOCKER_PASSWORD`

### SSH key
```bash
ssh-keygen -t ed25519 -f ~/.ssh/deploy_key -N ""
cat ~/.ssh/deploy_key      # Copy into SSH_PRIVATE_KEY
cat ~/.ssh/deploy_key.pub  # Add to ~/.ssh/authorized_keys on the server
```

## 📦 Maven and Gradle support

The workflow detects automatically:
- `pom.xml` → Maven
- `build.gradle` or `build.gradle.kts` → Gradle

## Troubleshooting

### Error: "docker-compose.yml not found"
```bash
# Copy the example file and customize it
cp docker-compose.example.yml docker-compose.yml
# Adjust ports and configuration for your app
```

### Error: "Failed to authenticate with GHCR"
1. Check that `GHCR_USERNAME` is your GitHub username
2. Create a Personal Access Token with `write:packages`
3. Store it in `GHCR_PAT`

### Error: "Could not pull the image"
1. Check that the image exists in the registry
2. Confirm the authentication secrets are configured
3. Check that the build workflow ran successfully

### Error: "SSH connection failed"
```bash
# Generate a new SSH key
ssh-keygen -t ed25519 -f ~/.ssh/deploy_key -N ""

# Copy the public key to the server
ssh-copy-id -i ~/.ssh/deploy_key.pub user@server

# Use the private key in SSH_PRIVATE_KEY
cat ~/.ssh/deploy_key
```

### Verifying a deployment
```bash
# On the server, go to the project directory
cd /opt/apps/your-project

# Show container status
docker-compose ps

# Show logs
docker-compose logs -f

# Restart if needed
docker-compose restart
```

---

If these templates save you time, a ⭐ helps other Quarkus developers find them.
