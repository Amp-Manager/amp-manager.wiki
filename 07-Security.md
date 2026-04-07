# Security & Safety Design

AMP Manager is designed for students and junior developers. This document explains why certain safety decisions were made.

---

## The Problem

When learning local development, students often:
- Modify config files to "see what happens"
- Accidentally delete or corrupt important files
- Break Docker settings while experimenting
- Lose hours of work trying to recover

AMP Manager implements multiple safety layers to prevent these issues.

---

## Sync on Every Login

Every time a user logs in, AMP Manager runs 5 validation steps:

```mermaid
flowchart TD
    A[Login] --> B[Config Integrity]
    B --> C[Env Status]
    C --> D[CA Status]
    D --> E[Scan Domains]
    E --> F[Sync to IndexedDB]
    F --> G[Dashboard Ready]
```

### Why Not Cache?

Caching would be faster, but students wouldn't notice:
- Docker stopped running
- CA certificate expired
- Domain configs broken

**For learning environments, seeing problems immediately is better than being fast.**

---

## Step-by-Step Safety Features

### Step 1: Config Integrity (Capture Factory)

**What it does:**
- Copies clean versions of essential config files
- Stores in IndexedDB (encrypted)

**Why:**
- If student breaks `angie.conf`, they can restore from factory backup
- No need to re-download or reconfigure

**Essential files captured:**
- `docker-compose.yml`
- `docker-compose.override.yml`
- `config/angie.conf`
- `config/default.local.conf`
- `config/php.ini`
- `config/db-init/01-grant-root.sql`

**Location:** `src/services/ConfigGuardService.ts`

---

### Step 2: Env Status (Docker, Folders)

**What it does:**
- Checks Docker is running
- Verifies all required folders exist
- Confirms mkcert is installed
- Validates CA root exists

**Why:**
- Prevents "why doesn't my site work?" when Docker isn't running
- Shows clear errors instead of confusing failures
- Catches missing tools before they cause issues

**Toast Messages:**
- Docker not running → "Open Docker Desktop to manage your local sites"
- CA missing → "Install CA in Settings to enable SSL"

---

### Step 3: CA Status

**What it does:**
- Validates mkcert certificate authority
- Checks certificate expiration

**Why:**
- Without valid CA, new domains won't have SSL
- Students need working SSL to test HTTPS features

**If missing:**
- Toast prompts user to install CA in Settings
- Prevents confusing SSL errors later

---

### Step 4: Scan Domains

**What it does:**
- Reads Windows hosts file for `.local` domains
- Checks AMP Manager's config folder
- Validates SSL certificates exist

**Why:**
- Syncs current system state to IndexedDB
- Shows domain health on dashboard
- Catches orphaned domains (deleted files but still in hosts)

---

### Step 5: Sync to IndexedDB

**What it does:**
- Updates all domain statuses
- Removes orphaned entries
- Stores last sync timestamp

**Why:**
- IndexedDB is the single source of truth for the UI
- Ensures dashboard shows accurate information

---

## Defense in Depth

AMP Manager implements multiple security layers:

```mermaid
flowchart TB
    subgraph OS["Operating System"]
        UAC[UAC Elevation]
    end
    
    subgraph App["AMP Manager"]
        subgraph Frontend["Frontend"]
            AL[nativeAllowList]
            TW[AMP_TASKS Whitelist]
        end
        
        subgraph Backend["Backend"]
            BAT[amp-tasks.bat]
            OP[Protected Operations]
        end
    end
    
    UAC --> AL
    AL --> TW
    TW --> BAT
    BAT --> OP
    
    OP --> H[Hosts File]
    OP --> SSL[SSL Certs]
    OP --> D[Docker Control]
    OP --> F[File System]
```

| Layer | Protection | File |
|-------|-----------|------|
| **UAC** | OS-level admin elevation | Windows |
| **nativeAllowList** | Blocks unauthorized Native API calls | `neutralino.config.json` |
| **AMP_TASKS whitelist** | Only approved commands executable | `public/js/main.js` |
| **Batch dispatcher** | Controlled command routing | `amp-tasks.bat` |

### Why This Matters

AMP runs with elevated privileges (admin rights from UAC). If JavaScript is compromised (XSS attack), the allowlists prevent the attacker from:
- Deleting arbitrary files
- Running unauthorized commands
- Accessing sensitive data

---

## Data Persistence

### IndexedDB

All user data is stored in IndexedDB:
- `AmpManagerDB_{username}` - per-user database
- Encrypted credentials using Web Crypto API
- Persists between sessions

### Where IndexedDB Lives

| Browser | Location |
|---------|----------|
| Chrome | `%LOCALAPPDATA%\Google\Chrome\User Data\Default\IndexedDB` |
| Edge | `%LOCALAPPDATA%\Microsoft\Edge\User Data\Default\IndexedDB` |
| Firefox | `%APPDATA%\Mozilla\Firefox\Profiles\*\webappsstore.sqlite` |

---

## Backup & Restore

### Built-in Backup

Located in **Settings → Backup/Restore**:
- **Export:** All IndexedDB stores → JSON file
- **Import:** JSON → merges with existing data

### Factory Restore

Located in **Docker → Config Recovery**:
- **Factory:** Original config files from Step 1
- **Snapshots:** Manual backups before destructive operations

---

## Summary

| Safety Feature | Purpose |
|---------------|---------|
| Sequential sync | Prevents race conditions |
| Factory backup | One-click restore |
| Always validates | Catches problems early |
| Defense-in-depth | Limits damage from attacks |
| Per-user DB | Data isolation |

This design prioritizes **learning safety** over **performance**, making it ideal for students and junior developers.

---

## See Also

- [Architecture Overview](./architecture/README.md)
- [amp-tasks Reference](./amp-tasks-reference.md)
- [Troubleshooting](./troubleshooting.md)
