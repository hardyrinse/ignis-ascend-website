# Ignis Ascend — Website Content
Revision 2.1 | December 2026 | Approved for phased implementation; publication gates retained

## Content authority and model
Corporate reference §§1–8 governs facts and taxonomy. Homepage direction is approved under D-028; remaining public copy and final translations require editorial and publication review. English and French are equal; use shared stable IDs and separate locale files. Keep internal readiness and evidence registers private. Do not automatically publish the master catalogue.

| Entity | Fields |
|---|---|
| Site | legalName, brand, tagline, overview, approved contact/presence, CTA labels, metadata |
| Division | id, slug, title, summary, overview, approved service categories, outcomes, related sector/solution IDs, CTA |
| Service | id, divisionId, title, summary, approved scope, related IDs |
| Solution | id, slug, title, problem, approach, outcomes, delivery type, related division/sector IDs |
| Sector | id, slug, title, context, representative applications, related IDs |
| Experience | id, title, client (if approved), location, dates, scope, deliverables, verified outcomes, approved media, related IDs |
| Page | title, metadata, ordered sections, CTA |

Internal register: readiness (Established, Delivery-ready, Partner-enabled, Under development, Strategic opportunity, Unverified), evidence, resources, partners, jurisdictional requirements, publication approval, reviewer/date. Default unverified. Only approved public records enter localized content. Proposed products must not appear as available products. Validate unique IDs, locale parity, links and publication gates.

## Homepage narrative
Retain the established narrative: Idea → Capability → Context → Method → Evidence → People → Conversation. The following bilingual copy is a working editorial draft, not final translation approval.

| Section | English | Français |
|---|---|---|
| Hero headline | Technology should make important things work better. | La technologie doit améliorer le fonctionnement de ce qui compte. |
| Hero support (updated) | Ignis Ascend brings together technology, innovation and professional expertise to help organisations modernise operations, strengthen essential systems and create new opportunities. | Ignis Ascend associe technologie, innovation et expertise professionnelle pour aider les organisations à moderniser leurs activités, renforcer les systèmes essentiels et créer de nouvelles opportunités. |
| Idea | Technology is a means, not the end. | La technologie est un moyen, pas une fin. |
| Idea support | We start with the problem, the people affected and the system that needs to work better. Technology, data and human expertise become tools for making that improvement possible. | Nous partons du problème, des personnes concernées et du système à améliorer. La technologie, les données et l’expertise humaine sont les moyens de rendre cette amélioration possible. |
| Services heading (updated) | Integrated capabilities. One practical purpose. | Des expertises complémentaires au service de résultats concrets. |
| Sectors | Technology can change what is possible in very different places. | La technologie ouvre de nouvelles possibilités dans des contextes très différents. |
| Method | Start with the problem. Build what is useful. | Partir du problème. Construire des solutions utiles. |
| Experience | What we've been working on. | Nos réalisations. |
| People | Technology is built by people. | La technologie se construit grâce aux personnes. |
| People principle | Build capability, not dependency. | Renforcer les capacités, plutôt que créer une dépendance. |
| Closing | Have a problem worth solving? | Un défi à relever ? |
| Closing support | Tell us what you're trying to improve, build or make possible. | Parlons de ce que vous souhaitez améliorer, construire ou rendre possible. |
| Primary CTA | Start a conversation | Parlons de votre projet |

Hero secondary CTA: Explore our services / Découvrir nos services. Brand tagline IGNITE TRANSFORMATION remains distinct from the editorial headline; French adaptation requires approval.

## Nine divisions — proposed public labels and summaries
These are catalogue summaries for review, not proof of operational readiness. Use exact slugs from corporate reference §2. Publish only approved scopes.

