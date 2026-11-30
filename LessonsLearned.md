# Final Lessons Learned & Team Reflection

**Project:** Group 6 – Montani Style Distributed Order Management System (DOMS)  
**Team Members:** Rivka Abelow (PM), Bryce Williams (PO), Gavin Morrisard (BA), Lindsey Guhne (Solution Architect)

---

## 1. Project Management Methodologies (Hybrid Agile & Governance)
* **What Worked Well:** Combining structured upfront governance (Project Charter, RACI Matrix, and Change Control Board) with iterative 2-week Sprints allowed us to protect baseline scope while adapting smoothly to feedback. Enforcing a formal CCB process prevented mid-sprint scope creep—specifically when deferring *Curbside Geo-Arrival Tracking* to Phase 2—keeping our Schedule Performance Index (SPI) and Cost Performance Index (CPI) favorable throughout delivery.
* **What Could Be Improved:** Earlier technical spike validation on legacy system constraints and store network readiness would have reduced downstream operational risks during Sprint 3 rollout planning.

---

## 2. GitHub Projects & Tool Efficiency
* **What Worked Well:** Using GitHub Issues tied directly to a Kanban board with explicit status columns (*Backlog*, *Committed / Assigned*, *WIP*, *QA*, *Done*) and a team WIP limit of 7 prevented multitasking bottlenecks and made sprint velocity and burn-up tracking transparent.
* **What Could Be Improved:** Establishing stricter conventions early on for linking every Change Control decision directly to backlog issues and separating executive-level reporting (`ExecutiveStatusReport.md`) from technical metrics (`Metrics&EVMReport.md`) would have eliminated rework during project audits.

---

## 3. Advice for Future Teams
1. **Treat the Backlog as a Living Artifact:** Whenever a Change Control Board approves or defers a request, immediately create or update the corresponding GitHub Issue and place it in the right Kanban column so documentation and board state never drift apart.
2. **Enforce WIP Limits Strictly:** Capping active work items forces the team to finish and QA existing user stories before pulling new work, keeping sprint carryover at zero.
3. **Tailor Documentation to Your Audience:** Keep C-level executive status reports concise, visual (using RAG indicators), and focused on schedule, cost, and business risks rather than developer task lists.
