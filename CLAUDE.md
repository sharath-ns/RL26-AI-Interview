# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains research planning materials for **Realize Live EMEA (June 2026)**, a Siemens industrial event focused on understanding customer AI adoption in Aerospace & Defense (A&D), Automotive & Transportation (A&T), and Heavy Machinery sectors.

**Target audience:** Customers predominantly using **Siemens Xcelerator** portfolio products (Teamcenter, NX, Tecnomatix, Opcenter, Mendix, MindSphere/Insights Hub, Simcenter, Capital, Polarion).

**Primary deliverables:**
- Interactive "AI in Practice" card game for customer interviews
- Miro board templates for collaborative research sessions
- Research frameworks for capturing industrial AI value, friction points, and KPI/ROI patterns

## Repository Structure

```
2026-06-RL-EMEA/
├── miro_ai_cards_game.md              # Complete Miro board specification + facilitation guide
├── Research Plan template for Realize Live.docx    # Main research planning document
└── Research Plan template for Realize Live - Copy.docx
```

## Core Content: Miro Board Game

The `miro_ai_cards_game.md` file is the primary artifact containing:

1. **7 Miro board frames** — complete layout with coordinates and content specifications:
   - Frame 0: Welcome + Ground Rules
   - Frame 1: Capability Card Deck (Top 12 industrial AI capabilities)
   - Frame 2: 2x2 Sorting Matrix (Impact vs Feasibility)
   - Frame 3: Voting Zone (Tokens + Top Picks)
   - Frame 4: Deep Dive Canvas (7-step use case journey)
   - Frame 5: Friction Points Checklist (9 categories)
   - Frame 6: KPI/ROI Mapping Worksheet
   - Frame 7: Output Summary

2. **Facilitation guide** — step-by-step instructions for:
   - **Early-stage customers:** Value discovery (10 min interactive segment)
   - **Advanced customers:** Roadmap prioritization + deep dive (15-20 min)

3. **Top 12 Industrial AI Capability Cards** — each card includes:
   - Type (Predict/Detect/Optimize/Recommend/Generate/Explain)
   - One-liner description
   - Examples specific to A&T/A&D/Heavy Machinery
   - Required data sources
   - KPIs and value drivers
   - Prerequisites

### Mapping AI Capabilities to Xcelerator Products

When discussing capability cards with customers, reference their Xcelerator products:

| Capability Card | Primary Xcelerator Products | Data Sources |
|----------------|----------------------------|--------------|
| **Card 01: Predictive Maintenance/RUL** | MindSphere/Insights Hub, Opcenter, Teamcenter (service parts) | Sensor streams, work orders, failure history, asset metadata |
| **Card 02: Real-time Anomaly Detection** | Opcenter (MES), MindSphere, Tecnomatix (line simulation) | SCADA/historian, PLC data, alarms, cycle times |
| **Card 03: Visual Quality Inspection** | Opcenter (Quality module), custom vision integration | Inspection images, defect taxonomy, CAD from NX/Teamcenter |
| **Card 04: Predictive Quality/Scrap Risk** | Opcenter (Quality + Execution), Teamcenter (traceability) | Process parameters, inspection results, genealogy |
| **Card 05: Process/Recipe Optimization** | Opcenter (Execution + RD&C), Simcenter (process simulation) | Recipes, sensor curves, quality outcomes, constraints |
| **Card 06: Production Scheduling** | Opcenter APS, Tecnomatix Plant Simulation | Orders, routings, capacities, constraints from Teamcenter BOM |
| **Card 07: Asset Performance Optimization** | MindSphere APM, Teamcenter (asset configs) | Telematics, usage cycles, maintenance events, environment data |
| **Card 08: Spare Parts Inventory Optimization** | Teamcenter (service parts management), Opcenter | Failure rates, lead times, criticality, demand history |
| **Card 09: Supplier Quality Risk** | Opcenter (Quality), Teamcenter (supplier collaboration) | Incoming inspection, NCRs, certs, supplier scorecards |
| **Card 10: Engineering Change Impact** | Teamcenter (change management), Polarion (requirements) | BOM/MBOM, requirements, change records, simulation from Simcenter |
| **Card 11: Compliance/Certification Assistant** | Polarion, Teamcenter (requirements + docs), NX (validation) | Standards, compliance docs, test reports, design artifacts |
| **Card 12: Technician/Operator Assist** | Opcenter (Work Instructions), Teamcenter (service docs), Mendix (UI) | SOPs, manuals, logs, parts catalogs, troubleshooting trees |

