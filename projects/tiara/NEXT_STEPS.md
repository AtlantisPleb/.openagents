# TIARA Phase 2 — Next Steps (as of 2025-11-19)

Context: This plan synthesizes the Phase 2 spec, the gap analysis, the MVP specification, the Figma wireframe notes, and the current Laravel+React repo state.

Sources reviewed:
- /Users/christopherdavid/code/tealdragon/TIARA-MVP-Development-Specification.md
- /Users/christopherdavid/code/tealdragon/phase2/spec.md
- /Users/christopherdavid/code/tealdragon/phase2/phase2-gap-analysis-and-plan.md
- /Users/christopherdavid/code/tiara (Laravel+React codebase)
- /Users/christopherdavid/.openagents/projects/tiara/figma-joe-convo.md

## Objectives (Phase 2)
- Provider-seeded Families with two Parent invites; Dyad Code safety.
- Five sub-assessments per parent (Likert 0–5, 6 items each → 0–30).
- Deterministic dyad-weighted scoring: OCR, OPR1/OPR2, weights, categories, disparities.
- Triad visualization (SVG) with export.
- Provider dashboard for Families and Check-ins; provider-triggered check-ins.
- Security: row-level scoping, audit logs, MFA; field-level encryption for sensitive PII.

## Immediate Priorities (next 3–5 days)
1) Data Model & Migrations
   - Add: families, parents, children, invites, check_ins.
   - Extend: assessments to include family_id, parent_id, child_id, type enum, version.
   - Optional now (nice-to-have): responses table for item-level storage.
   - Follow AGENTS.md: create dedicated up/down migrations per table; no raw SQL edits.

2) Authorization & Scoping
   - Policies: Provider can only see families they own; Parents only their family; Admin global.
   - Middleware: ensure all assessment routes resolve a family/parent/child context.

3) Provider Family & Invite Flow (UI + backend)
   - Screens: Provider Families list, Family create, Family detail with Invite Parent A/B.
   - Invites: single-use tokens, expiry (7 days), optional Dyad Code; email via Resend.

4) Assessment Item Banks & Wizard Shell
   - Define 5 sub-assessment item banks (6 items each, reverse flags, version 1).
   - Build parent wizard shell (steps 1–5, autosave/resume, Likert 0–5 radio groups).

## Short-Term Roadmap (sequenced milestones)

Milestone 1 — Schema & Models (2–3 days)
- Migrations (examples):
  - 2025_11_XX_create_families_table
  - 2025_11_XX_create_children_table
  - 2025_11_XX_create_parents_table
  - 2025_11_XX_create_invites_table
  - 2025_11_XX_create_check_ins_table
  - 2025_11_XX_update_assessments_with_context
- Eloquent models + relationships:
  - Family hasMany Children, hasMany Parents, hasMany CheckIns; belongsTo Provider (User or Org).
  - Parent belongsTo User, belongsTo Family.
  - Child belongsTo Family.
  - Invite belongsTo Family; fields: email, role(parent_a|parent_b), token, dyad_code?, expires_at, used_at, created_by.
- Seed minimal data for local dev.

Acceptance:
- Migrations run clean locally; models expose relationships; policies scaffolded.

Milestone 2 — Provider Flows & Invites (2–3 days)
- Routes + Controllers:
  - Provider Families index/create/show.
  - Invite creation -> email with magic link token (Resend).
  - Invite accept -> account creation or link existing user; enforce single-use + expiry + dyad constraints.
- UI (Inertia/React):
  - Families list + create form; Family detail with status of Parents and Check-ins.

Acceptance:
- Provider can create a family, invite Parent A/B, and see invite statuses.
- Parent can accept invite and land in the correct family context after login.

Milestone 3 — Assessment Wizard (3–4 days)
- Content:
  - Define v1 item banks for: Self Attunement; Toward Partner; From Partner; Parent Reactivity; Child Reactivity.
  - 6 items each, reverse-score flags; versioned JSON source with import task.
