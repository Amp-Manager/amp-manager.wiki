# AMP Manager Documentation

## What is AMP Manager?

AMP Manager is a desktop application for managing local development environments on Windows.

Built with React + Neutralino.js, AMP Manager provides a unified interface for:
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

### Building the Executable

The production build requires UAC elevation. See [Contributing Guide](./CONTRIBUTING.md#building-the-application) for complete build steps including the `post-build.bat` process.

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
| [Getting Started - Students](./getting-started/for-students.md) | Step-by-step for beginners |
| [Getting Started - Developers](./getting-started/for-developers.md) | Quick start for devs |
| [How To](./how-to.md) | Common workflows and feature guides |
| [API Reference](./api-reference.md) | Complete AMPBridge API |
| [Component Guide](./component-guide.md) | How to create pages/components |
| [Troubleshooting Guide](./troubleshooting-guide.md) | Visual decision trees |
| [Glossary](./glossary.md) | Terms explained |
| [User Interface](./user-interface.md) | UI tech stack and patterns |
| [Architecture Overview](./architecture/README.md) | How AMP works under the hood |
| [State Management](./architecture/state-management.md) | IndexedDB and Zustand patterns |
| [Workflows & Deployment](./workflows.md) | SSH keys, SFTP, deployment guides |
| [Troubleshooting](./troubleshooting.md) | Common issues and solutions |
| [Contributing](./CONTRIBUTING.md) | Developer guide |
| [Security & Safety Design](./security-design.md) | Why sync runs every login, defense-in-depth |

---

## Security Model

AMP Manager implements defense-in-depth with multiple security layers:

```mermaid
flowchart TD
    A[User Launches AMP] --> B[UAC Prompt]
    B --> C[App Runs as Admin]
    C --> D[NeutralinoJS Runtime]
    D --> E[Frontend JS]
    
    E --> F{nativeAllowList}
    F -->|Allowed| G[Execute Native API]
    F -->|Blocked| H[Security Error]
    
    E --> I{AMP_TASKS}
    I -->|Whitelisted| J[amp-tasks.bat]
    I -->|Not Allowed| K[Task Error]
    
    J --> L[Protected Operations]
    L --> M[Hosts File]
    L --> N[SSL Certificates]
    L --> O[Docker Control]
```

| Layer | Protection | Location |
|-------|-----------|----------|
| **UAC** | OS-level admin elevation | Windows system |
| **nativeAllowList** | Blocks unauthorized Native API calls | `neutralino.config.json` |
| **AMP_TASKS whitelist** | Only approved commands executable | `public/js/main.js` |
| **Batch dispatcher** | Controlled command routing | `amp-tasks.bat` |

### Why This Matters

AMP Manager runs with elevated privileges (admin). If JavaScript is compromised (XSS), the allowlist prevents the attacker from calling unauthorized Neutralino APIs. The AMP_TASKS whitelist prevents arbitrary command execution.

See [API Reference](../05-API-Reference) for the explicit allowlist.

---

## Architecture Flow

```mermaid
sequenceDiagram
    participant U as User
    participant R as React UI
    participant N as NeutralinoJS
    participant M as main.js
    participant B as amp-tasks.bat
    participant D as Docker/Windows

    U->>R: Click Action
    R->>N: Neutralino.os.execCommand()
    N->>M: Validate task (AMP_TASKS)
    M->>B: Execute task
    B->>D: System operation
    D-->>B: Result
    B-->>M: JSON output
    M-->>N: Response
    N-->>R: Promise resolved
    R-->>U: UI Update
```

---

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
├── amp-tasks.bat         # Windows batch backend
├── www/                  # Static sites for local domains
└── resources/            # Production build output
```

## License

See [LICENSE](../LICENSE) for details.
