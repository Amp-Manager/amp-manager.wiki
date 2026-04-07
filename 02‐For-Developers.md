# AMP Manager for Developers

This guide is for developers who want to understand, extend, or contribute to AMP Manager.

---

## Quick Start

```bash
# Clone and setup
git clone https://github.com/Amp-Manager/amp-manager.git
cd amp-manager
npm install

# Development (Vite dev server on port 3000)
npm run dev

# Run full Neutralino desktop app
npm run dev:app

# Build React UI
npm run build

# Build Windows executable
npm run build:app
```

---

### TypeScript Types

AMP Manager uses `@neutralinojs/lib` npm package but also provides custom type definitions:

| File | Purpose |
|------|---------|
| `node_modules/@neutralinojs/lib/` | Used by `neu build` (no import needed) |
| `src/types/neutralino.d.ts` | Custom types for `window.Neutralino` |
| `src/types/amp.d.ts` | Custom types for `window.AMP` API |

**No need to import** `@neutralinojs/lib` in your code - it's automatically embedded by the CLI during `neu build`.

The custom types provide IDE autocomplete for:
- `window.AMP` (your backend bridge)
- `window.Neutralino` (Neutralino APIs)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     AMP MANAGER STACK                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────┐    ┌─────────────┐     ┌─────────────┐    │
│   │   React     │    │  Neutralino │     │   Windows   │    │
│   │   Frontend  │◄──►│     JS       │◄──►│   Batch     │    │
│   │   (Vite)    │    │   Runtime    │    │  (amp-tasks)│    │
│   └─────────────┘    └─────────────┘     └─────────────┘    │
│        │                   │                   │            │
│        ▼                   ▼                   ▼            │
│   IndexedDB ◄───────── window.AMP ◄───────────► OS          │
│   (idb)            (Native Bridge)           (Hosts, SSL)   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Key Files

| File | Purpose |
|------|---------|
| `src/services/AMPBridge.ts` | Central hub for all backend calls |
| `src/lib/db.ts` | IndexedDB schema and operations |
| `resources/js/main.js` | Frontend bridge, validates tasks |
| `src/types/neutralino.d.ts` | TypeScript types for Neutralino API |
| `src/types/amp.d.ts` | TypeScript types for AMP API |
| `amp-tasks.bat` | Windows batch backend commands |
| `neutralino.config.json` | Neutralino settings + API allowlist |

---

## Key Concepts

### 1. Sync Flow (Every Login)

AMP runs a sync on every login to ensure consistency:

```mermaid
sequenceDiagram
    participant U as User
    participant R as React
    participant A as AMPBridge
    participant B as amp-tasks.bat
    participant D as Docker

    U->>R: Login
    R->>A: performSync()
    A->>B: envCheck()
    B->>D: Check containers
    D-->>B: Status
    B-->>A: project_root
    A->>B: listDomains(), scanDomains()
    B-->>A: domains[]
    A->>R: Save to IndexedDB
```

**Why sync runs every login:** See [security-design.md](../security-design.md)

### 2. IndexedDB + Encryption

All user data is stored in IndexedDB with encryption:

```typescript
// User content (encrypted)
- sites
- notes (optional encryption)
- credentials (always encrypted)
- workflows

// System data (plain)
- settings
- domain_status
- activity_logs
- config_backups
```

**Encryption flow:**
```
Password → PBKDF2 → AES Key → Encrypt → IndexedDB
```

### 3. Service Layer Pattern

AMP uses a hybrid architecture:

| Layer | Pattern | Example |
|-------|---------|---------|
| Services | OOP (class + singleton) | `DatabaseService` |
| Hooks | React hooks | `useProjectSync` |
| State | Zustand | `useDockerSettings` |

See [CONTRIBUTING.md](../CONTRIBUTING.md) for full patterns.

---

## Common Development Tasks

### Adding a New Backend Command

**1. Add to amp-tasks.bat:**
```batch
:myCommand
echo %~1
exit /b 0
```

**2. Whitelist in public/js/main.js:**
```javascript
const AMP_TASKS = {
  // ...
  'myCommand': true,
};
```

**3. Add to AMPBridge.ts:**
```typescript
public myCommand(param: string) {
  return this.call<AmpResponse>('myCommand', param);
}
```

**4. Add to nativeAllowList (if needed):**
In `neutralino.config.json`, add required APIs.

### Adding a New Page

**1. Create the component:**
```typescript
// src/pages/MyNewPage.tsx
export function MyNewPage() {
  return <div>My New Page</div>;
}
```

**2. Add the route:**
```typescript
// src/App.tsx
import { MyNewPage } from './pages/MyNewPage';

<Route path="/my-new-page" element={<MyNewPage />} />
```

### Using Services in Components

```typescript
import { ampBridge } from '@/services/AMPBridge';
import { databaseService } from '@/services/DatabaseService';

function MyComponent() {
  const handleClick = async () => {
    const result = await ampBridge.listDomains();
    // or
    const databases = await databaseService.listDatabases();
  };
}
```

---

## Debugging Tips

### Browser Console

- Open DevTools (F12)
- Check Console for errors
- Filter by "AMP" or your feature

### Backend Logs

```bash
# Check amp-tasks output
# In App Terminal, run commands directly
```

### Docker Logs

```bash
# View container logs
docker logs angie_amp
docker logs db_amp
```

---

## Testing Checklist

Before submitting a PR:

- [ ] `npm run lint` passes
- [ ] `npm run build` succeeds
- [ ] New feature works in browser (`npm run dev`)
- [ ] New feature works in desktop app
- [ ] Error states handled gracefully
- [ ] No console.log statements

---

## File Organization

```
src/
├── components/       # Reusable UI components
│   ├── layout/       # Layout (Sidebar, Layout)
│   ├── domains/      # Domain-related components
│   ├── databases/    # Database components
│   ├── settings/     # Settings panels
│   ├── workflow/     # Workflow editor
│   └── notes/        # Notes components
├── pages/            # Route pages
├── services/         # Business logic (AMPBridge, DatabaseService)
├── context/          # React contexts (Auth, Sync)
├── hooks/            # Custom hooks (useProjectSync)
├── stores/           # Zustand stores
├── lib/              # Utilities (db, crypto)
└── types/            # TypeScript definitions
```

---

## What's Next?

| Goal | Link |
|------|------|
| Full architecture | [architecture/README.md](../architecture/README.md) |
| State management | [architecture/state-management.md](../architecture/state-management.md) |
| Troubleshooting | [troubleshooting.md](../troubleshooting.md) |
| Workflows | [workflows.md](../workflows.md) |
| API Reference | [api-reference.md](../api-reference.md) |
