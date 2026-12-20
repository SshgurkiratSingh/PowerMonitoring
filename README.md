# PowerMonitoring

A monorepo for power usage monitoring, outdoor electrical panel management (CCMS), presentation assets, and MATLAB signal-processing experiments.

## Repository Structure

- **`PowerManagement_Portal/`** — Next.js 14, HeroUI, and Prisma web console (*CCMS Portal — Centralized Control and Monitoring System for Outdoor Electrical Panels*) featuring dashboards, device management, groups, map view, telemetry, schedules, alerts, and reporting APIs (see `PowerManagement_Portal/CCMS_API_DOCUMENTATION.md`).
- **`Portal/`** — Next.js 13, NextAuth, and Prisma power-monitoring web portal with device telemetry charts, manual controls, schedules, alert history, and user profiles.
- **`Presentation/`** — Next.js (`ccms-presentation`) interactive project presentation app.
- **`noise.m` & `ztrans.m`** — MATLAB scripts for AWGN signal noise simulation and symbolic Z-transform analysis.

## Getting Started

1. Choose a portal (`PowerManagement_Portal/`, `Portal/`, or `Presentation/`).
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure your environment variables (database URL and auth secrets) before running:
   ```bash
   npm run dev
   ```

## License

Subprojects in `Portal/` and `PowerManagement_Portal/` are licensed under the GNU General Public License v3.0 (see their respective `LICENSE` files).
