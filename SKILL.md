---
name: "Site Discovery & Architecture"
description: "Scope and architect a website before design or code: intake, existing-site audit, platform choice, sitemap, template map, content and commerce data model, non-functional budgets, and risk log. Use at the start of any new site, redesign, CMS migration, or store build."
license: MIT
compatibility: OpenCode, Claude Code, Codex, Cursor
metadata:
  version: "1.0.0"
  skill: "site-discovery-architecture"
  part: "01/13 — Website Builder Skills"
  tags: "discovery, architecture, sitemap, cms, wordpress, woocommerce, migration"
---

# Site Discovery & Architecture

Turn a vague request ("I need a website") into a buildable brief: scope, sitemap, template map, content model, commerce model, platform choice, budgets, and risks. Do this **before** design or code; it prevents most rework.

## When to use this skill

- Starting a new site, store, portfolio, or landing site.
- Redesigning or migrating an existing site.
- Converting a static HTML site into WordPress or another CMS.
- Choosing between static, classic WordPress, block theme, WooCommerce, Shopify, or headless.
- Estimating scope, timeline, or risk for a proposal.

## Operating principles

1. Ask only what changes the build. Inspect the project first; infer the rest.
2. Choose the simplest platform that satisfies real requirements — not the most impressive one.
3. Write down what is out of scope with the same care as what is included.
4. Name risks and owners; "unknowns" are not a plan.
5. End with a one-page brief a client can approve.

## Workflow

### 1. Intake

Cover four areas: **business** (primary conversion, success metric, maintenance owner, deadline), **audience/content** (language, direction, pages, content types, regulated products), **technical** (hosting, domain, integrations, SEO migration, security/compliance), and **brand** (logo, colors, typography, references, dark/light).

### 2. Audit an existing site

Inventory URLs, templates, content types, taxonomies, products, media, menus, scripts, redirects, and analytics. Test the primary flow on a real phone and with keyboard only. Record baseline Core Web Vitals, page weight, and dependency count. Map old URLs to new URLs.

### 3. Choose the platform

- **Static** — brochure site, no editor, maximum speed.
- **Classic WordPress theme** — bespoke design, client edits content.
- **Block theme** — non-technical editors need layout control.
- **WooCommerce / Shopify** — real products, payments, shipping.
- **Headless** — multiple channels or complex integrations.
- **Child theme** — existing site needs a new look without losing data.

Read `references/discovery-and-architecture.md` for the decision table and trade-offs.

### 4. Produce architecture deliverables

1. Sitemap and template map.
2. Content model (post types, taxonomies, fields, relationships).
3. Commerce model (product types, attributes, variations, categories, coupons, shipping, tax, orders, currency).
4. URL/redirect map for migrations.
5. Integration map (provider, credential owner, sandbox/live, failure behavior).
6. Non-functional budgets (performance, accessibility, security, SEO, i18n).
7. Risk log and explicit out-of-scope list.

### 5. Define "done"

Write the definition of done for this specific project before work starts: which flows must work, which devices/themes/languages, which checks must pass, and what documentation ships.

## Key decision rules

- If the client edits content weekly, a CMS is cheaper than repeated edits. If not, static wins on speed and security.
- Use a maintained plugin for commodity features (SEO, forms, backups, cache). Write custom code only for the differentiator.
- Every plugin is a security, performance, and update liability.
- A redesign that loses URLs loses rankings. Always produce a redirect map.
- Do not promise live payments, email deliverability, or legal compliance from a theme build alone.

## Templates and references

| File | Use |
|---|---|
| `templates/project-brief.md` | Copy into the project and fill before design |
| `references/discovery-and-architecture.md` | Full intake questions, audit checklist, platform table, data model, budgets, exit gate |

## Output contract

Report: (1) platform choice and why, (2) sitemap/template map, (3) content/commerce model, (4) integrations and credential owners, (5) budgets, (6) risks and out-of-scope items, (7) next skill to run.

Do not start UI work until the brief has an explicit definition of done.
