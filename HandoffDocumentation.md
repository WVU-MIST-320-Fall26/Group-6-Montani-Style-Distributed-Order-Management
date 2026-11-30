# Operational Runbook & System Handoff Documentation

**Project:** Montani Style Distributed Order Management System (DOMS)  
**Version:** 1.0  
**Handoff Date:** December 4, 2026  
**Prepared By:** Group 6 (Rivka Abelow, Bryce Williams, Gavin Morrisard, Lindsey Guhne)

---

## 1. System Architecture Overview

The Montani Style DOMS unifies real-time inventory across 45 physical retail locations and the central e-commerce storefront into a single source of truth.

* **Centralized Inventory Engine (`epic:doms`):** Synchronizes stock levels across legacy store POS databases and e-commerce distribution centers with a latency target of under 5 seconds.
* **BOPIS & Order Routing Engine (`epic:bopis`):** Evaluates real-time store stock during online checkout, routes Buy Online, Pick Up In-Store (BOPIS) and ship-from-store orders to optimal nodes, and dispatches associate alerts within 2 minutes.
* **Mobile Store Associate Application (`epic:mobile-app`):** Handheld client deployed across all 45 retail stores supporting shelf-stock picking, cycle-count inventory audits, and in-store customer returns with offline queue fallback.

---

## 2. Standard Operational Runbook

### Daily Health Checks
* **Inventory Sync Latency:** Verify POS-to-DOMS sync queues remain under the 5-second SLA threshold during peak retail hours.
* **Order Routing & Notifications:** Confirm BOPIS order alerts reach store handheld devices within 2 minutes of customer checkout.
* **Offline Queue Reconciliation:** Confirm store handheld devices sync cached transactions automatically upon reconnecting to store Wi-Fi.

### Common Incident Response Procedures

| Incident | Symptom | Resolution Steps |
|---|---|---|
| **Store Wi-Fi Outage** | Handheld app switches to offline mode; pending picks queue locally. | Confirm local caching is active on associate devices; notify store IT support; verify automatic queue flush once connectivity returns. |
| **Legacy POS Sync Delay** | Inventory discrepancies between storefront and shelf stock exceed 5 seconds. | Inspect middleware API connector logs, restart sync worker queue, and trigger a manual full-store stock reconciliation audit. |
| **BOPIS Notification Delay** | Store associates do not receive pickup alerts within 2 minutes. | Check message broker queue depth and verify push notification service health; fall back to manual order dashboard refresh. |

---

## 3. Store Associate & Admin User Manual Summary

* **Order Fulfillment (Pick & Pack):** Open the *Pending Picks* queue on the handheld device, scan item barcodes directly from shelf stock, mark order *Ready for Pickup*, and trigger customer pickup confirmation.
* **Inventory Auditing:** Select *Cycle Count* in the mobile app, scan shelf locations and SKUs, and submit variance adjustments directly to the Centralized Inventory Engine.
* **Customer Returns:** Scan the customer's order QR code or receipt barcode, inspect item condition, select *Restock to Shelf* or *Damaged*, and complete refund processing.
* **Associate Onboarding (`epic:training`):** New store associates complete the modular 2-hour self-paced training guide prior to floor deployment.

---

## 4. Known Limitations & Phase 2 Backlog

* **Curbside Geo-Arrival Tracking (`[CCB Deferred]`):** Deferred by the Change Control Board to post-launch Phase 2 pending background GPS privacy/compliance review and workforce KPI integration.
