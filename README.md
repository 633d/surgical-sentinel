# surgical-sentinel
AI-assisted surgical item tracking and count reconciliation using real-time computer vision.

# Surgical Sentinel

AI-assisted surgical item tracking and count reconciliation system.

## Overview

Surgical Sentinel uses real-time computer vision to track surgical
items such as needles, sponges, and instruments during procedures.

The system monitors items entering and leaving the surgical field
and maintains a live count of:

- Introduced items
- Accounted-for items
- Outstanding items

Before closure, the system performs a reconciliation check and
alerts the surgical team if an item remains unaccounted for.

## Tech Stack

- React
- TypeScript
- Python
- FastAPI
- OpenCV
- YOLO
- ByteTrack
- SQLite
