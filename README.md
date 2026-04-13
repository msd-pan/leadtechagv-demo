
[日本語版はこちら](README_JP.md)

# AGF Smart Warehouse UI System

A **production-grade warehouse management UI** for controlling and monitoring **Automated Guided Forklifts (AGF)** integrated with **Warehouse Control Systems (WCS)**. Built with **Nuxt 3 + Vue 3 + TypeScript** as a full-stack application, deployed across **5 logistics/manufacturing sites in Japan**.

> This repository showcases the project overview and demo recordings. Source code is proprietary.

---

## Developed by

**Pan Jixiao**
Frontend Engineer | Vue.js / Nuxt.js / TypeScript
Email: carlos4sigoto@gmail.com
Location: Tokyo, Japan

---

## Project Scale

| Metric | Value |
|--------|-------|
| Production Sites | 5 facilities across Japan |
| Total Commits | 190+ |
| Components & Pages | 500+ Vue components, composables, and pages |
| Development Period | 8+ months of active development |
| Deployment Targets | On-site tablets (iPad / Android) |

Each site required **custom UI adaptations** — different warehouse layouts, floor structures, task workflows, and AGF fleet configurations — while maintaining a shared architectural foundation.

---

## Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **Nuxt 3** | Full-stack Vue framework (SPA mode) |
| **Vue 3 Composition API** | Reactive UI with composable pattern |
| **TypeScript** | Type-safe development across full stack |
| **Pinia** | State management with localStorage persistence |
| **Konva.js** | 2D canvas engine for warehouse map visualization |
| **SCSS** | Component styling with shared theme variables |
| **VueUse** | Composition API utilities |

### Backend (Nuxt Server / Nitro)
| Technology | Purpose |
|------------|---------|
| **Nitro Server** | File-based API routing, WCS proxy layer |
| **MySQL2** | Error history persistence, configuration storage |
| **Axios** | HTTP client for WCS/RCS system integration |
| **Custom Logger** | Tiered logging (DEBUG/INFO/WARN/ERROR) with file rotation |

---

## Core Features

### 1. Real-Time AGF Fleet Monitoring
- Live AGF position, battery level, operating mode, and error status
- Per-floor AGF tracking for multi-story warehouses
- Start/stop, pause/resume controls with confirmation dialogs

### 2. Warehouse Visualization (Konva.js Canvas)
- **Interactive 2D warehouse maps** rendered on HTML5 Canvas
- Coordinate-based rack positioning matching real warehouse layouts
- Multi-layer storage visualization (up to 3 levels per rack position)
- Color-coded status display (empty / loaded / reserved / disabled)
- Touch-optimized: tap selection, drag multi-select, pinch zoom

### 3. Task Management System
- **Multi-step task wizard**: AGF selection → Source → Destination → Confirm → Submit
- Task types: horizontal transport, conveyor operations, column assignments, free transfer, manual control
- Real-time task status tracking (pending / in-progress / completed)
- Batch task cancellation with multi-select support
- Appointment conflict prevention and validation

### 4. Error Monitoring & Alerting
- **Background error polling** via client-side plugin (configurable interval)
- Multi-level error classification (Level 1-4) with fix instructions
- Error history persistence in MySQL with 30-day retention
- Popup-based error workflow: Alert → Fix Instructions → Details → History
- Server-side email notifications for critical errors (Level 1-2)

### 5. State Persistence & Recovery
- Pinia stores with automatic localStorage persistence
- Global middleware for state restoration on page navigation
- Survives page refresh and browser restart during active workflows

### 6. Structured Server Logging
- Separate log channels: error.log, wcs.log
- Automatic date-based rotation with 5MB file size limit
- WCS request/response logging with duration tracking
- Frequency-based deduplication for high-frequency polling endpoints

---

## Architecture Highlights

```
┌─────────────────────────────────────────────────┐
│                   Client (SPA)                  │
│                                                 │
│  Pages ──► Composables ──► Pinia Stores         │
│              │                   │              │
│         Konva Canvas      localStorage          │
│              │              persistence         │
│         API Layer                                │
└──────────────┬──────────────────────────────────┘
               │ HTTP
┌──────────────▼──────────────────────────────────┐
│              Nuxt Server (Nitro)                │
│                                                 │
│  API Routes ──► Handlers ──► WCS System         │
│                    │                            │
│               MySQL DB ◄── Logger               │
└─────────────────────────────────────────────────┘
```

**Key Design Patterns:**
- **Composable Pattern**: Business logic separated into reusable composition functions, organized by domain (task/, error/, shared/)
- **Plugin-based Monitoring**: Error checker runs as a Nuxt client plugin, decoupled from page lifecycle
- **Server-side Proxy**: All WCS communication goes through Nuxt Server, enabling centralized logging and error handling
- **File-based API Routing**: Nuxt convention for scalable endpoint management

---

## Site Deployment Overview

The system was adapted and deployed to 5 distinct production environments:

| Site | Industry | Characteristics |
|------|----------|----------------|
| Site A | Major printing manufacturer | Equipment zones + storage zones, multi-area management |
| Site B | Consumer goods factory | Manufacturing mode, dual-AGF operations, most feature-rich (76 commits) |
| Site C | Logistics warehouse | Dual-floor architecture (1F/2F), coordinate-based visualization |
| Site D | Manufacturing facility | Column-based assignments, route map, conveyor management (HC lines) |
| Site E | Industrial facility | Indoor/outdoor modes, iPad-first design, camera feed integration |

**Each deployment required:**
- Custom Konva canvas configurations (scale, offset, coordinate mapping)
- Site-specific task workflows and validation rules
- Unique area/rack naming conventions and navigation flows
- Tailored AGF fleet management (1-3 AGFs per site)

---

## Sample Screens

Real UI interactions from production environments:

### AGF Monitoring Dashboard

![AGF Monitor](https://i.imgur.com/FLwaAYX.gif)

Real-time fleet overview showing AGF position, battery level, current task, and operating status. Data is polled from the WCS system and rendered with reactive Vue components, enabling operators to monitor the entire warehouse at a glance.

### Task Creation — Konva Canvas Rack Selection

![Task Creation A](https://i.imgur.com/uEWU6G1.gif)

Interactive warehouse map built with **Konva.js** on HTML5 Canvas. Operators tap rack positions to select source/destination. Each cell is color-coded by status (empty / loaded / reserved) and supports multi-layer selection for stacked storage.

### Task Creation — Multi-Step Wizard Flow

![Task Creation B](https://i.imgur.com/8CamRkB.gif)

Full task submission workflow: select AGF → choose source → choose destination → confirm → submit to WCS. State is persisted in **Pinia** with localStorage backup, so the workflow survives page refreshes and browser restarts.

### Error History View

![Error History](https://i.imgur.com/KJGLgdv.gif)

Error records stored in **MySQL** with 30-day retention. Each entry includes AGF ID, error code (decimal + hex), timestamp, severity level, and affected component. Operators can drill down to see fix instructions and past occurrences.

### Error Popup — Real-Time Alert System

![Error Popup](https://i.imgur.com/jtdaWcI.gif)

Background **error polling plugin** detects AGF errors at configurable intervals. When triggered, a popup workflow guides the operator: Alert → Fix Instructions → Error Details → History. Critical errors (Level 1-2) also trigger server-side email notifications.

### Defect Notification Popup

![Defect Popup](https://i.imgur.com/fe5MPv0.gif)

Multi-level error classification (Level 1-4) with context-aware display. The popup system queues multiple errors without stacking modals, ensuring operators can address issues one at a time without losing information.

### Multi-Floor AGF Management (1F/2F Switch)

![Multi-Floor Management]()

Dual-floor warehouse architecture with independent AGF fleet management per floor. Operators switch between 1F and 2F with a single tap — each floor maintains its own AGF status, active tasks, and rack states. Floor-specific district IDs route API calls to the correct WCS endpoints.

### Warehouse Map Overview — Konva Canvas Full Layout

![Warehouse Map Overview]()

Full warehouse visualization rendered on **Konva.js Canvas** using coordinate-based positioning that mirrors the actual facility layout. Each storage area (A/B/C/D zones) has custom scale and offset configurations. The entire map is touch-navigable with zoom and pan support.

### Batch Status Update — Drag Multi-Select

![Batch Status Update]()

Drag-to-select multiple rack positions at once, then batch-update their status (empty / loaded / reserved) in a single operation. Supports multi-layer awareness — operators can target specific levels within stacked storage. Cycle-toggle mode enables rapid status switching.

### Manufacturing Mode (Auto/Manual)

![Manufacturing Mode]()

Dedicated manufacturing floor interface with auto/manual transport mode toggle. Displays dedicated AGF status (operating mode, battery level) and provides direct AGF start/stop controls. Integrates with conveyor belt systems for automated material flow.

### AGF Route Map — Real-Time Visualization

![AGF Route Map]()

Live AGF position tracking overlaid on the warehouse floor map. AGF icons move in real-time as the vehicle navigates between locations, with rotation logic reflecting actual heading. Built with Konva rendering and periodic WCS position polling.

### Maintenance Dashboard

![Maintenance Dashboard]()

Comprehensive AGF operation statistics: cumulative runtime, monthly/daily charge counts, and operation history. Data fetched from WCS and displayed in structured tables, enabling facility managers to track fleet health and plan maintenance schedules.

---

## Achievements

- Reduced AGF task reassignment errors by **40%** through validation and conflict prevention
- Enhanced UI modularization, decreasing development effort for new site deployments by **30%**
- Achieved cross-device compatibility (iPad/Android), reducing QA effort by **20%**
- Successfully deployed and operated at **5 production sites** across Japan
- Featured at **Nagoya Industry Exhibition 2024**

---

## Exhibition Video Materials

Demonstration videos from the Nagoya Industry Exhibition (2024):

[Click here to access (Google Drive)](https://drive.google.com/drive/folders/1z3hYT1WOGR3dod28_ZAEfKAQq8dA0Wcb?usp=drive_link)

---

## License

This project is for portfolio demonstration purposes only. Source code is proprietary.

---

> Developed by **Pan Jixiao** — building intelligent warehouse interfaces that bridge real-world logistics with modern web technology.
