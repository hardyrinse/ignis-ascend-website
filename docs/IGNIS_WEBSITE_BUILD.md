# Ignis Ascend — Codex Build Brief
Revision 2.1 | December 2026 | Approved for phased implementation; publication gates retained

## Instructions and authority
Read all seven documents in docs/ before implementation. Corporate reference controls corporate facts and catalogue; Context controls strategy; Architecture controls technical structure; Design DNA controls visual rules; Content controls public messaging and models; Decisions controls approval status. If sources conflict, report the conflict and request a decision rather than silently inventing a resolution. Pending proposals are not authorisation. Keep internal documentation private; never serve docs/ as public assets.

## Initial Codex task
Inspect repository, current branch, git status, package versions, existing routes/components, assets and scripts. Report what exists, conflicts with the target, dependencies and proposed first changes. Do not overwrite existing work, delete files, upgrade major dependencies, publish or deploy without approval. If repository is empty, propose initialization using approved stack. Work in small reviewable changes.

## Milestones
| Milestone | Deliverable | Acceptance gate |
|---|---|---|
| M1 | Repository audit and foundation | Build/lint/typecheck scripts, README, approved stack, no destructive changes |
| M2 | Tokens, typography, UI primitives | Manrope, palette, spacing, responsive container, buttons/links, accessible focus |
| M3 | Locale routing and shared shell | EN/FR, root negotiation, persistent switch, correct html lang, header/footer, approved nav |
| M4 | Homepage | Approved narrative, real/diagram assets, responsive bilingual preview, no unverified claims |
| M5 | Services and Solutions | Approved sitemap; approved public scopes and integrated outcomes |
| M6 | Sectors | Contexts and related offerings, no unsupported specialization |
| M7 | Experience | Verified references only; publication gate |
| M8 | About | Correct legal identity, approved presence and delivery model |
| M9 | Contact | Approved channels, real validated submission if enabled |
| M10 | QA and deployment | Accessibility, performance, SEO, security, content review and explicit deployment approval |

D-027–D-031 are approved. M1 begins with an audit and plan; M2–M4 follow in order after milestone review. Final public copy and service readiness remain publication gates, not blockers to foundational engineering. Do not build speculative future features. Iterate with user and ChatGPT after each preview.

## Acceptance criteria
- Production build, typecheck, lint and applicable tests pass; report actual commands and failures.
- Shared components, localized content and stable IDs; no unnecessary duplication.
- EN/FR deep links, preference persistence, unsupported locale handling, correct metadata and document language.
- Desktop/tablet/mobile layouts tested, including long French strings; no horizontal overflow or inaccessible controls.
- Semantic headings, keyboard navigation, visible focus, reduced motion, WCAG AA contrast checks; manual checks supplement automation.
- Optimized imagery, minimal client JS, no fake assets or unsupported marketing claims.
- No exposed secrets or private corporate/evidence records; no simulated form success.
- Report changed files, decisions, screenshots/preview instructions, test results, blockers and next recommended milestone.

## Initial handover prompt
Read docs/ in full. Treat the master corporate reference as internal and follow the approval status in DECISIONS.md. Audit the repository and propose a minimal M1 implementation plan. Identify any conflicts, missing assets or decisions. Preserve existing work and do not deploy. Once the plan is approved, implement M1 and report actual validation results. Do not start later milestones or invent content without approval.