| ID | English | Français | Scope summary (EN / FR) |
|---|---|---|---|
| 01 | Computer Systems & IT Infrastructure Solutions | Systèmes informatiques et infrastructures IT | Computing, servers, storage, equipment and support / Postes de travail, serveurs, stockage, équipements et assistance. |
| 02 | Software Engineering & Digital Solutions | Ingénierie logicielle et solutions numériques | Applications, platforms, enterprise systems and integration / Applications, plateformes, systèmes de gestion et intégration. |
| 03 | Networking, Cloud Computing & Cybersecurity | Réseaux, cloud et cybersécurité | Connectivity, cloud infrastructure, security and resilience / Connectivité, infrastructures cloud, sécurité et résilience. |
| 04 | Artificial Intelligence, Data & Emerging Technologies | Intelligence artificielle, données et technologies émergentes | AI, analytics, data engineering and emerging technology / IA, analyse et ingénierie des données, technologies émergentes. |
| 05 | Business Process Outsourcing & Managed Business Services | Externalisation des processus métiers et services opérationnels | Administrative operations, data services, AI training data and language services / Opérations administratives, services de données, données d’entraînement pour l’IA et services linguistiques. |
| 06 | Professional Training, Education & Capacity Development | Formation professionnelle, éducation et renforcement des capacités | Technical, digital and professional skills, TVET and learning systems / Compétences techniques, numériques et professionnelles, EFTP et systèmes d’apprentissage. |
| 07 | Business Consulting & Strategic Advisory | Conseil aux organisations et accompagnement stratégique | Strategy, organisational improvement, digital transformation and governance / Stratégie, amélioration organisationnelle, transformation numérique et gouvernance. |
| 08 | Project Management & Technical Assistance | Gestion de projets et assistance technique | Programme design, implementation support, quality and evaluation / Conception de programmes, appui à la mise en œuvre, qualité et évaluation. |
| 09 | Digital Commerce, Media & Communication Solutions | Commerce numérique, médias et communication | Commerce, branding, marketing and multimedia / Commerce, identité de marque, marketing et multimédia. |

Use primary division ownership and cross-links for overlapping offerings (e.g. AI annotation in division 05 linked to division 04; network installation in 01 linked to 03). No duplicate service pages. ETP3 is a defined training programme; verify current availability before publishing dates/prices. No authorised certification claims.

## Method copy
- Understand / Comprendre: understand the problem, people, existing system and context / Comprendre le problème, les personnes concernées, le système existant et son contexte.
- Design / Concevoir: combine appropriate technology, data, people and processes / Associer les technologies, les données, les compétences et les processus adaptés.
- Implement / Mettre en œuvre: build, integrate and support solutions for real operating environments / Développer, intégrer et accompagner des solutions adaptées aux conditions réelles d’utilisation.
- Strengthen / Renforcer: improve, adapt and transfer capacity / Améliorer, adapter et renforcer les capacités pour inscrire les résultats dans la durée.

## Page specifications — launch scope
| Page | Content and layout direction |
|---|---|
| Home | Follow Design DNA homepage composition; approved services only; omit unverified evidence; CTA and bilingual header/footer. |
| Services | Intro, numbered division list, related outcomes and enquiry CTA. Division detail: overview, approved categories, challenges, sectors, approach, related services and CTA. |
| Solutions | Integrated client outcomes; distinguish custom, third-party, sourced and proprietary offerings. No proposed product represented as available. |
| Industries (route `/sectors`) | Editorial landscape grouped by essential systems, economic opportunity and enabling systems. Corporate reference §4 supplies application contexts, not proven experience. |
| Experience | Selected verified corporate assignments; editorial list and optional detail later. No fabricated testimonials, metrics or logos. |
| About | Corporate overview, mission/vision/values, delivery model, people and verified presence. No invented staff or credentials. |
| Contact | Enquiry CTA, approved contact channels and form only when backend/destination/privacy requirements are confirmed. |

Detailed non-homepage layouts and final copy remain iterative deliverables. Do not add Partnerships, Insights or Careers to launch navigation without approval.

## Evidence and assets
Management identifies GIZ/CNRF, AIGIT, CAEED, APA Group and GADG as corporate contractual references. Verify scope, dates, values, deliverables, completion and publication permission before use. Do not publish internal reference lists or individual staff experience as corporate assignments. Use real approved assets; no fake project imagery. If no approved evidence exists, omit the experience list from the homepage and keep any development placeholder private.

## Publication checklist
Approve EN/FR copy, service readiness, product status, corporate presence/contact details, client permissions, image rights and regulatory claims. Check locale parity, CTA destinations and metadata. Do not invent missing facts. Keep the corporate reference internal.
