[日本語](README_JP.md)

# Automated forklift monitoring and dispatch

**JiXiao Pan · Systems Engineer · February 2024 – February 2026 · Japan**

I built web interfaces that warehouse and factory operators use to track automated guided forklifts (AGFs), request pallet moves and investigate alarms. Operators use the same map to follow a forklift and to assign its next task by tapping a pickup rack and a destination.

I was the **primary UI developer for nine rollouts** in Japan, including exhibitions and a factory expansion. I implemented the custom screens independently for seven rollouts. On the other two, teammates built some of the screens.

[Watch the Nagoya exhibition videos](https://drive.google.com/drive/folders/1z3hYT1WOGR3dod28_ZAEfKAQq8dA0Wcb?usp=drive_link) · [My role](#my-role) · [Architecture](#architecture) · [Nine rollouts](#nine-rollouts)

## Screen recordings

The 2024 Nagoya exhibition was the first time I saw my work on a trade show floor. I filmed the demonstration there.

These 12 recordings cover several versions of the interface, including demos and proofs of concept. I recorded the six clips marked **[Replay]** after the project using the original UI in a local test environment with sample data. Select a GIF to view it at full size.

| Forklift routes and live positions [Replay] | Warehouse map and inventory [Replay] |
| --- | --- |
| [![Choosing destinations for three conveyors, previewing the routes and watching the forklifts move](https://i.imgur.com/j2oCuv1.gif)](https://i.imgur.com/j2oCuv1.gif) | [![Zooming and panning across the full rack map of one floor](https://i.imgur.com/rhoTXEz.gif)](https://i.imgur.com/rhoTXEz.gif) |
| The operator picks a destination for each of three conveyors and previews the routes. After submission, the monitoring screen updates vehicle positions and headings every second. | After selecting pickup locations, the operator opens the inventory map at about 0:29 and pans and zooms. Colors distinguish empty positions from single and double stacks. |

| Tracking a pallet move | Updating multiple rack positions [Replay] |
| --- | --- |
| [![Forklift position changing on the warehouse map as a load moves](https://i.imgur.com/FLwaAYX.gif)](https://i.imgur.com/FLwaAYX.gif) | [![Dragging across several rack positions to block them, then releasing them in a batch](https://i.imgur.com/nvFuj2t.gif)](https://i.imgur.com/nvFuj2t.gif) |
| The vehicle moves across the map. The pickup point, destination and estimated completion time stay in view. | Operators drag across rack positions to select them, then block or release them all in one submission. This saves them from updating each position separately. |

| Switching floors [Replay] | Automatic and manual transport [Replay] |
| --- | --- |
| [![Switching between floors while keeping both sets of tasks in view](https://i.imgur.com/EAOK4MD.gif)](https://i.imgur.com/EAOK4MD.gif) | [![Stopping automatic transport and sending a manual transfer from the manufacturing screen](https://i.imgur.com/0Y9WxAb.gif)](https://i.imgur.com/0Y9WxAb.gif) |
| Tasks on both floors stay visible when the operator switches floors. The control shows Pause or Resume depending on the selected floor’s status. | Stopping automatic transport lets the operator choose a pickup point and destination manually. The same screen can pause an individual forklift. |

| Creating an outbound task | Choosing a pickup and destination |
| --- | --- |
| [![Outbound task options, a rack diagram and a task acceptance message](https://i.imgur.com/uEWU6G1.gif)](https://i.imgur.com/uEWU6G1.gif) | [![Selecting a load and its destination on a tablet map](https://i.imgur.com/8CamRkB.gif)](https://i.imgur.com/8CamRkB.gif) |
| The operator chooses an outbound mode, checks the marked locations and gets confirmation when the system accepts the task. | Prompts guide the operator through the two selections. The summary shows both locations for a final check. |

| Error and troubleshooting steps | Reviewing past alarms |
| --- | --- |
| [![Red task error dialog opening the corresponding troubleshooting entry](https://i.imgur.com/jtdaWcI.gif)](https://i.imgur.com/jtdaWcI.gif) | [![Opening the dated alarm history from the home screen](https://i.imgur.com/KJGLgdv.gif)](https://i.imgur.com/KJGLgdv.gif) |
| The red dialog identifies the forklift and error. Tapping through highlights the relevant entry in the troubleshooting table. | Operators can look up a past alarm by date and check its timestamp, error code and vehicle ID. |

| Equipment fault notification | Operating hours and charge counts [Replay] |
| --- | --- |
| [![Orange fault notification and highlighted diagnostic entry](https://i.imgur.com/fe5MPv0.gif)](https://i.imgur.com/fe5MPv0.gif) | [![Switching the maintenance view between all forklifts and each floor](https://i.imgur.com/5r2Xti7.gif)](https://i.imgur.com/5r2Xti7.gif) |
| The orange dialog gives the operator a fault code and prompts them to contact support. The detail view highlights the matching entry. | Operators can check daily, monthly and lifetime totals for the whole fleet or a single floor. |

## My role

For the first exhibition, I adapted an existing Nuxt application. For later rollouts, I built new screens and task flows around each site's layout and operating procedures, reusing components where they fit. I also implemented Node.js APIs for equipment status and task submission.

I walked through procedures with customers, tested the web app with equipment on site and deployed it at customer facilities. On an iPad, an alarm could go off without the screen switching to the error details. I fixed that navigation bug.

### What changed for operators

Factory operators told me the interface was easy to use. Two changes in particular cut down on repetitive work.

- **Updating rack availability.** I added drag selection so operators could block or release multiple positions with one submission instead of repeating the operation for each rack.
- **Choosing a destination.** Once the operator selected a pickup rack, I grayed it out and disabled it on the destination map. Operators could see which location was unavailable before submitting a task, avoiding a correction later.

## Architecture

The diagram shows one of the later versions. The browser handled map interaction and task state. Nuxt server routes queried the warehouse control system (WCS) for equipment status and sent it transport requests. The WCS coordinated the vehicles.

```mermaid
flowchart TD
    UI["Vue pages and Konva maps"] <--> State["Composables and Pinia stores"]
    UI <-->|"Status queries and task requests"| API["Nuxt server routes (Nitro)"]
    API <-->|"HTTP"| WCS["Warehouse control system"]
    API --> DB[("MySQL alarm history")]
    API --> Logs["Request and error logs"]
```

| Area | Technologies | How I used them |
| --- | --- | --- |
| Tablet interface | Nuxt 3, Vue 3, TypeScript, SCSS | Built task screens, confirmation dialogs and controls for touch input. |
| Map rendering | Konva.js, HTML Canvas | Drew rack levels, storage zones and vehicle positions. Supported taps and drag selection. |
| Task state | Pinia, localStorage, Nuxt middleware | Kept selections between steps and cleared them when the operator returned to the home screen. |
| Integration | Node.js, Nitro, Axios | Queried equipment status, submitted transport tasks and logged response times and failures in rotating log files. |
| Alarm history and tests | MySQL, mysql2, Jest | Stored alarm records and tested alert display conditions and message expiry. |

## Engineering decisions

### Sharing one map renderer across two floors

When a factory added a second floor, the new zones used different scales and offsets. Adding a floor check to every drawing function would have made each layout change harder to review. I kept the selected floor in Pinia and moved the scale and offset for each zone into TypeScript configuration. Both floors then used the same coordinate conversion and drawing code.

### Investigating an alarm after the popup closes

A Nuxt client plugin checked for alarms independently of the page the operator had open. The popup showed the immediate problem, while the MySQL history let operators investigate it later. I corrected a detail view that showed the wrong vehicle ID and occurrence time, and added Jest tests for when to display an alert and when a message expires.

### Separating equipment requests from database updates

In the early application I inherited, a single request could write to the application database and the WCS database through two separate connections. If the second write failed, the first could already be committed. Some later versions called the WCS over HTTP instead. That made it clearer which system owned each operation, but a local database rollback still could not undo an accepted transport request.

## Nine rollouts

Rows 4 and 8 cover two phases at the same factory. On the two rollouts marked *shared*, teammates implemented some of the screens.

| Rollout | What changed in the UI |
| --- | --- |
| 1. Nagoya exhibition | Adapted the existing application for a live demo with a warehouse map, rack views and task registration. |
| 2. Tokyo exhibition | Combined a top-down map, a side view of the racks and an animated forklift route. |
| 3. Air cargo warehouse *(shared)* | Displayed up to five forklifts, supported automatic and manual workflows, and showed operating time and charge cycles. |
| 4. Factory, phase 1 *(shared)* | Handled multiple storage zones, single- and double-stacked pallets, and rack status changes. |
| 5. Manufacturing plant | Supported automatic and manual operation with two forklifts, empty pallet handling, conveyor transfers and batch rack updates. |
| 6. Interop demo | Adapted the iPad interface for indoor and outdoor modes, camera views and a short pickup-to-destination flow. |
| 7. Distribution warehouse | Added a route map, column assignments, conveyor operations and manual transfers. |
| 8. Factory, phase 2 | Extended the phase 1 interface to two floors with separate vehicle lists and map settings for each floor, plus a choice of stacking arrangements. |
| 9. Printing plant | Distinguished equipment zones from storage areas and supported pallet transfers between them. |

## Technical articles

I explored two of these design decisions in articles for Zenn (in Japanese).

- [Sharing map rendering across two floors](https://zenn.dev/jixiaopan/articles/multi-floor-warehouse-canvas) covers the division between floor state, layout settings and drawing logic.
- [What happens when the second database write fails?](https://zenn.dev/jixiaopan/articles/dual-db-sync-pattern) examines an inherited implementation and distinguishes it from the changes I would make today.

---

The application source code is proprietary. This repository contains project documentation and links to recordings.
