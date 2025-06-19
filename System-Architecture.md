# System Architecture

## Overview

GitHub RunnerHub implements a sophisticated per-repository auto-scaling system with dedicated and dynamic runners.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                         GitHub                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Repo 1    │  │   Repo 2    │  │   Repo 3    │  ...    │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
└─────────┼────────────────┼────────────────┼────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────┐
│              GitHub RunnerHub (192.168.1.16)                │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │             Backend Service (Port 8300)              │   │
│  │                                                     │   │
│  │  ┌────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │   Server   │  │   Runner    │  │ Per-Repo    │ │   │
│  │  │    API     │  │  Manager    │  │  Scaler     │ │   │
│  │  └────────────┘  └─────────────┘  └─────────────┘ │   │
│  │                                                     │   │
│  │  ┌────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │ WebSocket  │  │   Health    │  │   Metrics   │ │   │
│  │  │  Server    │  │  Monitor    │  │ Collector   │ │   │
│  │  └────────────┘  └─────────────┘  └─────────────┘ │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │           Frontend Dashboard (Port 8080)            │   │
│  │                                                     │   │
│  │  ┌────────────┐  ┌─────────────┐  ┌─────────────┐ │   │
│  │  │   React    │  │  WebSocket  │  │    Vite     │ │   │
│  │  │    App     │  │   Client    │  │   Server    │ │   │
│  │  └────────────┘  └─────────────┘  └─────────────┘ │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Docker Runner Containers               │   │
│  │                                                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐│   │
│  │  │ Dedicated   │  │ Dedicated   │  │  Dynamic    ││   │
│  │  │  Runner 1   │  │  Runner 2   │  │  Runner 1   ││   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘│   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Components

### Backend Service

#### Server (server.js)
- Express.js REST API server
- WebSocket server for real-time updates
- CORS configuration for cross-origin requests
- Rate limiting and security middleware

#### Runner Manager (runner-manager.js)
- Creates and manages Docker containers
- Handles runner registration with GitHub
- Manages runner lifecycle (create, start, stop, remove)
- Implements retry logic for resilience

#### Per-Repository Scaler (per-repo-scaler.js)
- Monitors each repository independently
- Spawns dynamic runners when all runners busy
- Cleans up idle dynamic runners after 5 minutes
- Implements scaling rules per repository

### Frontend Dashboard

#### React Application
- Real-time runner status display
- Repository grouping and filtering
- Responsive grid layout
- Dark/light theme support

#### WebSocket Client
- Maintains persistent connection to backend
- Receives real-time updates for:
  - Runner status changes
  - Workflow activity
  - System metrics

### Docker Infrastructure

#### Dedicated Runners
- One per repository
- Always running
- Named: `runnerhub-dedicated-{repo-name}`
- Handles baseline workflow load

#### Dynamic Runners
- Spawned on demand (0-3 per repo)
- Named: `runnerhub-dynamic-{repo-name}-{timestamp}`
- Auto-terminate after 5 minutes idle
- Handle overflow during busy periods

## Data Flow

1. **GitHub Webhook** → Backend receives workflow events
2. **Scaler Logic** → Evaluates need for dynamic runners
3. **Runner Manager** → Creates/removes Docker containers
4. **Docker API** → Manages container lifecycle
5. **GitHub API** → Registers/unregisters runners
6. **WebSocket** → Broadcasts updates to dashboard
7. **Frontend** → Updates UI in real-time

## Security Model

### Network Isolation
- Each runner in separate Docker container
- No inter-runner communication
- Read-only bind mounts where possible

### Authentication
- GitHub PAT for API access
- No authentication on public endpoints
- Rate limiting on all endpoints

### Secrets Management
- Environment variables for sensitive data
- No secrets in Docker images
- Rotate PATs regularly

## Scaling Algorithm

```javascript
for (const repo of repositories) {
  const runners = getRunners(repo);
  const busyCount = runners.filter(r => r.busy).length;
  
  if (busyCount === runners.length && runners.length < 4) {
    // All runners busy, spawn dynamic
    spawnDynamicRunner(repo);
  }
  
  // Cleanup idle dynamic runners
  const idleRunners = runners.filter(r => 
    r.type === 'dynamic' && 
    !r.busy && 
    (Date.now() - r.lastActive) > 5 * 60 * 1000
  );
  
  for (const runner of idleRunners) {
    removeRunner(runner);
  }
}
```

## Performance Considerations

- Backend polls GitHub API every 30 seconds
- WebSocket updates throttled to 1/second
- Docker container creation ~10-15 seconds
- Runner registration ~5-10 seconds
- Total scale-up time: ~20-30 seconds

## Monitoring

- Health endpoint: `/health`
- Metrics endpoint: `/api/metrics`
- Container logs: `docker logs {container}`
- System logs: `docker-compose logs`