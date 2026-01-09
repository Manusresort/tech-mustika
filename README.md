# Tech Mustika — Technical Architecture Repository

**Project:** Mustika Rasa
**Purpose:** Technical Architecture Documentation
**Version:** 1.0
**Date:** 2026-01-09

## Overview

This repository contains the technical architecture documentation for the Mustika Rasa project. The architecture is designed to support a traceable, reproducible, and governance-compliant editorial workflow for the digital restoration and scholarly edition of the historical cookbook "Mustika Rasa".

## Key Principles

1. **Agents as Sensors**: AI agents generate proposals, not decisions.
2. **Human Gate**: Only human reviewers can create canonical decisions.
3. **Traceability**: Every canonical change must be traceable to its source, rationale, and decision process.
4. **Separation of Concerns**: Strict separation between canonical (authoritative) and non-canonical (working) data.

## Repository Structure

```
tech-mustika/
├── docs/
│   ├── architecture/          # Technical architecture documents
│   │   └── TECHNICAL_ARCHITECTURE_V1.md
│   ├── governance/            # Governance policies and bridge documents
│   └── navigation/            # Index and navigation documents
├── sandbox/
│   └── tools/                 # Validation scripts and runtime tools
└── README.md
```

## Core Documents

- **[Technical Architecture v1](docs/architecture/TECHNICAL_ARCHITECTURE_V1.md)**: The primary architectural specification, describing system components, data flows, governance layers, and implementation roadmap.

## Governance Layers

This architecture respects three governance layers:

- **GOV-A (Project Governance)**: Design-time decisions and strategic direction.
- **GOV-B (System Governance)**: Runtime enforcement through validators, gates, and contracts.
- **BRIDGE**: Policy documents connecting GOV-A intent with GOV-B enforcement.

## Getting Started

For a comprehensive understanding of the system architecture, start with:

1. Read the [Technical Architecture v1](docs/architecture/TECHNICAL_ARCHITECTURE_V1.md) document.
2. Review the governance classification and component mapping.
3. Understand the canonical vs. non-canonical separation model.

## Contact

For questions or contributions related to the technical architecture, please refer to the main Mustika Rasa project documentation.

---

**Author:** Manus AI, Senior Technical Architect + Solution Architecture team
**License:** Project-specific (see main Mustika Rasa repository)
