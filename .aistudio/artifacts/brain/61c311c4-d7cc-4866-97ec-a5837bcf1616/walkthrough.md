# Security Summary

**Reviewed Files**: 15
**Issues Resolved**: 21 (7 security & hardening fixes + 11 functional bug fixes + 3 type/validation fixes)

### Issues Resolved

| Area | File | Line | What Was Happening | Impact | Status | How It Was Fixed |
|---|---|---|---|---|---|---|
| Unauthenticated API & Uploads | `server.ts` | 188 | Every `/api/*` endpoint and static photo route allowed anonymous read, write, and delete operations across all network maps and field records. | High | Fixed | Added `requireAuth` Bearer session verification on all `/api/db`, `/api/maps*`, `/api/devices*`, `/api/tasks*`, `/api/photos`, and `/uploads/*` routes with first-run admin credential claim or `FIBRAOPS_ADMIN_PASSCODE` secret support. |
| Unvalidated Photo Upload Content | `server/validation.ts` | 512 | `/api/photos` accepted arbitrary data URL payloads up to 25 MB, including active SVG documents or executable bytes disguised with image MIME labels. | High | Fixed | Restricted uploads strictly to JPEG, PNG, and WebP up to 5 MB and inspected decoded binary magic bytes before persisting files. |
| Concurrent Database Lost Updates | `server.ts` | 65 | `ensureStorage()` and `saveDatabase()` read and wrote `db.json` over a fixed temp path without mutual exclusion, causing concurrent mutations to overwrite one another. | High | Fixed | Added serialized async locking (`withDbLock`) paired with PID/UUID atomic temp-file writes and `fs.renameSync`. |
| Unsanitized KMZ/KML Import | `src/utils/kmzParser.ts` | 7 | Imported KML `<name>` and `<description>` values were not stripped of scripts, HTML markup, or unsafe URI schemes, and oversized KML files had no size guard. | High | Fixed | Added `sanitizeKmlText()`, XML `<parsererror>` checks, a 20 MB character cap, and a 5,000-placemark processing limit. |
| Unbounded Upload Storage Growth | `server.ts` | 204 | `/api/photos` accepted unlimited uploads into `data/uploads/`, risking disk exhaustion. | Medium | Fixed | Added per-IP upload rate limiting (`30/min`), a 500-file ceiling, and a 250 MB total folder quota (`getUploadsUsage()`), plus path confinement and restrictive CSP headers on `/uploads/:filename`. |
| Full Database Dump & Offline Cache | `server.ts` & `vite.config.ts` | 433 | Only an unpaginated full dump (`GET /api/db`) existed, and the service worker cached `/api/db` offline unconditionally. | Medium | Fixed | Added paginated `GET /api/maps`, `GET /api/devices`, and `GET /api/tasks` endpoints (`?page=&limit=`), removed `/api/db` from Workbox `runtimeCaching`, and clear cached data on sign-out. |
| Implicit Geolocation Trigger | `src/components/InteractiveMapView.tsx` & `src/components/TaskFormView.tsx` | 644 | Browser geolocation ran without an explicit in-app consent prompt explaining why coordinates were collected. | Medium | Fixed | Added an explicit confirmation prompt before invoking `navigator.geolocation` on the map and defaulted photo geotagging opt-in to disabled (`false`). |
| Unvalidated Request Bodies | `server/validation.ts` & `server.ts` | 117 | API handlers cast `req.body` directly without checking coordinates, enums, array sizes, or string bounds. | Medium | Fixed | Replaced unchecked casts with strict runtime schema validators (`validateCreateMap`, `validatePatchMap`, `validateCreateDevice`, `validatePatchDevice`, `validateCreateTask`, `validatePatchTask`, `validateCreateCable`). |
| Unchecked Sample SVG Parameter | `server.ts` | 399 | `/api/sample-photos/:name` could fall back to a generic template for arbitrary names instead of rejecting unknown IDs. | Low | Fixed | Switched to a strict `SAMPLE_SVGS` allowlist lookup returning HTTP `404` on unknown or traversal-like IDs. |
| Offline Task ID Collisions & Logic Bugs | `src/App.tsx`, `src/utils/offlineSync.ts`, `src/components/TaskFormView.tsx`, `src/components/InteractiveMapView.tsx`, `src/utils/csvHelpers.ts`, `src/components/MapsListView.tsx`, `src/components/DashboardView.tsx`, `src/components/TaskDetailView.tsx` | — | Offline task IDs collided with server sequence IDs; `concludedAt` defaulted to `12:00`; technician name was hardcoded; deleting a device could switch to the wrong map; focused pins didn't re-sync selection; CSV parsing broke quoted commas; KML polygon boundaries failed on XML namespaces; `lossDb` froze after editing; first map auto-expanded; dead parameter in dashboard; missing port results showed `PASS`. | Medium | Fixed | Assigned negative temporary offline IDs mapped back during outbox sync; captured real `HH:MM` timestamps; used signed-in operator name; resolved target `mapId` reliably on delete; synced `selectedDevice` with `focusedDeviceId`; implemented RFC-4180 quote-aware CSV parsing + formula sanitization; used namespace-aware `getElementsByLocalTag` for KML polygons; tracked manual `lossDb` overrides per port; started maps collapsed; removed dead prop destructuring; rendered `—` when port test result is unset. |