- UI:
  - 5-step wizard with autosave; Likert 0–5 radio groups (horizontal on ≥1280, stacked ≤1024 per Figma notes).
  - Context selection for current Child if multiple; store assessment version used.

Acceptance:
- Parent completes all 5 sections; draft save/resume works; submission persists item-level and section scores.

Milestone 4 — Dyad Scoring Service + Tests (2 days)
- Add TriadScoringService (server-side): reliability weights (w1/w2), OCR, OPR1/OPR2, categories, disparities; clamps and NaN guards.
- Store outputs in scores JSON plus denormalized columns if needed for dashboard.
- Unit tests: symmetry, sway direction, clamping, snapshot geometry inputs.

Acceptance:
- Given sample inputs, outputs match spec; tests pass; persisted payload auditable.

Milestone 5 — Triad Visualization (2–3 days)
- React SVG component with sway, color rules, legend, a11y.
- Export: PNG/PDF via client-side render-to-image.

Acceptance:
- Results screen shows triad, weights, OCR/OPR chips, categories, and downloadable image.

Milestone 6 — Provider Dashboard & Check-ins (2–3 days)
- Provider dashboard lists Families; Check-ins with statuses (pending/sent/completed/expired).
- Create Check-in: generates assessment sessions for both parents; sends emails.

Acceptance:
- Provider triggers a Check-in; parents complete; dashboard updates with last results and status.

Milestone 7 — Security & Audit (2–3 days)
- MFA (email-only for MVP; SMS out of scope), audit logs, field encryption for invites PII.
- Row-level scoping across controllers; add policy tests.

Acceptance:
- MFA flow works; access limited correctly; audit entries emitted on key events.

## Proposed PR Breakdown
1. feat(db): families/children/parents/invites/check_ins + assessments context
2. feat(authz): policies + middleware for family scoping
3. feat(provider): families UI + invite flow (Resend email integration)
4. feat(content): item banks (v1) + import tasks
5. feat(parent): 5-step assessment wizard + autosave
6. feat(scoring): TriadScoringService + unit tests
7. feat(viz): triad SVG + export
8. feat(provider): dashboard + check-ins lifecycle
9. feat(security): MFA, audit logs, encryption

## Key Decisions Needed (PM/Owner)
- Transactional email: Resend (decided per Nov 7 email).
- MFA scope: email-only for MVP (decided; SMS deferred).
- Check-ins: manual send only or minimal cadence/reminders now?
- Multi-child: start with single active child per family or full multi-child from day one?
- Data migration: link any existing user-centric assessments into new family model or treat as historical only?
- Summary copy: deterministic only for MVP; LLM enrichment deferred.

## Implementation Notes
- Keep assessment item banks versioned; persist version per assessment.
- Server-side scoring endpoint for integrity; FE renders only.
- Use AGENTS.md commands and Dusk selectors (`dusk="..."`) in new UI.
- Storybook: ensure new components documented; keep Pages deployment up to date.
- Resend: add `RESEND_API_KEY` env var; encapsulate email sending behind a simple mailer service to allow future provider swap.

## Acceptance Checklist (mapped to spec)
- Families + invites + dyad code (spec §3) → done
- Five sub-assessments per parent; autosave/resume (spec §4) → done
- OCR/OPR + weights + categories (spec §5) → done
- Triad SVG + export (spec §14/§17) → done
- Provider dashboard + check-ins (spec §15/§16/§17) → done
- Security: scoping, audit, MFA (spec §2/§10–12/§17) → done
- Summary text feature flag (spec §6/§17) → done

## References
- Code: /Users/christopherdavid/code/tiara (AGENTS.md, routes/web.php, app/Services/TiaraScoringService.php)
- Specs: /Users/christopherdavid/code/tealdragon/phase2/spec.md
- Gap Plan: /Users/christopherdavid/code/tealdragon/phase2/phase2-gap-analysis-and-plan.md
- Figma notes: /Users/christopherdavid/.openagents/projects/tiara/figma-joe-convo.md
