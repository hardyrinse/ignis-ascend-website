# Ignis Ascend — Website Architecture
Revision 2.1 | December 2026 | Approved for phased implementation; publication gates retained

## Stack and boundaries
Next.js App Router, TypeScript, Tailwind CSS with custom design tokens. Structured local content initially; no CMS, database, authentication or component library unless justified. Inspect the existing repository, package versions and conventions before changing anything. Preserve existing work and standard framework filenames. Hosting choice remains open.

## Approved sitemap (D-027)
Home, Services, Solutions, Industries (route `/sectors`), Experience, About, Contact. The logo links to Home. Nine divisions belong under Services, not top-level navigation. Partnerships, Insights and Careers are future candidates, not launch requirements. French labels may be reviewed during implementation.

## Repository target
The following is the approved target incorporating the corporate update. Actual files should be created only when used.

```text
ignis-ascend-website/
├── app/
│   └── [locale]/
│       ├── layout.tsx
│       ├── page.tsx
│       ├── about/page.tsx
│       ├── services/
│       │   ├── page.tsx
│       │   └── [slug]/page.tsx
│       ├── solutions/page.tsx
│       ├── sectors/page.tsx
│       ├── experience/page.tsx
│       └── contact/page.tsx
├── components/
│   ├── layout/ (Header, Navigation, LanguageSwitcher, Footer)
│   ├── ui/ (Button, Container, SectionHeading, Link)
│   ├── sections/ (Hero, StatementSection, CapabilityList,
│   │   SectorGrid, ProcessSteps, EvidenceSection, PeopleSection, CTASection)
│   └── content/ (CapabilityCard, SectorCard, ExperienceCard)
├── content/
│   ├── en/ (site.ts, navigation.ts, capabilities.ts, sectors.ts,
│   │   experience.ts, pages/)
│   └── fr/ (same structure)
├── lib/ (utils.ts, metadata.ts, i18n.ts)
├── styles/globals.css
├── public/ (images/, icons/, fonts/)
├── docs/ (seven reference documents)
├── tests/
├── AGENTS.md
├── CODEX_INITIAL_PROMPT.md
├── README.md
├── package.json
├── tsconfig.json
└── next.config.ts
```

Root locale negotiation: use the request interception convention supported by the installed Next.js version (middleware/proxy as appropriate) or an equivalent server-side redirect. The locale layout may serve as the root layout with `<html lang>` and `<body>`; do not blindly add a second root layout. This is an approved technical refinement (D-029) to the earlier tree to ensure correct document language. Confirm against installed framework version. Avoid speculative directories.

## Localization
Explicit `/en` and `/fr` routes; same page code and shared components. On unlocalized entry, prefer persisted explicit choice, then browser Accept-Language (supported preferences), then English. Explicit localized URL takes precedence over stored preference. Geography is not required. Manual EN | FR switch preserves equivalent page and persists choice using a cookie; no flags. Unsupported locales return a suitable not-found response. Localized metadata, canonical URLs, hreflang, sitemap and document language. French content must be idiomatic and reviewed, not literal machine translation. Shared stable IDs link corresponding records and routes. Keep legal names unchanged.

## Component and content boundaries
Layout components are shared; UI primitives handle interaction and styling; sections compose page narratives; content components render domain entities. Localized data flows into components, not hardcoded copy. Keep existing component names until a real need justifies renaming; CapabilityList can render approved service divisions. Use editorial lists rather than forcing cards. Use server components by default and client components only for necessary interaction. Keep private readiness/evidence records out of public bundles.

## Quality and operations
Semantic markup, keyboard navigation, visible focus, contrast, reduced motion, responsive layouts, optimized local imagery, minimal JS. Validate locale links and metadata. Contact submission requires an approved destination, server-side validation, spam protection and privacy handling; do not simulate success. No secrets in source control. Use environment variables for integrations. Add tests for locale behavior, navigation, content integrity and critical flows. Document setup and deployment in README.
