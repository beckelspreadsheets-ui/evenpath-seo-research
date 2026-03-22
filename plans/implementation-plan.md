# EvenPath SEO Implementation Plan
**Created:** 2026-03-21
**Source:** Deep research report + Aquila blog audit + existing 25 blog posts
**Goal:** Dominate Tucson "we buy houses" long-tail SEO within 6 months

---

## Phase 1: Fix & Deploy the 25 Blog Posts (Priority: IMMEDIATE)
**Estimated time:** 3-4 hours | **Impact:** High | **Difficulty:** Low

We already have 25 Tucson-specific blog posts sitting in the vault. Aquila audited them and found 3 issues blocking deployment.

### 1A. Fix Contractions (Global Find-Replace)
- 22 of 25 posts use zero contractions ("do not" instead of "don't")
- Service pages use 16-32 contractions per page — blog posts should match
- **Action:** Script to find-replace across all 25 posts:
  - "do not" → "don't"
  - "does not" → "doesn't"  
  - "is not" → "isn't"
  - "cannot" → "can't"
  - "will not" → "won't"
  - "we have" → "we've" (contextual)
  - "you are" → "you're" (contextual)
  - "it is" → "it's" (contextual)
- **Manual pass after:** Keep formal forms in legal disclaimers
- **Agent:** Codex (scripted fix)

### 1B. Add Internal Cross-Links
- 18 of 25 posts only link to homepage CTA
- Each post should link to 2-3 related posts
- **Link map:**
  - Foreclosure ↔ Bankruptcy ↔ Behind on Taxes
  - Inherited Property ↔ Probate ↔ Out-of-State Owner
  - Divorce ↔ Downsizing ↔ Relocating
  - Code Violations ↔ Bad Foundation ↔ Mold ↔ Fire/Water Damage
  - Hoarder Home ↔ Code Violations ↔ Failed Flip
  - Landlord/Rental ↔ Tenant Won't Leave ↔ Apartment Complex
  - Mobile Home ↔ Vacant Land ↔ Commercial Property
  - Listing Expired ↔ Sell and Rent ↔ Retiring
  - HOA Problems ↔ Upside Down Mortgage ↔ Listing Expired
- **Action:** Add 2-3 contextual in-body links per post + "Related Situations" section at bottom
- **Agent:** Codex (systematic, follows link map)

### 1C. Fix Meta Descriptions
- 12 posts have meta descriptions under 150 characters
- Target: 150-160 characters, include primary keyword + emotional hook
- **Agent:** Opus subagent (needs copywriting judgment)

### 1D. Fix URL Path Inconsistencies
- Some internal links reference paths that don't match actual post slugs
- **Action:** Audit all internal hrefs against actual filenames
- **Agent:** Codex (pattern matching)

### 1E. Deploy Blog Routes
- Build blog post routes in Next.js app
- Each post gets: proper URL slug, meta tags from frontmatter, FAQPage schema (see Phase 2)
- **Agent:** Codex (implementation from spec)

---

## Phase 2: Schema Markup (Priority: HIGH)
**Estimated time:** 2-3 hours | **Impact:** High | **Difficulty:** Low-Medium

### 2A. LocalBusiness Schema (Homepage)
```json
{
  "@context": "https://schema.org",
  "@type": "RealEstateAgent",
  "name": "EvenPath Homes",
  "url": "https://evenpathhomes.com",
  "telephone": "TBD",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "TBD — need verified Tucson commercial address",
    "addressLocality": "Tucson",
    "addressRegion": "AZ",
    "postalCode": "TBD"
  },
  "geo": { ... },
  "areaServed": ["Tucson", "Marana", "Oro Valley", "Vail", "Sahuarita", "Green Valley"],
  "priceRange": "$$"
}
```
- **Blocker:** Need verified Tucson address and phone number from Andrew

### 2B. FAQPage Schema (All Blog Posts)
- Every blog post already has FAQ sections in the content
- Wrap each FAQ in proper JSON-LD FAQPage schema
- This targets zero-click featured snippets
- **Action:** Build reusable FAQ schema component that reads from frontmatter
- **Agent:** Codex

### 2C. Review/AggregateRating Schema
- Once we have Google reviews, pull via Places API (same as Felco playbook)
- Add AggregateRating to homepage
- **Blocker:** Need Google Business Profile set up first

### 2D. BreadcrumbList Schema
- All blog posts and service pages get breadcrumb schema
- Home > Blog > [Post Title] / Home > Services > [Service]
- **Agent:** Codex (build into layout component)

---

## Phase 3: Spanish /es/ Subdirectory (Priority: HIGH)
**Estimated time:** 8-12 hours | **Impact:** VERY HIGH | **Difficulty:** Medium