### Safeguards Verified

| Area | File | How It's Protected |
|---|---|---|
| Password Hashing & Secrets | `server.ts` & `.env.example` | Passwords use `crypto.scryptSync` with per-record 16-byte random salts stored in `data/auth.json` and compared via `crypto.timingSafeEqual`; optional `FIBRAOPS_ADMIN_PASSCODE` is read strictly server-side from `process.env`. |
| Session Tokens & Transport | `server.ts` & `src/contexts/AuthContext.tsx` | HMAC-SHA256 signed session tokens with 12-hour expiry and server-side revocation map (`activeSessions`); browser stores Bearer tokens solely in React memory (`AuthContext`), never in `localStorage` or `sessionStorage`. |
| Protected File Serving | `server.ts` & `src/components/ProtectedImage.tsx` | Uploaded images require a valid Bearer header, enforce `path.resolve` confinement inside `data/uploads/`, and set `Content-Security-Policy: default-src 'none'; img-src 'self'` plus `X-Content-Type-Options: nosniff`. |
| TypeScript Build Hygiene | `server.ts` | Removed `.ts` extensions from server module imports (`./src/data/seedData` and `./src/types`) and validated `tsc --noEmit` + production Vite build cleanly. |

---

## PoC Verification

### Unauthenticated Access & Protected Image Serving

#### Summary
| Field | Value |
|---|---|
| Issue Type | Missing Sign-In Enforcement on API & Uploaded Assets |
| Impact | High |
| Affected File | `server.ts:188` |
| Test Scenario | `GET /api/db`, `POST /api/devices`, `POST /api/photos`, and `GET /uploads/test.png` sent without an `Authorization: Bearer` header, plus `POST /api/auth/logout` followed by replay of the revoked token. |

#### How It Was Fixed
Added `requireAuth` middleware verifying signed HMAC-SHA256 tokens against `activeSessions` before allowing any database read/write or uploaded photo download.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Unauthenticated requests reach `requireAuth` at `server.ts:188` | No `Bearer ` prefix found; responds `401` |
| 2 | After claiming initial access via `POST /api/auth/setup`, a second `POST /api/auth/setup` hits `readStoredAuth()` at `server.ts:321` | Setup permanently locked; responds `403` |
| 3 | Valid token is revoked via `POST /api/auth/logout` (`server.ts:387`) and replayed on `GET /api/db` | `activeSessions.get(decoded.jti)` returns undefined; responds `401` |

#### Conclusion
**Fix Verified** - Protected data and photo routes reject unauthenticated or logged-out requests with HTTP `401`, and initial setup cannot be reclaimed once configured.

---

### Spoofed & Active-Content Image Uploads

