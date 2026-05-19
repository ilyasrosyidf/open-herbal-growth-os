# Open Herbal Growth OS

**Open Herbal Growth OS** is an open-source digital marketing operating system for Indonesian herbal MSMEs, supplement sellers, wellness brands, and family-health commerce teams.

The project provides practical templates, calculators, SOPs, and lightweight tools to help small businesses build structured, measurable, and safer digital marketing systems without needing expensive enterprise software.

> Status: Early-stage public toolkit. This repository is designed to grow through real-world usage, documentation, templates, and community contributions.

---

## Why this project exists

Many small herbal and wellness businesses in Indonesia rely on marketplaces, affiliates, WhatsApp leads, TikTok Shop, Shopee, landing pages, and paid ads. However, most teams do not have a clear system for:

- calculating BEP, ROAS, ad cost, affiliate commission, and product margin;
- briefing affiliates and content creators consistently;
- building landing pages with clear educational structure;
- managing WhatsApp leads and customer service scripts;
- creating safer marketing copy without misleading health claims;
- documenting repeatable workflows that can be used by small teams.

This project turns those workflows into reusable open-source resources.

---

## What is inside

```text
open-herbal-growth-os/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── docs/
│   ├── ecosystem-impact.md
│   ├── project-charter.md
│   ├── marketing-operating-system.md
│   ├── safe-copywriting-guidelines-id.md
│   ├── affiliate-program-sop-id.md
│   └── data-privacy-whatsapp-leads-id.md
├── templates/
│   ├── affiliate-brief-template.md
│   ├── issue-based-content-brief.md
│   ├── landing-page-structure.md
│   ├── claims-risk-checklist.md
│   ├── whatsapp-cs-script.md
│   └── content-calendar-30-days.csv
├── calculators/
│   ├── marketplace-bep-calculator.html
│   ├── roas-formula.md
│   └── sample-assumptions.json
├── examples/
│   ├── sample-landing-page.html
│   ├── sample-affiliate-brief.md
│   └── sample-meta-ads-copy.md
└── src/
    └── bep_calculator.js
```

---

## Core modules

### 1. Marketplace BEP & ROAS calculator
A simple calculator to estimate required monthly revenue, orders, ad cost, affiliate commission, HPP, packing cost, platform fees, and profit.

### 2. Affiliate content brief system
Templates to brief TikTok Shop and Shopee affiliates with clearer angles, hooks, content structure, CTA, and reporting format.

### 3. Landing page framework
A reusable landing page structure for educational product funnels: hero section, problem education, product explanation, testimonials, FAQ, and CTA.

### 4. Safer herbal copywriting checklist
A practical checklist to reduce risky overclaims and help teams write more responsible educational copy.

### 5. WhatsApp lead handling workflow
Scripts and SOP examples for customer service teams handling leads from landing pages and paid ads.

---

## Quick start

### Option 1: Use the templates
Open the `templates/` folder and copy the files you need for your own business workflow.

### Option 2: Use the calculator in browser
Open this file in your browser:

```text
calculators/marketplace-bep-calculator.html
```

### Option 3: Run the JavaScript CLI calculator

```bash
node src/bep_calculator.js
```

---

## Who can use this

This project may be useful for:

- Indonesian herbal MSMEs;
- supplement and wellness product sellers;
- TikTok Shop and Shopee sellers;
- affiliate marketing managers;
- paid ads teams;
- small customer service teams;
- educators and consultants helping MSMEs adopt digital marketing systems.

---

## Responsible use note

This project is not medical advice, legal advice, or regulatory advice. Herbal, supplement, and health-related marketing should follow applicable laws, platform policies, and responsible communication standards. Avoid misleading claims, disease-cure claims, fake testimonials, and unsafe health promises.

---

## Roadmap

- [ ] Add more calculator presets for Shopee, TikTok Shop, Meta Ads, and Google Ads
- [ ] Add Indonesian-language documentation for each module
- [ ] Add CSV import/export for calculator scenarios
- [ ] Add affiliate performance tracking template
- [ ] Add landing page examples for multiple niches
- [ ] Add campaign planning dashboard
- [ ] Add community case studies from MSMEs

---

## Contributing

Contributions are welcome. You can improve templates, add calculators, translate documentation, fix typos, or share anonymized examples from real MSME workflows.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for details.

---

## License

This project is released under the MIT License. See [`LICENSE`](LICENSE).
