# Product Requirements Document

## Ancient Earth School of Natural Building — Website Migration

**Version:** 1.0
**Date:** 2026-03-11
**Owner:** Saad Adadow
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose

Migrate the existing Squarespace website at [ancientearthbuilding.com](https://ancientearthbuilding.com/) to a self-hosted, self-managed static site. The goal is to eliminate the Squarespace subscription, give the owner full control over content and code, and provide a non-technical content editor (Eli Adadow) with a simple dashboard to manage the calendar and gallery.

### 1.2 Background

The current site is built on Squarespace and managed by Saad Adadow on behalf of Eli Adadow, founder of Ancient Earth School of Natural Building. The site promotes natural building workshops, consulting services, and community education on Whidbey Island, WA. Content updates are infrequent except for the events calendar.

### 1.3 Success Criteria

- All existing pages and content are fully migrated
- All existing blog posts are preserved and accessible at their original URLs
- Eli can add/edit events and upload gallery photos without writing code
- Contact form forwards submissions to ancientearth@whidbey.com with spam protection
- Site is live on the existing domain with no disruption to visitors
- Hosting cost is $0/month (GitHub Pages free tier)

---

## 2. Scope

### 2.1 In Scope (v1)

- Full visual replication of the existing site design
- Migration of all existing content (pages, blog posts, gallery images)
- Matching URL structure to preserve SEO and shared links
- CMS dashboard for non-technical content editing (calendar + gallery)
- Contact form with spam protection forwarding to email
- Domain transfer away from Squarespace before subscription cancellation
- GitHub Pages deployment with custom domain

### 2.2 Out of Scope (v1)

- Redesign or branding changes
- Online registration or payment processing
- Third-party integrations (Eventbrite, Mailchimp, Stripe, etc.)
- Multi-language support
- E-commerce

---

## 3. Pages & URL Structure

All existing URLs must be preserved to maintain SEO value and ensure existing shared links continue to work.

| Page       | URL             | Notes                              |
| ---------- | --------------- | ---------------------------------- |
| Home       | `/`             | Hero, tagline, CTAs                |
| Offerings  | `/offerings`    | Workshop descriptions + consulting |
| Calendar   | `/calendar`     | Upcoming events — edited by Eli    |
| Gallery    | `/gallery`      | Photo grid — photos uploaded by Eli|
| About      | `/about`        | Eli's bio, mission, philosophy     |
| Blog Index | `/blog`         | Index of all posts                 |
| Blog Post  | `/blog/[slug]`  | Individual post pages              |
| Contact    | `/contact`      | Contact form                       |

---

## 4. Content Requirements

### 4.1 Static Pages

The following pages have largely fixed content that rarely changes:

- **Home**: Hero image, tagline ("Emboldening ourselves to live on, in and with the earth"), two CTAs ("Learn More" → /offerings, "Find Out How" → /calendar)
- **Offerings**: Four workshop descriptions (Clay Oven, Basics of Natural Building, Lite-Straw Clay, Clay Oven Cooking Class), consulting section (free initial consultation), discount policy (10% for carpooling/biking, 10% for bringing a friend)
- **About**: Eli's biography, philosophy, background story, school mission

### 4.2 Calendar of Events

- List of upcoming workshops with: title, date, description, location, and a "Contact us to sign up" CTA
- Eli must be able to add, edit, and delete events using a visual CMS dashboard — no coding required
- Events displayed in chronological order

### 4.3 Gallery

- Grid of project photos
- Eli must be able to upload new photos via the CMS dashboard
- All existing gallery images are available for export from Squarespace
- Optional: photos grouped by project or category

### 4.4 Blog

- 9 existing posts to migrate from Squarespace (listed below)
- Display: title, date, author, body text, photos
- New posts can be authored via the CMS dashboard
- Integration with an external platform (Medium or Substack) is acceptable as an alternative for future posts

**Existing blog posts to migrate:**

| Title                                                       | Date         | Slug                                  |
| ----------------------------------------------------------- | ------------ | ------------------------------------- |
| Recent article to Tiny house blog site                      | Feb 6, 2024  | `recent-article-to-tiny-house-blog-site` |
| 2023 has been a busy summer...                              | Jul 23, 2023 | `2023-busy-summer`                    |
| Summer 2022 Earthen hermitage build into a hill             | Jan 8, 2023  | `summer-2022-earthen-hermitage`       |
| Clay pizza oven build at the Edmonds community college garden | Jul 20, 2022 | `clay-pizza-oven-edmonds`           |
| Pizza oven at the Whidbey Institute                         | Jun 19, 2022 | `pizza-oven-whidbey-institute`        |
| Langley Community Center/Ancient Earth Campus               | Mar 7, 2022  | `langley-community-center-campus`     |
| Spring!                                                     | Feb 21, 2022 | `spring`                              |
| GoodCheer oven project                                      | Jun 23, 2020 | `goodcheer-oven-project`              |
| Community activities for a sustainable future               | Jun 17, 2020 | `community-activities-sustainable-future` |

### 4.5 Contact Form

- Fields: Name, Email, Message
- Spam protection: hCaptcha or Formspree's built-in filtering
- Submissions forwarded to: ancientearth@whidbey.com
- Confirmation message shown to user after submission

---

## 5. User Roles

| Role               | Who          | Capabilities                                                         |
| ------------------ | ------------ | -------------------------------------------------------------------- |
| Admin / Developer  | Saad Adadow  | Full site access — code, content, deployment, CMS admin              |
| Content Editor     | Eli Adadow   | CMS dashboard only — add/edit events, upload gallery photos, blog    |

**Note:** Saad's GitHub account will serve as the admin account initially. Eli will create a separate GitHub account to be added as a collaborator with restricted CMS-only access when ready.

---

## 6. Design Requirements

- **Visual fidelity**: Replicate the existing Squarespace site as closely as possible for v1 — no redesign
- **Responsive**: Mobile-friendly layout matching current behavior
- **Branding**: Use existing color palette, typography, and logo
- All assets (logo, hero images, gallery photos) must be exported from Squarespace before migration

---

## 7. Technical Architecture

### 7.1 Recommended Stack

| Layer                | Tool                                                  | Rationale                                                                 |
| -------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------- |
| Static Site Generator | [Astro](https://astro.build/)                        | Modern, component-based, GitHub Pages compatible, good learning curve     |
| CMS (visual editor)  | [Decap CMS](https://decapcms.org/)                   | Free, open source, connects to GitHub, visual dashboard at `/admin`       |
| Form handling        | [Formspree](https://formspree.io/)                   | Free tier, forwards to any email, includes spam filtering                 |
| Hosting              | [GitHub Pages](https://pages.github.com/)            | Free, custom domain support, familiar tooling                             |
| Domain registrar     | [Cloudflare](https://www.cloudflare.com/products/registrar/) or [Namecheap](https://www.namecheap.com/) | Transfer domain here before canceling Squarespace |

### 7.2 CMS Setup (Decap CMS)

Eli accesses `/admin` on the live site to log in via GitHub OAuth. No separate app or tool needed.

CMS collections:

- **Events** (calendar): title, date, description, location, CTA link
- **Gallery**: image upload, caption, optional project tag
- **Blog Posts**: title, date, author, body (rich text editor), images

Changes made via the CMS are committed to the GitHub repo, automatically triggering a site rebuild and deploy via GitHub Actions.

### 7.3 Hosting & Domain

- Site hosted on GitHub Pages from the `main` branch
- Custom domain: `ancientearthbuilding.com`
- HTTPS enforced via GitHub Pages' built-in SSL (Let's Encrypt)
- DNS: A records and/or CNAME pointing to GitHub Pages IPs

---

## 8. Non-Functional Requirements

- **Performance**: Pages load in under 3 seconds on a standard connection
- **Accessibility**: Basic WCAG 2.1 AA compliance (alt text on images, keyboard navigation)
- **SEO**: Preserve existing URL structure; include meta titles and descriptions on all pages
- **Security**: HTTPS enforced; no secrets committed to the repository; spam protection on contact form
- **Maintainability**: Saad deploys changes via `git push`; Eli updates content via CMS dashboard without touching code

---

## 9. Migration Plan

### Step 1 — Export from Squarespace

- Download all images (gallery, blog, hero)
- Copy all page text and blog post content
- Export blog posts as XML or manually copy to Markdown files

### Step 2 — Transfer the domain (CRITICAL — do this before canceling Squarespace)

> **Warning:** The domain `ancientearthbuilding.com` is currently registered through Squarespace. If you cancel Squarespace before transferring the domain, you risk losing it.

- Unlock the domain in Squarespace settings
- Initiate transfer to a new registrar (recommended: Cloudflare Registrar — charges at-cost, no markup)
- Wait for transfer to complete (typically 5–7 days)
- Do not cancel Squarespace until the transfer is confirmed

### Step 3 — Set up repository

- Create a GitHub repository for the project
- Configure GitHub Pages on the `main` branch
- Set up GitHub Actions for automated Astro builds

### Step 4 — Build static site

- Scaffold Astro project
- Implement all pages matching the existing design
- Add Decap CMS configuration (`/public/admin/`)

### Step 5 — Migrate content

- Convert blog posts to Markdown files in the repo
- Add gallery images to the repo or a connected image host
- Populate events and other CMS-managed content

### Step 6 — Configure contact form

- Set up Formspree form pointing to <ancientearth@whidbey.com>
- Enable spam filtering in Formspree dashboard

### Step 7 — Test

- Review all pages for visual accuracy
- Test contact form end-to-end
- Test Eli's CMS login and editing flow (add event, upload photo, write post)
- Test on mobile

### Step 8 — DNS cutover

- Update DNS records at new registrar to point to GitHub Pages
- Enable custom domain in GitHub Pages settings
- Confirm HTTPS is active

### Step 9 — Deactivate Squarespace

- Confirm new site is fully live and working
- Cancel Squarespace subscription

---

## 10. Open Questions

- [ ] Does Eli have a GitHub account yet, or does one need to be created?
- [ ] Which registrar should the domain be transferred to? (Cloudflare Registrar recommended)
