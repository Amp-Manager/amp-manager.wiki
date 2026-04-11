# Architecture Overview

Two things you need to understand:

1. **How the UI talks to your system** (commands)
2. **How Docker accesses your files** (data)

---

## 1. Command Flow (UI Ã¢â â System)

```mermaid
flowchart LR
    subgraph UI["AMP Manager App"]
        A[React Component]
        B[AMPBridge.ts]
        C[main.js]
    end
    
    subgraph Native["NeutralinoJS"]
        D[Native APIs]
    end
    
    subgraph System["Windows"]
        E[amp-tasks.bat]
        F[Docker/Hosts/SSL]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

**Simple explanation:**

| Step | What Happens |
|------|-------------|
| 1. You click a button | React component calls `ampBridge.someAction()` |
| 2. AMPBridge sends it | Calls `window.AMP.someAction()` in main.js |
| 3. main.js validates | Checks if the task is in the whitelist |
| 4. Neutralino runs it | Executes `amp-tasks.bat some_action` |
| 5. Batch does the work | Modifies hosts, SSL, Docker, files |
| 6. Returns JSON | `{ "status": "ok", ... }` |

---

## 2. Data Flow (Docker Ã¢â â Your Files)

```mermaid
flowchart TB
    subgraph Host["Your Windows PC"]
        A[amp-manager/]
        A --> B[config/]
        A --> C[www/]
        A --> D[data/]
    end
    
    subgraph Docker["Docker Containers"]
        E[Angie<br/>web server]
        F[PHP<br/>runtime]
        G[MariaDB<br/>database]
    end
    
    B --> E
    B --> F
    B --> G
    C --> E
    C --> F
    D --> G
```

**Bind mounts** connect containers to your folders:

| Folder | Container | What's Inside |
|--------|-----------|---------------|
| `config/` | Angie, PHP, MariaDB | angie.conf, php.ini, db-init scripts |
| `www/` | Angie, PHP | Your website code (editable in IDE) |
| `data/` | MariaDB | Database files (persists between runs) |

---

## Why This Matters

- **Your code is in `www/`** Ã¢â¬â edit in VS Code, changes appear in PHP container
- **Your configs are in `config/`** Ã¢â¬â modify angie.conf, Angie reloads
- **Your data is in `data/`** Ã¢â¬â database survives container restarts

---

## Quick Reference

```
amp-manager/
Ã¢âÅÃ¢ââ¬Ã¢ââ¬ amp-tasks.bat      # Handles UI commands
Ã¢âÅÃ¢ââ¬Ã¢ââ¬ docker-compose.yml # Defines containers
Ã¢âÅÃ¢ââ¬Ã¢ââ¬ config/            # Shared with containers
Ã¢ââ   Ã¢âÅÃ¢ââ¬Ã¢ââ¬ angie-sites/   # Per-domain configs
Ã¢ââ   Ã¢âÅÃ¢ââ¬Ã¢ââ¬ certs/         # SSL certificates
Ã¢ââ   Ã¢ââÃ¢ââ¬Ã¢ââ¬ mkcert.exe     # SSL generator
Ã¢âÅÃ¢ââ¬Ã¢ââ¬ www/               # Your websites (edit here!)
Ã¢ââ   Ã¢ââÃ¢ââ¬Ã¢ââ¬ example.local/
Ã¢ââÃ¢ââ¬Ã¢ââ¬ data/              # Database files
```

---

## Related Docs

- [amp-tasks-reference](../amp-tasks-reference.md) Ã¢â¬â All available commands
- [Workflows & Deployment](../workflows.md) Ã¢â¬â SSH, SFTP, deployment
