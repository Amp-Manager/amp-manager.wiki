# State Management

## Overview

AMP Desktop uses two storage systems:

| System | Purpose | Persists? |
|--------|---------|-----------|
| **IndexedDB** | User data, encrypted content, complex queries | Yes |
| **Zustand** | UI state, real-time data, simple preferences | In-memory* |

*Zustand can persist to localStorage if needed

---

## IndexedDB - Persistent User Data

### What It Stores

| Category | Stores | Example |
|----------|--------|---------|
| User Content | sites, notes, credentials, workflows | Your websites, encrypted notes |
| Organization | tags, tasks | Categorization, to-do items |
| System | metrics, domain_status, activity_logs | Docker stats, domain health |
| Config | settings, config_backups | App preferences, file backups |

### Database Details

- **Name**: `AmpManagerDB_{username}` (one per user)
- **Library**: `idb` (promise-based wrapper)
- **Schema**: `src/lib/db.ts`

### Accessing the Database

```typescript
// From any component using auth
const { db } = useAuth();

// Read
const site = await db.get('sites', siteId);

// Write
await db.put('sites', { id: 'mysite.local', ... });

// Delete
await db.delete('sites', siteId);
```

**File**: `src/lib/db.ts` - Full schema definition

---

## Zustand - UI State

### What It Manages

| Store | Purpose | File |
|-------|---------|------|
| Docker Metrics | Real-time container stats | `src/stores/dockerMetricsStore.ts` |
| Docker Settings | Polling preferences | `src/stores/dockerSettings.ts` |
| Dashboard Settings | Dashboard preferences | `src/stores/dashboardSettings.ts` |

### Accessing a Store

```typescript
// Import the hook
import { useDockerMetricsStore } from '@/stores/dockerMetricsStore';

// In component
const { stats, loading, fetchMetrics } = useDockerMetricsStore();
```

---

## When to Use Which

```
Is the data...
├── Created by the user? -> IndexedDB
├── Needs encryption? -> IndexedDB
├── Needs complex queries? -> IndexedDB
├── Real-time / changes frequently? -> Zustand
├── UI-only state (loading, toggles)? -> Zustand
└── Simple preferences? -> Zustand (persisted)
```

| Use Case | Storage | Why |
|----------|---------|-----|
| Notes, credentials | IndexedDB | User data, encrypted |
| Docker metrics | Zustand | Real-time, transient |
| Tag list | IndexedDB | Persistent, queried |
| Modal open/closed | Zustand | UI state |
| Polling interval | Zustand | Simple preference |

---

## Encryption Overview

Sensitive data (credentials, notes) is encrypted before storage:

```
Password + Salt -> AES Key (in memory) -> Encrypt/Decrypt
```

**Key files**:
- `src/lib/crypto.ts` - Encryption utilities
- `src/context/AuthContext.tsx` - Key derivation

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `src/lib/db.ts` | Database schema and initialization |
| `src/context/AuthContext.tsx` | Database lifecycle (open/close) |
| `src/stores/*.ts` | Zustand state stores |

---

## Common Patterns

### Saving Encrypted Data

```typescript
const { db, encryptionKey } = useAuth();
const { iv, ciphertext } = await encryptData(encryptionKey, plainText);

await db.put('credentials', {
  id: 'my-api-key',
  secret: ciphertext,
  iv: iv,
  // ...
});
```

### Reading Data with Index

```typescript
const { db } = useAuth();

// Get all notes for a site
const notes = await db.getAllFromIndex('notes', 'by-site', siteId);
```
