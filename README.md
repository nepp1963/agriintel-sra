# AgriIntelPH-SRA: The National Sugarcane Agentic Intelligence & Operations Platform (NSAIOP)

A web and spatial intelligence platform for Philippine sugarcane operations and Sugar Regulatory Administration (SRA) workflows, featuring interactive SRA boundary mapping, JSON state save/load, and edge-capable field data capture with batch synchronization to Supabase PostGIS.

## Key Features

- **SRA Boundary Mapping & Spatial Data:** Interactive boundary visualization and JSON import/export for field and operational zones.
- **Edge-Capable Field Data Capture with Auto-Sync:** Offline-tolerant queue and batch synchronization pipeline backed by Supabase PostGIS.
- **Web & Backend Architecture:** TypeScript/Vite frontend paired with `backend-sra` services and utility scripts.

## Tech Stack

- **Frontend:** TypeScript, JavaScript, Vite, Tailwind CSS, PostCSS
- **Backend & Database:** `backend-sra`, Supabase (PostGIS)
- **Tooling & Utilities:** Node.js / npm, Python (`fix_banner_slope.py`)

## Project Structure

```text
agriintel-sra/
├── backend-sra/         # Backend services and spatial/API handlers
├── src/                 # Frontend application, map views, and sync queue logic
├── fix_banner_slope.py  # Utility script for banner/slope adjustments
├── index.html           # Application entry HTML
├── package.json         # Frontend dependencies and npm scripts
├── tailwind.config.js   # Tailwind CSS configuration
├── postcss.config.js    # PostCSS configuration
├── tsconfig.json        # TypeScript compiler configuration
├── vite.config.ts       # Vite bundler configuration
└── LICENSE              # Apache-2.0 License