## Working with This Repository

### Creating Presentations or HTML Outputs

When converting the Miro board game content to presentation formats:
- Apply **Siemens branding** (Deep Blue #000028, Light Petrol #00C1B6, Arial font)
- Use **Siemens Graphic Collection Dark Mode patterns** for visual consistency
- Maintain the left-to-right flow (Frame 0 → Frame 7)
- Preserve color coding: Blue (capability cards), Orange (votes/tokens), Grey (friction), Green (KPI/ROI), Pink (quotes)

### Target Audience: Siemens Xcelerator Customers

**Customer Profile:**
Customers are predominantly **Siemens Xcelerator** users, leveraging the integrated portfolio for digital transformation across engineering, manufacturing, and operations.

**Key Xcelerator Products in Use:**

**PLM & Engineering (Design/Engineering AI use cases):**
- **Teamcenter** — PLM backbone, digital thread, requirements management
- **NX** — CAD/CAM/CAE, generative design, simulation
- **Simcenter** — simulation and test, digital twin, physics-based models
- **Capital** — electrical/electronics systems engineering, harness design
- **Polarion** — requirements and ALM, traceability

**Manufacturing Operations (Manufacturing AI use cases):**
- **Opcenter** (MES/MOM) — production execution, quality, advanced planning & scheduling
- **Tecnomatix** — manufacturing planning, digital manufacturing, plant simulation
- **Opcenter Industrial AI Suite** — predictive quality, process optimization, anomaly detection

**IoT & Analytics (Connected Product/Asset AI use cases):**
- **MindSphere / Insights Hub** — Industrial IoT platform, edge-to-cloud data pipeline
- **Mendix** — low-code app development, AI-augmented workflows
- **Asset Performance Management (APM)** — predictive maintenance, fleet analytics

**Industry Segment Context:**

**Aerospace & Defense (A&D):**
- Complex assemblies (aircraft, satellites, defense systems)
- Strict compliance/certification requirements (AS9100, ITAR, etc.)
- Long product lifecycles, aftermarket/MRO revenue focus
- **Typical Xcelerator footprint:** Teamcenter + NX + Simcenter + Polarion + Capital + Opcenter
- **AI priorities:** Engineering change impact analysis, compliance assistant, predictive maintenance for fielded assets

**Automotive & Transportation (A&T):**
- High-volume manufacturing, tight margins
- Supply chain complexity, JIT/JIS delivery
- Quality/scrap reduction, warranty cost control
- **Typical Xcelerator footprint:** Teamcenter + NX + Tecnomatix + Opcenter + MindSphere
- **AI priorities:** Predictive quality, visual inspection, process optimization, supplier quality risk

**Heavy Machinery:**
- Asset performance optimization, uptime critical
- Predictive maintenance for fleet/fielded equipment
- Service/uptime SLAs, parts/MRO inventory optimization
- **Typical Xcelerator footprint:** Teamcenter + NX + Opcenter + MindSphere/APM
- **AI priorities:** Asset performance optimization, predictive maintenance, spare parts optimization

### Key Research Themes

The materials are designed to capture:
1. **Feasibility vs Impact gap** — why high-value AI use cases aren't being pursued
2. **Friction points** — blockers across 9 categories (data, integration, MLOps, governance, adoption, etc.)
3. **KPI/ROI translation** — how customers measure and justify AI investments
4. **Maturity patterns** — differences between early-stage exploration vs. scaling deployments


### Output Standardization

When analyzing or extending this work, maintain consistent capture of:
- Transcript of the interview
- Top feasible capabilities + reasoning
- Top impact capabilities + business metrics
- Biggest blockers (categorized)
- KPI/ROI approach (baseline → target → time-to-value → value translation)
- Verbatim quotes capturing "what fails" and "what's missing"

## Known Xcelerator Customers with AI Initiatives

**Reference list of customers to prioritize for interviews (confirmed AI initiatives):**

**Aerospace & Defense:**
- **Boeing** — Teamcenter, NX, Tecnomatix; AI for manufacturing quality, predictive maintenance
- **Lockheed Martin** — Teamcenter, NX; AI for engineering optimization, compliance workflows
- **Airbus** — Full Xcelerator stack; AI for predictive maintenance, supply chain optimization
- **Rolls-Royce** — Teamcenter, Simcenter, MindSphere; AI for engine health monitoring, digital twin
- **BAE Systems** — Teamcenter, NX, Polarion; AI for requirements traceability, test automation
- **Safran** — Teamcenter, Opcenter; AI for predictive quality in turbine manufacturing
- **Thales** — Teamcenter, Capital; AI for electronics design optimization

**Automotive & Transportation:**
- **Volkswagen Group** — Teamcenter, Tecnomatix, Opcenter; AI for body shop optimization, quality prediction
- **BMW** — Full Xcelerator stack; AI for predictive quality, energy optimization
- **Daimler/Mercedes-Benz** — Teamcenter, NX, Opcenter; AI for visual inspection, process optimization
- **Ford** — Teamcenter, Tecnomatix; AI for manufacturing planning, supply chain
- **General Motors** — Teamcenter, Opcenter; AI for predictive maintenance, quality control
- **Stellantis** — Teamcenter, Opcenter; AI for production scheduling, anomaly detection
- **Continental** — Opcenter, MindSphere; AI for smart factory, predictive quality
- **Bosch** — Teamcenter, Opcenter, MindSphere; AI across product development and manufacturing

**Heavy Machinery:**
- **Caterpillar** — Teamcenter, NX, MindSphere; AI for asset performance, predictive maintenance
- **John Deere** — Teamcenter, NX; AI for precision agriculture, equipment health monitoring
- **Komatsu** — Teamcenter, MindSphere; AI for fleet optimization, predictive maintenance
- **CNH Industrial** — Teamcenter, NX; AI for product design optimization, field service
- **Volvo Construction Equipment** — Teamcenter, MindSphere; AI for uptime optimization
- **Liebherr** — Teamcenter, Opcenter; AI for crane health monitoring, manufacturing quality
- **Sandvik** — Teamcenter, Opcenter; AI for mining equipment optimization

## Interview Alignment for Xcelerator Customers

**Key adjustments for Xcelerator-focused interviews:**

1. **Product context questions to add:**
   - "Which Xcelerator products are you using today?"
   - "Where is your data coming from? (Teamcenter, Opcenter, MindSphere, etc.)"
   - "How are you integrating AI with your existing Xcelerator workflows?"

2. **Integration friction to probe:**
   - Data accessibility from Teamcenter/Opcenter (APIs, export challenges)
   - MLOps integration with manufacturing execution (Opcenter)
   - Digital thread continuity (engineering → manufacturing → operations)
   - IT/OT boundary challenges (MindSphere, edge devices)

3. **Value translation alignment:**
   - Link KPI/ROI back to Xcelerator investment ROI
   - "How does AI amplify value from your Teamcenter/Opcenter investment?"
   - "What AI capabilities would make you expand Xcelerator footprint?"

4. **Siemens-specific friction points:**
   - Opcenter Industrial AI Suite adoption barriers
   - MindSphere/Insights Hub data pipeline challenges
   - Mendix low-code AI integration complexity
   - Version compatibility (Xcelerator product versions)
   - Siemens partner ecosystem gaps

5. **Strategic questions:**
   - "What AI capabilities would you want natively in Teamcenter/Opcenter?"
   - "Would you prefer Siemens-provided AI or bring-your-own-model?"
   - "What would accelerate AI adoption in your Xcelerator environment?"

## Design Philosophy

- **Visual and interactive** — uses cards, tokens, and 2x2 matrices to drive conversation
- **Time-boxed** — designed for 10-20 minute sessions (realistic for trade show/conference settings)
- **Xcelerator-contextualized** — connects AI capabilities to existing Siemens product workflows
- **Segmented facilitation** — different approaches for early-stage vs. advanced customers
- **Structured outputs** — ensures insights are comparable across multiple interviews


## Aftermath of the Interview
- **Summary** - Highlight the points that the interviewee has given
- **Analysis** - Analyze the response from the intervieweee and identify 15 questions to follow-up to help us identify their current challenges, barriers and AI opportunities
-  **Arrangement** - Rank the top 10 questions



## Feedback from Sandhya
-  **Piece meal** the problem space
-  **Drill down** into one of the capabilities
-  **Use layer**ing to udnerstand the pain point (ex. Basic like agents, workflows etc., to Advanced like observability, evals etc.,)
-  
