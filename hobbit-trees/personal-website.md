# HOBBIT: Build a Personal Website

**Goal**: Create and deploy a personal website showcasing your portfolio and blog
**Created**: 2026-05-10
**Status**: in-progress

---

## [1] Planning and Design

**Type**: composite
**Expected output**: Complete design spec with page layout, color scheme, typography, and component inventory
**Dependencies**: none
**Status**: complete

**Description**:
Before writing any code, define the visual direction and content structure. This prevents rework later.

**Sub-nodes**: [1.1], [1.2], [1.3]

---

## [1.1] Define Site Structure

**Type**: atomic
**Expected output**: A sitemap listing all pages (Home, About, Portfolio, Blog) with their primary purpose
**Dependencies**: none
**Status**: complete

**Description**:
A personal site needs clear navigation. Know the pages and their hierarchy before designing.

**Execution**:
Write the sitemap: Home (/), About (/about), Portfolio (/portfolio), Blog (/blog). Each page gets a one-sentence purpose statement.

---

## [1.2] Choose Design System

**Type**: atomic
**Expected output**: Selected design framework with a custom color scheme and typography choices documented
**Dependencies**: [1.1]
**Status**: complete

**Description**:
Use an existing design system to move fast. Customize only the surface-level tokens.

**Execution**:
Evaluate: Tailwind CSS vs styled-components. Select Tailwind. Define custom colors and fonts.

---

## [2] Development

**Type**: composite
**Expected output**: Fully functional website with all planned pages rendering correctly
**Dependencies**: [1]
**Status**: in-progress

**Sub-nodes**: [2.1], [2.2], [2.3], [2.4], [2.5]

---

## [2.1] Set Up Project

**Type**: atomic
**Expected output**: Initialized Next.js project with Tailwind CSS configured and running locally
**Dependencies**: [1.2]
**Timeout**: 30 minutes
**Status**: complete

**Description**:
Foundation first. Get the project scaffolded and confirmed working.

**Execution**:
npx create-next-app@latest personal-site --typescript --tailwind --eslint. cd personal-site && npm run dev. Verify localhost:3000 loads.

---

## [2.2] Build Home Page

**Type**: atomic
**Expected output**: Home page with hero section, brief intro, and links to all other pages
**Dependencies**: [2.1]
**Timeout**: 2 hours
**Status**: complete

**Description**:
The home page is the first impression.

**Execution**:
Create app/page.tsx. Add hero with name, tagline, and CTA buttons linking to Portfolio and Blog.

---

## [2.3] Build About Page

**Type**: atomic
**Expected output**: About page with bio, skills list, and contact information
**Dependencies**: [2.2]
**Timeout**: 1 hour
**Status**: in-progress

**Description**:
About page establishes credibility.

**Execution**:
Create app/about/page.tsx. Add: headshot, bio, skills grid, contact links.

---

## [2.4] Build Portfolio Page

**Type**: atomic
**Expected output**: Portfolio page with project cards
**Dependencies**: [2.3]
**Timeout**: 2 hours
**Status**: pending

**Execution**:
Create app/portfolio/page.tsx. Map projects to cards with image, title, description, tech stack, link.

---

## [2.5] Build Blog System

**Type**: composite
**Expected output**: Blog page listing posts and individual post pages
**Dependencies**: [2.4]
**Status**: pending

**Sub-nodes**: [2.5.1], [2.5.2]

---

## [2.5.1] Blog Listing Page

**Type**: atomic
**Expected output**: Blog page listing all posts with title, date, excerpt
**Dependencies**: [2.4]
**Timeout**: 1 hour
**Status**: pending

**Execution**:
Create app/blog/page.tsx. Define sample posts, display in a list.

---

## [2.5.2] Individual Post Page

**Type**: atomic
**Expected output**: Post page rendering markdown with proper typography
**Dependencies**: [2.5.1]
**Timeout**: 2 hours
**Status**: pending

**Execution**:
Install next-mdx-remote. Create dynamic route for posts. Render markdown with prose styles.

---

## [3] Deployment

**Type**: composite
**Expected output**: Live website at a public URL with no console errors
**Dependencies**: [2]
**Status**: pending

**Sub-nodes**: [3.1], [3.2]

---

## [3.1] Deploy to Vercel

**Type**: atomic
**Expected output**: Production build on Vercel with auto-deploy on git push
**Dependencies**: [2.5.2]
**Timeout**: 15 minutes
**Status**: pending

**Execution**:
Connect GitHub repo to Vercel. Trigger first deploy. Verify production URL.

---

## [3.2] Configure Custom Domain

**Type**: atomic
**Expected output**: Site at your custom domain with valid SSL
**Dependencies**: [3.1]
**Timeout**: 30 minutes
**Status**: pending

**Execution**:
Add domain in Vercel. Update DNS. Verify SSL.
