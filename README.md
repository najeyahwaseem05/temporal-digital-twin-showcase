# Temporal Digital Twin for Incident Reconstruction in Hybrid-Cloud Banking

A digital twin that remembers what a simulated bank network looked like at any chosen moment, so an incident can be investigated after the network has changed.

> **This is a showcase repository.** The project is original, ongoing senior capstone work, so the source code is private. This page presents the idea, the design and the current prototype.

![Dashboard overview](images/dashboard_overview.png)

## Overview

Banks run systems across their own servers and the cloud, and the connections between them keep changing. By the time an incident is investigated, the network that existed during the attack may be gone.

This project collects evidence from a simulated hybrid-cloud bank built with Docker, stores it in PostgreSQL, and rebuilds the network as it was at a chosen time. It also lists what changed and shows where evidence is missing.

## Key results

The prototype was tested with a temporary connection between the on-premises and cloud networks. A view of the final state alone would not show that it ever existed.

| Before (00:18:11 UTC) | During (00:25:42 UTC) | After (00:26:57 UTC) |
|---|---|---|
| ![Before](images/state_before.png) | ![During](images/state_during.png) | ![After](images/state_after.png) |
| The two networks are separate | `onprem-app` belongs to both networks | The networks are separate again |

- In the reported functional tests, all five historical queries around a connection and disconnection matched the expected state.
- These are early functional checks. Accuracy against other methods has not been measured yet.
- Links between systems are inferred from shared networks. They do not prove that traffic was sent or allowed.

## Tools used

Python, PostgreSQL, Docker, FastAPI, React, TypeScript, Cytoscape.js, Three.js

## How it works

![Architecture](images/architecture.png)

Green components are built, and orange components are proposed.

1. Collectors record Docker network snapshots and connection events.
2. PostgreSQL stores the evidence with its timestamps.
3. A temporal model works out which systems were on which network, and when.
4. A FastAPI service answers questions about past states and changes.
5. A React dashboard lets an investigator move through time in 2D or 3D.

| 3D view | Change history |
|---|---|
| ![3D view](images/dashboard_3d.png) | ![Changes](images/changes.png) |

## Status

| Part | Status |
|---|---|
| Simulated hybrid-cloud bank | Built |
| Evidence collection and storage | Built |
| Network reconstruction and change tracking | Built |
| Investigator dashboard | Built |
| Identity and policy history in the twin | Planned |
| Event correlation and incident reconstruction | Planned |
| Attack-path analysis | Next stage |
| Comparison with event-only and static methods | Planned |

## Team

Najeyah Waseem and Habiba Ismail. Supervised by Dr. Sohail Khan.

## Course and licence

Senior capstone project, Effat University, September 2026 to present. All rights reserved. Please ask before reusing any text or images.