This is the single biggest competitive advantage — 42.8% Hispanic population, virtually zero Spanish SEO competition.

### 3A. Next.js i18n Architecture
- Set up /es/ routing via Next.js internationalized routing
- Proper hreflang tags on every page:
  ```html
  <link rel="alternate" hreflang="en" href="https://evenpathhomes.com/sell-inherited-house-tucson" />
  <link rel="alternate" hreflang="es" href="https://evenpathhomes.com/es/vender-casa-herencia-tucson" />
  ```
- Language switcher in nav
- **Agent:** Codex (architecture setup)

### 3B. Transcreate Priority Pages (NOT machine translate)
Priority order for Spanish content:
1. **Homepage** — full Spanish version
2. **How It Works** page
3. **Top 5 blog posts by search volume:**
   - stop-foreclosure-tucson → evitar-ejecucion-hipotecaria-tucson
   - inherited-property-tucson → vender-casa-herencia-tucson
   - divorce-selling-house-tucson → vender-casa-divorcio-tucson
   - behind-on-property-taxes-tucson → impuestos-atrasados-tucson
   - sell-house-fast-tucson (main service page)
4. Remaining blog posts (batch of 5 at a time)

### 3C. Spanish Google Ads (Phase 4 tie-in)
- When paid campaigns launch, run separate Spanish ad groups
- CPCs will be significantly lower than English equivalents
- **Blocker:** Need ad budget decision from Andrew

---

## Phase 4: Geo-Pages for 8 Submarkets (Priority: MEDIUM-HIGH)
**Estimated time:** 6-8 hours | **Impact:** High | **Difficulty:** Medium

### Target Submarkets (with real price data from research)
1. **Catalina Foothills** — $671K-$733K median, luxury tier
2. **Oro Valley** — $506K-$535K, new construction competition
3. **Marana** — $410K-$460K, growing suburban
4. **Vail** — $394K-$425K, SE expansion
5. **Sahuarita** — $362K-$375K, southern commuter
6. **Rita Ranch** — $341K-$344K, established suburban
7. **Green Valley** — $270K-$330K, age-restricted communities
8. **Midtown / Central Tucson** — $299K-$308K, prime distressed zone

### Each Geo-Page Must Include:
- Exact median home price (from research data)
- Local market conditions (DOM, price reductions %)
- Specific neighborhoods within the submarket
- Common property issues in that area (e.g., Green Valley = aging stock, Midtown = code violations)
- Localized testimonials when available
- Dedicated CTA with area name
- LocalBusiness schema with areaServed for that submarket
- **NOT** thin template pages — each must be 800+ words with unique local content

### Differentiation from Competitors
- selltucsonhomefast.com already has geo-pages but they're SaaS templates (thin content)
- webuyhousesarizona.net has template contamination (out-of-state footer links)
- Our pages will have real price data, real market analysis, real local knowledge
- **Agent:** Opus subagents for content (need local expertise/voice), Codex for page building

---

## Phase 5: Interactive Cost Calculator (Priority: MEDIUM)
**Estimated time:** 4-6 hours | **Impact:** High | **Difficulty:** Medium

### The $38K Reframe Tool
Build a Next.js interactive calculator that shows sellers the true cost of a traditional sale.

**User inputs:**
- Estimated home value (slider or input)
- Condition (Good / Fair / Needs Work / Major Repairs)
- Timeline urgency (No rush / Within 3 months / Within 30 days / ASAP)

**Calculator outputs:**
- Traditional sale breakdown:
  - Agent commissions: 5.82% ($X)
  - Seller closing costs: 3.04% ($X)
  - Buyer concessions: 2.00% ($X)
  - Estimated repairs (based on condition): $X
  - Holding costs during DOM (mortgage, insurance, taxes): $X
  - **Total cost: $X (% of home value)**
  - **Net proceeds: $X**
  - **Estimated timeline: X days**
- Cash offer comparison:
  - Offer: ~85-90% of market value
  - Fees: $0
  - Repairs: $0
  - Holding costs: $0
  - **Net proceeds: $X**
  - **Timeline: 7-14 days**
- **Visual comparison** — side by side bar chart or simple graphic
- CTA: "Get Your Actual Cash Offer" → contact form

### Data Sources (hardcoded from research)
- Commission rate: 5.82% (AZ average)
- Closing costs: 3.04%
- Buyer concessions: 2.00%
- Median DOM: 38-82 days
- Monthly holding cost estimate: mortgage payment + insurance + property tax (0.44% annual / 12)
- Repair estimates by condition tier (from Tucson repair cost data)

**Agent:** Codex (React component + logic)

---

