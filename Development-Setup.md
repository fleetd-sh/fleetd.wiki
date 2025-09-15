# fleetd Development Guide

## Overview

fleetd is a multi-language project with Go backend and TypeScript/React frontend, all managed through a single Justfile for consistency.

## Tech Stack

- **Backend**: Go, Connect RPC, SQLite/PostgreSQL
- **Frontend**: Next.js 15, React 19, TypeScript, Bun
- **Protocol**: Protocol Buffers with buf
- **Build Tool**: Just (command runner)

## Quick Start

### Prerequisites

```bash
# Install required tools
brew install go just buf
curl -fsSL https://bun.sh/install | bash

# Verify installation
just check-tools
```

### Development Setup

```bash
# Clone the repository
git clone https://github.com/fleetd/fleetd.git
cd fleetd

# Install all dependencies
just install

# Start development servers (backend + frontend)
just dev

# Or use the alias
just d
```

This starts:
- Backend API server on http://localhost:8080
- Frontend dev server on http://localhost:3000

## Common Commands

### Development

| Command | Description | Alias |
|---------|-------------|-------|
| `just dev` | Start both backend and frontend | `just d` |
| `just server-dev` | Start only backend server | - |
| `just web-dev` | Start only frontend | - |
| `just server-watch` | Backend with auto-reload | - |

### Building

| Command | Description | Alias |
|---------|-------------|-------|
| `just build-all` | Build everything | - |
| `just build fleetd` | Build specific Go binary | `just b fleetd` |
| `just build-web` | Build frontend for production | - |
| `just proto` | Generate code from protos | - |

### Testing

| Command | Description | Alias |
|---------|-------------|-------|
| `just test-all` | Run all tests | `just t` |
| `just test-go` | Run Go tests only | - |
| `just test-web` | Run web tests only | - |
| `just test-web-types` | TypeScript type checking | - |

### Code Quality

| Command | Description | Alias |
|---------|-------------|-------|
| `just format-all` | Format all code | `just f` |
| `just lint-all` | Lint all code | `just l` |
| `just pre-commit` | Run all checks | - |

### Utilities

| Command | Description |
|---------|-------------|
| `just clean` | Remove all build artifacts |
| `just stats` | Show project statistics |
| `just todos` | Find TODO comments |
| `just update-deps` | Update all dependencies |
| `just audit` | Security audit |

## Project Structure

```
fleetd/
├── cmd/                 # Go application entrypoints
│   ├── fleetd/         # Device agent
│   ├── fleet/          # Unified CLI tool
│   └── fleets/         # Management server
├── internal/           # Go internal packages
├── proto/              # Protocol buffer definitions
│   ├── internal/       # Internal APIs (device ↔ server)
│   └── public/v1/      # Public APIs (frontend ↔ server)
├── gen/                # Generated Go code
├── web/                # Next.js frontend
│   ├── app/           # App router pages
│   ├── components/    # React components
│   ├── lib/           # Utilities and API client
│   │   └── api/gen/   # Generated TypeScript code
│   └── env.ts         # Typed environment variables
├── test/              # Test files
├── docs/              # Documentation
├── Justfile           # Build commands
└── buf.gen.yaml       # Code generation config
```

## Development Workflow

### 1. Making API Changes

```bash
# Edit proto files
vim proto/public/v1/fleet.proto

# Generate code
just proto

# Format and lint protos
just proto-format
just proto-lint

# Check for breaking changes
just proto-breaking
```

### 2. Backend Development

```bash
# Run with auto-reload
just server-watch

# Run tests
just test-go

# Run specific test
just test-go-run TestDeviceService

# Check coverage
just test-go-coverage
```

### 3. Frontend Development

```bash
# Start dev server
just web-dev

# Type checking
just test-web-types

# Build for production
just build-web

# Bundle analysis
just web-analyze
```

### 4. Full Stack Development

```bash
# Start everything
just dev

# In another terminal, watch for changes
just watch-test

# Before committing
just pre-commit
```

## Environment Variables

### Backend (.envrc or .env)

```bash
# Database
DATABASE_URL=postgresql://user:pass@localhost/fleetd

# Server
PORT=8080
SECRET_KEY=your-secret-key

# Features
ENABLE_MDNS=true
```

### Frontend (web/.env.local)

```bash
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:8080
BACKEND_URL=http://localhost:8080

# Features
NEXT_PUBLIC_DEPLOYMENT_MODE=oss
NEXT_PUBLIC_ENABLE_ANALYTICS=false
```

All environment variables are typed using t3-env in `web/env.ts`.

## Docker Development

```bash
# Build images
just docker-build
just docker-build-web

# Run with docker-compose
just docker-up

# View logs
just docker-logs

# Stop services
just docker-down
```

## Database Management

```bash
# Run migrations
just db-migrate

# Create new migration
just db-migration add_user_table

# Rollback last migration
just db-rollback

# Reset database
just db-reset
```

## Debugging

### Backend Debugging

1. Use VSCode with Go extension
2. Set breakpoints in code
3. Run with debugger:
   ```json
   {
     "type": "go",
     "request": "launch",
     "name": "Debug Server",
     "program": "${workspaceFolder}/cmd/fleets/main.go",
     "args": ["server"]
   }
   ```

### Frontend Debugging

1. Use browser DevTools
2. Add `debugger` statements
3. Use React DevTools extension
4. Enable source maps in Next.js

## Testing Strategy

### Unit Tests
- Go: Standard library testing
- TypeScript: Vitest (when configured)

### Integration Tests
```bash
just test-go-integration
```

### E2E Tests
```bash
# Requires Playwright setup
cd web && bun test:e2e
```

## Performance Profiling

### Backend Profiling
```go
import _ "net/http/pprof"

// Access at http://localhost:8080/debug/pprof/
```

### Frontend Profiling
- Use React DevTools Profiler
- Chrome DevTools Performance tab
- Bundle analyzer: `just web-analyze`

## Deployment

### Production Build
```bash
# Build everything
just build-all

# Run tests
just test-all

# Deploy
just deploy production
```

### Release Process
```bash
# Create and push release tag
just release 1.0.0
```

## Troubleshooting

### Common Issues

1. **Port already in use**
   ```bash
   lsof -i :8080
   kill -9 <PID>
   ```

2. **Proto generation fails**
   ```bash
   buf mod update
   just proto
   ```

3. **Node modules issues**
   ```bash
   cd web
   rm -rf node_modules bun.lockb
   bun install
   ```

4. **Database connection issues**
   ```bash
   just db-reset
   just db-migrate
   ```

## Contributing

1. Fork the repository
2. Create feature branch
3. Make changes
4. Run `just pre-commit`
5. Submit pull request

## Additional Resources

- [API Architecture](./API_ARCHITECTURE.md)
- [Authentication Guide](./AUTHENTICATION.md)
- [Fleet Management](./FLEET_MANAGEMENT.md)
- [Proto Style Guide](https://buf.build/docs/best-practices/style-guide)
- [Go Best Practices](https://go.dev/doc/effective_go)
- [Next.js Documentation](https://nextjs.org/docs)