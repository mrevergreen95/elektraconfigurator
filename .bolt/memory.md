# Project memory

## Product intent & audience

- Showcase- en leadgeneratie-platform **ElektraConfigurator** voor het vervangen en uitbreiden van groepenkasten (1-fase & 3-fase NEN 1010 met zegelrecht) en het leveren/installeren van slimme laadpalen voor thuis en zakelijk/lease in Nederland.
- Doel: hoog-converterende interactieve 2.5D visuele productconfigurator in de Hero op desktop en mobiel, gekoppeld aan de bestaande Webdash Cloudflare Worker lead-router, WhatsApp-bevestiging en telefoonknoppen.
- Twee visuele configurator-flows:
  1. **Flow A — Groepenkast samenstellen** (op `/configurator/meterkast-bg-hout.webp` en `/configurator/meterkast-bg-modern.webp`): huidige situatie → gewenste aansluiting (3-fase, 1-fase voorbereid op 3-fase, 1-fase, controle via foto) → aantal gewone groepen (4–6, 7–8, 10–12, 14–16+ dubbele kast) → zware verbruikers (inductie, laadpaal-groep, zonnepanelen, warmtepomp, thuisbatterij, reservegroep) → merkvoorkeur (Hager Vision, ABB Hafonorm, Eaton Holec, EMAT KEMA-KEUR) → extra beveiliging & werkzaamheden (SPD overspanningsbeveiliging, DIN-rail stopcontact, beltrafo, Perilex keukenlijn, aarding & NEN 1010 meetrapport) → overzicht, termijn, meterkast-foto upload & V17 contact.
  2. **Flow B — Laadpaal & Meterkast** (op `/configurator/laadpaal-bg-rood.webp` en `/configurator/laadpaal-bg-donker.webp` met vaste oprit-vloerlijn exact op `y = 370` in `viewBox="0 0 800 450"`): type laadoplossing (thuis 11/22kW, zakelijk/lease met verrekening, eigen laadpaal installeren) → montageplek (wandmontage gevel vs. vrijstaande laadzuil), vaste kabel vs. socket & kleur → kabellengte & graafwerk vanaf meterkast (tot 5m, 5–15m, 15–30+m) → meterkast-aanpassing & Dynamic Load Balancing (P1 slimme meter, UTP-datakabel, RVS kabelhouder) → overzicht, termijn, foto-upload & V17 contact.
  3. **Snel-kaart**: 24/7 stroomstoring, spoed of direct foto van huidige meterkast meesturen.

## Technical guardrails

- Stack: Astro v5 + Tailwind CSS v4 (`@tailwindcss/vite`), pure Vanilla JS & parametrische 2.5D SVG over `16:9` WebP achtergronden in `public/configurator/`.
- Prijzen geregeld via `company.showConfiguratorPrices` in `src/lib/data.ts` (standaard `false` voor B2B-demo's, volledig werkende bandbreedteberekening wanneer `true`), en laadpaal-tegel schakelbaar via `company.enableLaadpaalFlow` (standaard `true`).
- Behoud de Webdash webhook payload (`portal_url`, `address`, `straat`, `fax_number` honeypot, Canvas foto-compressie, 3-bloks progressive disclosure en directe WhatsApp samenvatting op het bedanktscherm).