## Phase 6: Content Expansion (Priority: ONGOING)
**Estimated time:** Ongoing | **Impact:** Cumulative

### 6A. "How-To" Informational Posts (top-of-funnel)
Target the informational queries national publishers currently own:
- "How to sell a house fast in Tucson" (with LOCAL data they can't match)
- "Foreclosure process in Arizona" (exact 90-day timeline)
- "Cost of selling a house in Arizona" (use our calculator data)
- "Tucson real estate market 2026" (quarterly updates)
- "Cash offer vs listing your house" (with our comparison tool embedded)

### 6B. Quarterly Market Reports
- Publish "Tucson Real Estate Market Report Q[X] 2026"
- Use real price data, DOM trends, foreclosure stats
- Builds topical authority, earns editorial backlinks
- **Agent:** Opus subagent (research + write quarterly)

### 6C. Arizona Legal Reference Pages
- "Arizona probate timeline" — cite Pima County specifics
- "Arizona non-judicial foreclosure process" — the 90-day timeline
- "Arizona closing costs explained" — reference Aroca v. Tang decision
- These target queries currently owned by law firms

---

## Phase 7: Google Business Profile & Reviews (Priority: HIGH but blocked)
**Estimated time:** 2-3 hours setup, ongoing maintenance

### Blockers (Need from Andrew):
- [ ] Verified Tucson commercial address
- [ ] Dedicated phone number for EvenPath
- [ ] Google Business Profile created and verified
- [ ] First 5-10 reviews (from actual sellers)

### Once GBP is live:
- Pull reviews via Google Places API (same playbook as Felco)
- Add AggregateRating schema to homepage
- Post weekly GBP updates (market tips, recent acquisitions)
- Respond to every review within 24 hours
- Target: 20+ reviews within first 3 months (critical for Local 3-Pack)

---

## Phase 8: Link Building (Priority: MEDIUM, start in parallel)
**Estimated time:** Ongoing

### Tier 1 (Highest Value)
- Tucson Metro Chamber of Commerce membership
- Tucson Association of Realtors (if applicable)
- Better Business Bureau listing
- Local charity sponsorships (Habitat for Humanity Tucson, etc.)

### Tier 2 (Content-Driven)
- Guest posts on Arizona real estate blogs
- Press releases to AZ housing publications for market reports
- HARO / Connectively responses for real estate queries
- Local news features (pitch "bilingual home buying service" angle)

### Tier 3 (Aggregator Listings)
- Get listed on Clever Real Estate, Houzeo, HomeLight "Top Cash Buyers in Tucson" listicles
- Direct outreach to aggregator editorial teams
- This captures traffic from the head terms we can't rank for organically

---

## Execution Order (What to Build First)

| Priority | Phase | What | Who | Hours | Blocked By |
|----------|-------|------|-----|-------|------------|
| 1 | 1A-1D | Fix 25 blog posts | Codex + Opus | 3-4h | Nothing |
| 2 | 1E | Deploy blog routes | Codex | 2-3h | Phase 1A-1D |
| 3 | 2A-2D | Schema markup | Codex | 2-3h | Address/phone (2A only) |
| 4 | 5 | Cost calculator | Codex | 4-6h | Nothing |
| 5 | 3A | i18n architecture | Codex | 3-4h | Nothing |
| 6 | 3B | Spanish content (top 5) | Opus | 4-6h | Phase 3A |
| 7 | 4 | Geo-pages (8 submarkets) | Opus + Codex | 6-8h | Nothing |
| 8 | 7 | GBP setup | Andrew | 2-3h | Address + phone |
| 9 | 6A | Informational posts | Opus | Ongoing | Nothing |
| 10 | 8 | Link building | Manual + Opus | Ongoing | GBP (for some) |

**Total initial build: ~25-35 hours of agent time**
**Phases 1-5 can run in parallel across agents**

---

## Key Decisions Needed from Andrew
1. **Tucson address** — Do we have a commercial address for GBP? PO Box won't work for Local 3-Pack.
2. **Phone number** — Dedicated EvenPath line or Andrew's cell?
3. **Cash offer percentage** — What % of market value does EvenPath typically offer? (for calculator accuracy)
4. **Ad budget** — Any budget for Google Ads while organic matures? Spanish ads especially.
5. **Domain status** — evenpath.com acquisition from GoDaddy owner — any update?
6. **Blog deployment priority** — Deploy all 25 at once or stagger (5/week for SEO freshness signals)?

---

*This plan cross-references: deep research report (research/evenpath-seo-deep-research-2026-03-21.md), Aquila blog audits (agent-comms/processed/), and existing 25 blog posts in vault/Content/blog-posts/.*
