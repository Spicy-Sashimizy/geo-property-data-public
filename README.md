# geo-property-data — Geospatial property data visualization and analysis toolkit for Canadian municipal assessment data

## Tech Stack

- **Python** (95%) — Core data processing, geospatial operations, and visualization
- **YAML** (3%) — Docker and service configuration
- **Shell/Bash** (2%) — Container orchestration and service scripts
- **Dockerfile** (<1%) — Container build definitions

## Architecture

### Data Processing Layer
- Multi-format data ingestion modules supporting ESRI File Geodatabase, GeoJSON, Excel, and JSON sources
- Property record normalization handling address components, legal identifiers, ownership classification, zoning codes, and assessment values
- Coordinate extraction pipeline converting property addresses to Point geometries

### Geospatial Engine
- GeoPandas-based spatial manipulation for postal code boundary filtering
- Bounding box calculation for map viewport determination
- Shapely integration for geometric operations and coordinate transformation

### Visualization Module
- OSMnx integration for retrieving OpenStreetMap road network overlays
- Matplotlib-based dark-themed map generation
- Building footprint plotting with configurable figure sizing

### Infrastructure Services
- PostgreSQL database for persistent property record storage
- Redis caching layer for performance optimization
- Pommel semantic code search service for codebase navigation
- Cloudflare tunnel for secure external access

### Development Environment
- Docker-containerized ClaudeBox workspace
- git-crypt encrypted secrets management
- Code quality tooling (ruff linting, mypy type checking)
- GitHub CLI integration for OAuth-authenticated operations

## Key Features

- Multi-format property data import from ESRI GDB, GeoJSON, Excel, and JSON
- Postal code-based spatial filtering (targeted at Surrey, BC Canada properties)
- Comprehensive property dataset handling including PID, FOLIO, ownership, zoning, and assessment values
- Interactive map visualization with OpenStreetMap road network overlays
- Building location plotting with dark theme styling
- Containerized development environment with semantic code search
- Encrypted secrets management for sensitive configuration

## Development Activity

Recent commits focus on:
- Migration to native Claude Code installer with auto-update support
- Devcontainer configuration backup and maintenance
- Integration of CodePro quality tools (ruff, mypy)
- OAuth configuration updates for docker-compose services
- Persistent SSH/Git authentication setup for ClaudeBox container

---

*Auto-generated portfolio view by ClaudeBox*
