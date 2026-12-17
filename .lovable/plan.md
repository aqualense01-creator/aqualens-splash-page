# Acqua Lence Full-Product Audit and Improvement Plan

## Goal

Review the full Acqua Lence experience and produce a professional, evidence-led set of improvements. Cover the public landing page, farmer pages, technician workflows, admin pages, accessibility, responsive behavior, and performance. This phase delivers an audit and prioritized recommendations; it does not change application code or live data.

## Scope

- **Public landing page:** product clarity, conversion path, monitoring story animation, dashboard preview, CTAs, mobile layout, and trust signals.
- **Farmer experience:** dashboard, live monitoring, pond detail, alerts, reports, devices, settings, and navigation between related tasks.
- **Technician experience:** device setup, calibration, maintenance logs, validation, completion feedback, and history.
- **Admin experience:** dashboard, farm/customer management, device inventory, user management, alerts, support, and admin navigation.
- **Cross-cutting quality:** role-based access, data persistence and freshness, loading/empty/error states, English/Bangla consistency, keyboard access, screen-reader semantics, contrast, reduced motion, and performance.

Review every existing route in these groups. Exercise representative end-to-end tasks for each role, including alert response, device setup/calibration, and admin assignment/resolution actions.

## Audit sequence

1. **Establish the baseline.** Inventory routes and shared layouts; review current preview behavior, build/runtime logs, authentication, data access, and migration/policy definitions. Separate demo behavior from production-backed behavior before rating findings.
2. **Walk through user tasks.** Follow public CTAs, farmer monitoring and alert-response paths, technician setup/calibration/maintenance paths, and admin customer/device/user/alert-management paths. Check labels, navigation, validation, confirmation steps, success/error feedback, and whether saved results appear consistently afterward.
3. **Review usability and responsive design.** Evaluate information hierarchy, task visibility, status communication, chart legibility, table-to-card transitions, touch targets, and overflow at 360, 390, 430, 768, 1024, 1280, and 1440 CSS pixels. Give extra attention to the scroll-triggered story’s pacing, final frame, mobile fallback, and reduced-motion behavior.
4. **Review accessibility and language support.** Check semantic headings and landmarks, accessible names, keyboard-only operation, focus visibility, contrast, status labels that do not rely on color alone, and English/Bangla copy and text wrapping.
5. **Review reliability and performance.** Check for console/runtime errors, broken navigation, misleading simulated states, incomplete or inconsistent saves, stale data, avoidable loading shifts, oversized/eagerly loaded media, and animation cost on mobile.
6. **Prioritize recommendations.** Tie each finding to observable evidence and a user impact. Rank it as Critical, High, Medium, or Low; note affected roles/routes, recommended change, effort, dependencies, and verification criteria. Group fixes into immediate risk reduction, core workflow improvements, and polish.

## Initial review leads to validate

These are source-confirmed questions, not final findings or release verdicts:

- The current authentication provider contains mock accounts and browser-stored sessions. Confirm whether this is intentionally demo-only and how real sign-in and role enforcement are expected to work.
- Device setup includes simulated connectivity checks and mock farm/pond choices. Verify whether the final saved device record preserves the installation, assignment, and calibration information shown to technicians.
- App and admin routes have separate client-side layouts, while data operations use the InsForge client. Verify that role and customer boundaries are enforced for direct data access as well as page navigation.

## Deliverable

Provide a concise audit report with:

- An executive summary and overall readiness assessment, with limitations clearly stated.
- A prioritized findings table: severity, evidence, user impact, affected page/role, recommended improvement, estimated effort, and verification check.
- A short, sequenced improvement roadmap separating safety/reliability blockers from workflow and visual refinements.
- A list of areas that could not be verified, such as production-only behavior or live device integrations unavailable in the preview.

## Technical details and safeguards

- Use the running preview and current source as evidence; do not infer production behavior from mock data or UI-only guards.
- Use read-only inspection for existing live records. Do not suspend accounts, deactivate devices, resolve real alerts, or otherwise mutate live data during the audit. Any write-flow test must use approved test records or a safe test environment.
- Do not alter schemas, policies, authentication, application files, or backend data as part of this audit. Present recommended changes for approval separately.
- Report facts separately from hypotheses; verify a suspected issue before calling it a defect.

## Completion criteria

- All listed route groups and representative user journeys have been reviewed.
- Responsive, accessibility, and runtime checks are documented with viewport and route evidence.
- Each recommendation has a clear impact, priority, and validation step.
- Unverified integrations, permissions, and production-only behavior are explicitly called out.