Welcome to the AMP Manager wiki!

# AMP Manager Documentation

## What is AMP Manager Desktop?

Desktop application for managing local development environments on Windows.

Built with React + Neutralino.js, AMP Desktop provides a unified interface for:
- Local domain management with automatic SSL certificates
- Docker container monitoring and control
- Encrypted credentials and notes storage
- Visual workflow automation
- Tunnel services (tuns.sh/pico.sh) integration

## Quick Start

### Prerequisites

- Windows 10/11
- Docker Desktop installed and running
- Node.js 18+

### Development

```bash
# Install dependencies
npm install

# Start development server (port 3000)
npm run dev
```

### Production Build

```bash
# Build for Neutralino
npm run build

# Output goes to resources/ directory
# Run amp-portable.exe to launch
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS, DaisyUI |
| **Backend** | Neutralino.js 6.5, Windows Batch (amp-tasks.bat) |
| **Storage** | IndexedDB (via idb), Web Crypto for encryption |
| **Containers** | Docker Compose (Angie/nginx, MariaDB, PHP) |

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture Overview](./architecture/README.md) | How AMP works under the hood |
| [State Management](./architecture/state-management.md) | IndexedDB and Zustand patterns |

## Key Features

- **Domain Management** - Create local domains with automatic SSL via mkcert
- **Docker Control** - Monitor and manage Angie, MariaDB, PHP containers
- **Encrypted Storage** - Secure credentials and sensitive notes
- **Workflow Automation** - Visual node-based workflow editor
- **Tunnel Services** - Expose local sites via tuns.sh

## Project Structure

```
amp-manager/
├── src/                  # React frontend
│   ├── components/       # UI components
│   ├── pages/            # Route pages
│   ├── services/         # Business logic (AMPBridge)
│   ├── context/          # React contexts
│   ├── stores/           # Zustand state stores
│   └── lib/              # Utilities (db, crypto)
├── neutralino-ref.js     # Backend bridge reference (main.js)
├── amp-tasks.bat         # Windows batch backend
├── www/                  # Static sites for local domains
└── resources/            # Production build output
```

## License

See [LICENSE](../LICENSE) for details.

## Wiki Plan

```
wiki/
├── AMP-Manager.md                    # Wiki home
├── getting-started/
│   ├── installation.md
│   ├── first-stack.md
│   └── ui-tour.md
├── core-concepts/
│   ├── how-it-works.md
│   ├── docker-integration.md
│   ├── tunneling.md
│   └── ssl-certificates.md
├── guides/
│   ├── create-domain.md
│   ├── share-tunnel.md
│   ├── manage-databases.md
│   └── custom-paths.md
├── troubleshooting/
│   ├── common-issues.md
│   ├── windows-permissions.md
│   └── docker-errors.md
├── reference/
│   ├── keyboard-shortcuts.md
│   ├── file-structure.md
│   └── api-endpoints.md
└── contributing/
    ├── development-setup.md
    └── style-guide.md
```