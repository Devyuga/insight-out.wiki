## Breakdown
Phase | Duration (Weeks) | Rough Calendar Flow
-- | -- | --
Discovery | 3 | Weeks 1–3
Data Modeling | 4 | Weeks 4–7
Dashboard Development | 5 | Weeks 8–12
Refinement | 4 | Weeks 13–16
Deployment & Training | 3 | Weeks 17–19

Total estimated project length: ~12–20 weeks, with flexibility based on iteration speed and stakeholder feedback cadence.

## Gantt Chart

```mermaid

gantt
    title Single-Clinic POC Timeline
    dateFormat  YYYY-MM-DD

    section Phase 1 — Discovery
    Discovery & Scoping                  :active, p1, 2025-11-17, 3w
    Decision Gate — Scope Lock           :milestone, m1, after p1, 0d

    section Phase 2 — Data Modeling
    Data Modeling & Insight Definition   :p2, after m1, 4w

    section Phase 3 — POC Build
    Dashboard Development (POC)          :p3, after p2, 5w
    Weekly Demos                         :crit, r1, after p2, 5w
    Decision Gate — POC Acceptance       :milestone, m2, after p3, 0d

    section Phase 4 — Refinement
    Iteration & UX Refinement            :p4, after m2, 4w

    section Phase 5 — Deployment
    Deployment & Training                :p5, after p4, 3w
    Go-Live                              :milestone, m3, after p5, 0d

```