#### Summary
| Field | Value |
|---|---|
| Issue Type | Unvalidated File Upload Content & Storage Exhaustion |
| Impact | High |
| Affected File | `server/validation.ts:512` & `server.ts:860` |
| Test Scenario | `POST /api/photos` with `data:image/svg+xml;base64,...` (`<svg onload=alert(1)>`), spoofed `data:image/jpeg;base64,...` containing plain text bytes, and a valid 1x1 PNG image. |

#### How It Was Fixed
Restricted data URLs to JPEG/PNG/WebP up to 5 MB, verified binary magic bytes in `validateImageDataUrl()`, and enforced upload quota/CSP protections in `server.ts`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | SVG payload enters `validateImageDataUrl()` at `server/validation.ts:518` | Regex rejects `image/svg+xml`; `/api/photos` returns `400` |
| 2 | Fake JPEG payload passes base64 decode and reaches magic-byte check at `server/validation.ts:533` | First bytes fail `FF D8 FF` check; `/api/photos` returns `400` |
| 3 | Valid 1x1 PNG passes magic-byte check, writes to `data/uploads/`, and serves with `Content-Security-Policy: default-src 'none'; img-src 'self'` only when authenticated | `POST /api/photos` returns `201`; `GET /uploads/*` returns `200` with Bearer and `401` without |

#### Conclusion
**Fix Verified** - Spoofed binaries and script-capable SVG uploads are rejected before touching disk, while legitimate photos stay within strict storage quotas.

---

### Concurrent Write Serialization (`db.json`)

#### Summary
| Field | Value |
|---|---|
| Issue Type | Race Condition / Lost Update on File Database |
| Impact | High |
| Affected File | `server.ts:65` |
| Test Scenario | Five simultaneous `POST /api/tasks` requests sent concurrently via `Promise.all` against the same `db.json` file. |

#### How It Was Fixed
Chained all database reads and mutations through `withDbLock()` and replaced shared temp filenames with `crypto.randomUUID()` atomic renames (`atomicWriteJson()`).

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | All 5 concurrent `POST /api/tasks` calls invoke `withDbLock()` at `server.ts:709` | Calls queue sequentially on `storageQueue` |
| 2 | Each queued task reads the latest `db.json`, assigns `db.nextTaskId++`, and renames a unique temp file at `server.ts:88` | Zero overlapping writes |
| 3 | Final task count checked via `GET /api/db` | All 5 requests return `201`; count increases from `8` to `13` (`0` lost updates) |

#### Conclusion
**Fix Verified** - Concurrent writes execute serially without dropping records or corrupting JSON storage.

---

### Runtime Schema Validation, Pagination & CSV/KML Parsing

#### Summary
| Field | Value |
|---|---|
| Issue Type | Unvalidated Input Payloads & Malformed Import Edge Cases |
| Impact | Medium |
| Affected File | `server/validation.ts:117`, `src/utils/kmzParser.ts:7`, `src/utils/csvHelpers.ts` |
| Test Scenario | `POST /api/devices` with out-of-range latitude (`999`), `GET /api/sample-photos/nonexistent-id`, `GET /api/devices?page=1&limit=2`, and quoted CSV line `"Rua das Flores, 123, Centro",-23.55,-46.63,"Obs: ""caixa alta"""`. |

#### How It Was Fixed
Added schema validation across write endpoints, strict allowlist matching for built-in SVGs, paginated query routes, namespace-safe/sanitized KML parsing, and quote-aware CSV parsing.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Out-of-bounds device payload hits `validateCreateDevice()` at `server/validation.ts:126` | Rejected with HTTP `400` |
| 2 | Unknown sample photo hits `SAMPLE_SVGS` allowlist at `server.ts:401` | Returns HTTP `404` |
| 3 | Quoted CSV row runs through `parseCsvLines()` | Splits into 4 exact columns preserving internal commas and escaped quotes |

#### Conclusion
**Fix Verified** - Invalid coordinates, malformed files, and quoted CSV exports/imports are handled cleanly without corrupting state or executing injected markup.
