# Product Requirements Document: A/R Aging Report Analyzer

**Product Name:** AR Relay — A/R Aging Report Analyzer
**Company:** Headquarters (HQ)
**Version:** 1.0
**Last Updated:** February 10, 2026
**Status:** In Development

---

## 1. Executive Overview

**Product Vision:** AR Relay is a web-based tool that lets cannabis brands instantly transform raw QuickBooks aging report exports into clean, actionable receivables dashboards — demonstrating the value of HQ's specialized A/R services and converting prospects into paying clients.

**Core Value Proposition:** Upload a QuickBooks XLSX export, press a button, and get a structured heatmap of aging buckets broken down by retailer groups and individual shops — insights that would otherwise require an analyst or hours of manual spreadsheet work.

**Target Launch:** Marketing demo / lead-generation tool. Success is measured by prospect-to-client conversion rate after interacting with the app.

**SLC Assessment:**

- **Simple:** One-action core flow (upload XLSX → see dashboard). No configuration, no learning curve. Works with the exact file format brands already export from QuickBooks.
- **Lovable:** The "wow" moment is the instant heatmap visualization with cannabis-specific retailer group breakdowns — something prospects can't get from staring at a raw spreadsheet. Clean, modern UI that makes messy data feel manageable.
- **Complete:** A prospect who uploads their aging report gets a full picture of their receivables health in one session — total A/R exposure, aging bucket breakdowns, per-retailer risk, and percentage-of-total views. No loose ends or "coming soon" placeholders.

---

## 2. Problem & Market Opportunity

### Problem Statement

Cannabis brands that sell to dispensaries and retail shops accumulate significant accounts receivable balances spread across dozens or hundreds of retail accounts. Today, the typical workflow for understanding A/R health looks like this:

1. Export an aging report from QuickBooks as an XLSX file
2. Open it in Excel and manually scan rows of raw data
3. Try to build pivot tables or color-code aging buckets by hand
4. Struggle to group retailers by parent company or retail group (a cannabis-specific nuance where one ownership group may operate multiple dispensary locations)
5. Either overpay an analyst to do this regularly or simply don't do it — flying blind on cash flow risk

The result is that most cannabis brands have poor visibility into who owes them what, how overdue it is, and where their real exposure lies.

### Market Size & Trends

The U.S. legal cannabis industry is a multi-billion dollar market with thousands of licensed brands operating across dozens of state markets. QuickBooks is the most prevalent accounting software in the cannabis sector, making the XLSX aging report export a universal input format across the addressable market.

Key dynamics favoring this product:

- Cannabis brands are scaling rapidly but operating on thin margins, making receivables management critical to survival
- The industry is underserved by enterprise financial tools (many mainstream platforms won't work with cannabis businesses due to federal status)
- Brands are increasingly selling to larger retailer groups that operate multiple locations, creating complexity in A/R tracking that QuickBooks alone doesn't handle well

### Current Solutions & Gap Analysis

| Current Approach | Strength | Gap |
|---|---|---|
| Raw QuickBooks aging report | Familiar, already generated | No visualization, no grouping, no risk analysis |
| Manual Excel analysis | Flexible | Time-consuming, error-prone, requires analyst skill |
| Hiring a financial analyst | Thorough | Expensive, slow turnaround, overkill for routine reporting |
| Generic BI tools (Tableau, etc.) | Powerful | Not cannabis-specific, requires setup and training, no QuickBooks integration out of the box |

AR Relay fills the gap: purpose-built for cannabis, zero-config, works with the exact file brands already export.

### Market Timing

This is the right time for this solution because cannabis brands are maturing past the startup phase where they could "wing it" on receivables. As operations scale and retailer networks grow, the pain of unstructured A/R data becomes acute — and the brands most likely to need HQ's A/R services are exactly the ones feeling this pain.

---

## 3. Target Users & Use Cases

### Primary User Personas

**Persona 1: The A/R Rep / Collections Specialist**
- Role: Day-to-day management of receivables and collections
- Pain: Spends hours manually tracking who owes what and how overdue it is
- Goal: Quickly identify which accounts need attention and prioritize collection efforts
- Tech comfort: Moderate — comfortable with Excel but not building dashboards

**Persona 2: The Sales Manager**
- Role: Oversees sales team and retail account relationships
- Pain: Doesn't have visibility into which accounts are becoming problematic
- Goal: Understand A/R health by retailer group to inform sales strategy and account management
- Tech comfort: Moderate — uses CRM tools and basic reporting

**Persona 3: The CEO / Owner / Decision Maker**
- Role: Strategic oversight of the business
- Pain: Needs a high-level view of cash flow exposure without digging into spreadsheets
- Goal: Understand total A/R risk, aging trends, and which retailer relationships are healthy vs. problematic
- Tech comfort: Variable — needs executive-friendly views, not raw data

### User Journey

1. **Discovery:** Prospect encounters AR Relay through HQ's marketing (website, outreach, referral)
2. **Signup:** Creates account with email, receives confirmation link, verifies
3. **Upload:** Uploads their QuickBooks aging report XLSX (drag-and-drop or file picker)
4. **Validation:** App automatically validates and parses the file, surfacing any issues
5. **Insight:** Instantly sees dashboard with summary cards, heatmap, aging buckets, retailer breakdowns
6. **Exploration:** Toggles between Detail, Summary, Subtotals, and Percent views; searches/filters by customer
7. **Conversion:** Realizes the value of structured A/R analysis and engages with HQ's service offerings

### Use Case Scenarios

- **Scenario A:** A brand CFO exports their aging report from QuickBooks before a board meeting. They upload it to AR Relay and within seconds have a clean summary showing $2.1M total A/R with 57% current, highlighting that a few retailer groups account for disproportionate overdue balances. They screenshot the dashboard for their board deck — and reach out to HQ for ongoing A/R management.

- **Scenario B:** An A/R rep uploads the weekly aging report to quickly identify which accounts have moved from the 31-60 day bucket into 61-90 days. The heatmap immediately flags the problem accounts without the rep having to scan hundreds of rows.

- **Scenario C:** A sales manager wants to understand the payment health of a specific retailer group that operates 8 locations. The grouped view shows that while 6 locations pay on time, 2 are consistently 60+ days overdue — informing a conversation with the group's buyer.

---

## 4. Product Strategy & Positioning

### Unique Value Proposition

AR Relay is the only A/R aging analysis tool purpose-built for cannabis brands using QuickBooks. It delivers instant, structured receivables dashboards from a single file upload — with cannabis-specific features like retailer group rollups that generic tools don't offer.

### Positioning Strategy

AR Relay is not positioned as a standalone SaaS product (for now). It is a **marketing and lead-generation tool** that demonstrates HQ's domain expertise in cannabis A/R management. The positioning is:

> "See your receivables clearly in 30 seconds. Upload your QuickBooks aging report and get instant insights — then let HQ handle the rest."

### Product Principles

1. **One-click value:** The core insight must be available within one action of uploading the file
2. **Cannabis-native:** Retailer group logic, shop-level breakdowns, and industry-specific terminology are first-class features, not afterthoughts
3. **Show, don't tell:** The app itself is the sales pitch — the quality of the insights should make the prospect want HQ's services
4. **Clean over complex:** A polished heatmap beats a feature-packed dashboard with a learning curve

### Success Definition

"Winning" means a prospect uploads their real aging report, gets an immediate "I need this" reaction from the dashboard, and converts into a paying HQ client. Secondary success: prospects return to upload updated reports over time, deepening engagement before conversion.

---

## 5. Business Model Canvas

### Revenue Model

AR Relay is **free to use** — it functions as a top-of-funnel marketing tool for HQ's paid A/R management services. The app does not monetize directly.

### Customer Acquisition Strategy

1. **Direct outreach:** HQ's sales team sends prospects to AR Relay as part of outreach ("upload your aging report and see what we can do")
2. **Website integration:** AR Relay is featured prominently on HQ's website as an interactive demo
3. **Word of mouth:** Cannabis brand operators share the tool with peers who have A/R pain
4. **Content marketing:** Blog posts and industry content drive traffic to the tool

### Key Partnerships

- **QuickBooks:** The exclusive focus on QuickBooks XLSX format creates a natural integration story
- **Cannabis trade organizations:** Partnerships for distribution and credibility
- **Existing HQ clients:** Referral sources and case studies

### Cost Structure

- Hosting: Vercel (frontend) + Supabase (backend/storage) — relatively low at early scale
- Development: In-house team
- Customer acquisition: Primarily organic and direct sales

---

## 6. Core Features & User Experience

### Feature Priority Matrix

#### Must-Have (V1 — Current Scope)

| Feature | Description | SLC Validation |
|---|---|---|
| File upload | Drag-and-drop or file picker for QuickBooks XLSX aging reports | **S:** One action. **L:** Instant feedback on upload. **C:** Handles the standard QB export format. |
| Auto-validation & parsing | Automatically validates file structure and parses data into structured format | **S:** Zero configuration. **L:** No error-prone manual mapping. **C:** Handles the 7-column QB aging format (Customer, Current, 1-30, 31-60, 61-90, 91+, Total). |
| Summary dashboard cards | Top-level cards showing Total AR, Current, 1-30 Days, 31-60 Days, 61-90 Days, Over 90 | **S:** Scannable at a glance. **L:** Color-coded severity (green → red). **C:** Full aging bucket breakdown. |
| Customer data table | Sortable, searchable table of all customers with aging bucket columns | **S:** Familiar table format. **L:** Search/filter for instant lookup. **C:** All customers, all buckets, totals, and % of total AR. |
| View toggles | Detail, Summary, Subtotals, and Percent views | **S:** One-click toggle. **L:** Right view for right user. **C:** Covers exec-level and detail-level needs. |
| Dollar / Percent toggle | Switch between absolute dollar amounts and percentage breakdowns | **S:** Single toggle. **L:** Percentage view surfaces risk proportion. **C:** Both representations available. |
| Aging heatmap | Color-coded visualization of aging buckets across customers | **S:** Visual, no interpretation needed. **L:** The "wow" moment — instantly see where the risk is. **C:** Covers all customers and aging tiers. |
| Email auth | Signup with email, confirmation link, account creation | **S:** Standard flow. **L:** Low friction. **C:** Captures prospect contact info for follow-up. |
| Data persistence | Uploaded aging reports are stored in Supabase for the user's account | **S:** Upload once, access later. **L:** No re-uploading. **C:** Historical data retained. |

#### Should-Have (V1.5 — Near-term Enhancements)

| Feature | Description |
|---|---|
| Retailer group rollups | Group individual shop locations by parent retailer/ownership group |
| Multi-file history | Upload multiple aging reports over time and see a timeline of A/R health |
| Export to PDF | Download dashboard as a formatted PDF report for sharing |
| CTA integration | Prominent call-to-action linking to HQ's service offerings after viewing insights |

#### Could-Have (V2 — Future)

| Feature | Description |
|---|---|
| Trend analysis | Compare aging reports across time periods to show improving/worsening A/R |
| Risk scoring | Algorithmic risk score per customer based on aging distribution and payment patterns |
| Benchmark data | Anonymous comparison to industry peers ("your A/R health vs. average cannabis brand") |
| Automated alerts | Email notifications when new uploads show concerning trends |

### User Flow: Core Upload-to-Insight Journey

```
[Landing Page] → [Sign Up / Log In]
        ↓
[Dashboard — Empty State]
        ↓
[Upload XLSX] → [Validation] → [Error?] → [Show error, prompt re-upload]
        ↓                            ↓ No
[Parsing & Processing]
        ↓
[Dashboard Populated]
   ├── Summary Cards (Total AR, aging buckets)
   ├── Heatmap Visualization
   ├── Customer Data Table (searchable, sortable)
   └── View Toggles (Detail / Summary / Subtotals / Percent)
        ↓
[Prospect explores data]
        ↓
[CTA: "Want HQ to manage your A/R?"]
```

### Screen Specifications

**Screen 1: Upload / Dashboard**
- Header: App name, "Upload New File" button (top right, prominent)
- File info bar: Shows uploaded filename and record count (e.g., "MFNY Summary.xlsx · 352 records")
- Summary cards row: 6 cards — Total AR, Current, 1-30 Days, 31-60 Days, 61-90 Days, Over 90 — color-coded from green (Current) through yellow/orange to red (Over 90)
- View controls: Detail | Summary | Subtotals | Percent toggle buttons; Dollars / Percent switch
- Data table: Columns for Customer, Company, Current, 1-30 Days, 31-60 Days, 61-90 Days, Over 90, Total, % of Total AR — with column sorting and customer search
- Heatmap: Color-coded aging visualization (accessible from view toggles)

---

## 7. Technical Architecture & Implementation

### System Architecture

```
┌─────────────────────────────────────────────┐
│              Frontend (Vercel)               │
│         React + Next.js Application          │
│  ┌────────┐ ┌──────────┐ ┌───────────────┐  │
│  │ Upload │ │Dashboard │ │  Auth Pages   │  │
│  │  Flow  │ │  Views   │ │ (Sign up/in)  │  │
│  └────┬───┘ └─────┬────┘ └───────┬───────┘  │
│       │           │               │          │
└───────┼───────────┼───────────────┼──────────┘
        │           │               │
        ▼           ▼               ▼
┌─────────────────────────────────────────────┐
│             Backend (Supabase)               │
│  ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │  Storage  │ │ Database │ │    Auth      │  │
│  │  (XLSX)   │ │(Parsed   │ │  (Email +   │  │
│  │           │ │  Data)   │ │  Confirm)   │  │
│  └──────────┘ └──────────┘ └─────────────┘  │
└─────────────────────────────────────────────┘
```

### Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Frontend framework | React + Next.js | Modern, fast, great DX, SSR for landing pages |
| Hosting | Vercel | Native Next.js support, edge network, simple deploys |
| Backend / Database | Supabase | Managed Postgres, built-in auth, file storage, real-time — all-in-one |
| Authentication | Supabase Auth | Email signup with confirmation link, session management |
| File storage | Supabase Storage | Stores uploaded XLSX files tied to user accounts |
| XLSX parsing | Client-side (SheetJS/xlsx) or server-side | Parses the standard QuickBooks 7-column aging format |

### Data Model

**Core Entities:**

```
User
├── id (UUID, Supabase auth)
├── email
├── created_at
└── account_confirmed

AgingReport
├── id (UUID)
├── user_id (FK → User)
├── filename (string)
├── uploaded_at (timestamp)
├── record_count (integer)
├── total_ar (decimal)
└── raw_file_url (Supabase Storage path)

AgingLineItem
├── id (UUID)
├── report_id (FK → AgingReport)
├── customer_name (string)
├── company / retailer_group (string, nullable)
├── current_amount (decimal)
├── days_1_30 (decimal)
├── days_31_60 (decimal)
├── days_61_90 (decimal)
├── days_91_plus (decimal)
└── total (decimal)
```

### Input File Format (QuickBooks XLSX)

Based on the standard QuickBooks aging report export:

| Column | Field | Type |
|---|---|---|
| A | Customer | String (retailer/shop name) |
| B | CURRENT | Decimal (nullable) |
| C | 1 - 30 | Decimal (nullable) |
| D | 31 - 60 | Decimal (nullable) |
| E | 61 - 90 | Decimal (nullable) |
| F | 91 AND OVER | Decimal (nullable) |
| G | Total | Decimal |

Expected row count: typically 50–500+ retail accounts per brand. Null/empty cells indicate zero balance in that bucket.

### Performance Requirements

- File upload and parsing: < 5 seconds for a typical 500-row report
- Dashboard render: < 2 seconds after parsing completes
- Search/filter: Instant (client-side filtering)

### Security & Privacy

- All data transmitted over HTTPS
- Supabase Row Level Security (RLS) ensures users can only access their own reports
- XLSX files stored in private Supabase Storage buckets
- Email confirmation required before account activation
- Financial data (aging reports) is sensitive — data retention and access policies should be clearly communicated to users

---

## 8. Development Roadmap & Milestones

### Phase 1: Core MVP (Current)

**Goal:** Working demo that delivers the upload-to-insight flow end-to-end.

- Email auth (signup, confirm, login)
- XLSX upload with auto-validation
- QuickBooks aging report parsing (7-column format)
- Summary dashboard cards (Total AR + 5 aging buckets)
- Customer data table with sorting and search
- View toggles (Detail, Summary, Subtotals, Percent)
- Dollar / Percent display toggle
- Color-coded aging heatmap
- Data persistence in Supabase

### Phase 2: Enhancement (Post-Launch)

**Goal:** Deepen the insight quality and strengthen the conversion funnel.

- Retailer group rollups (group shops by parent company)
- Multi-file upload history (track A/R over time)
- PDF export of dashboard
- Prominent CTA integration linking to HQ services
- Improved onboarding flow with sample data preview
- Mobile-responsive layout optimization

### Phase 3: Scale (Future)

**Goal:** Expand the tool's analytical capabilities and grow the user base.

- Trend analysis across multiple uploaded reports
- Algorithmic risk scoring per customer
- Anonymous industry benchmarking
- Automated email alerts for concerning A/R changes
- API for programmatic uploads (for power users / integrations)
- Admin dashboard for HQ team to monitor prospect engagement

### Timeline Estimates

| Phase | Scope | Estimated Duration |
|---|---|---|
| Phase 1 (MVP) | Core upload + dashboard | In development |
| Phase 2 (Enhance) | Groups, history, export, CTA | 4–6 weeks post-MVP |
| Phase 3 (Scale) | Trends, scoring, benchmarks | 3–6 months post-Phase 2 |

---

## 9. Go-to-Market Strategy

### Launch Plan

1. **Internal testing:** HQ team uploads real client aging reports (anonymized) to validate parsing and dashboard accuracy
2. **Beta:** Invite 5–10 existing HQ clients to upload their own reports and provide feedback
3. **Soft launch:** Integrate into HQ's sales outreach — reps send prospects a link to upload their aging report
4. **Public launch:** Feature prominently on HQ website with content marketing push

### Marketing Channels

- **Direct sales outreach:** HQ reps use AR Relay as a conversation starter ("upload your report and see what we find")
- **HQ website:** Landing page and CTA integration
- **Cannabis industry events and trade shows:** Live demos at booths
- **Content marketing:** Blog posts about A/R management best practices with CTA to try the tool
- **Referrals:** Existing clients share the tool with peers

### Success Metrics for GTM

- Number of signups (accounts created)
- Number of reports uploaded
- Upload-to-engagement rate (% who explore the dashboard beyond initial view)
- Prospect-to-client conversion rate (the north star metric)
- Time from first upload to HQ service inquiry

---

## 10. Success Metrics & Analytics

### Key Performance Indicators

| Metric | Definition | Target |
|---|---|---|
| Signup rate | Visitors who create an account | Track baseline, optimize over time |
| Upload completion rate | Signups who successfully upload a report | > 70% |
| Dashboard engagement | Users who interact with views/filters beyond initial load | > 50% |
| Conversion rate | Prospects who upload → become paying HQ clients | Primary success metric |
| Repeat uploads | Users who return to upload additional reports | Indicates ongoing engagement |

### Analytics Implementation

- Track signup funnel (visit → signup → confirm → upload → engage → convert)
- Monitor file upload success/failure rates to identify parsing issues
- Track which dashboard views are most used (Detail vs. Summary vs. Heatmap)
- Log search and filter usage to understand what users are looking for
- Implement conversion attribution to tie HQ client signups back to AR Relay usage

---

## 11. Risk Assessment & Mitigation

### Technical Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| QuickBooks export format variations | Medium | High | Validate against multiple real-world exports; build flexible parser with clear error messages |
| Large file performance | Low | Medium | Client-side parsing with web workers; set reasonable file size limits |
| Supabase scaling | Low | Low | Supabase handles scaling well; monitor usage as user base grows |

### Market Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Low prospect engagement | Medium | High | Optimize onboarding, add sample data option, A/B test CTA placement |
| Cannabis brands don't use QuickBooks | Low | High | Market research confirms QB prevalence; monitor and expand formats if needed |
| Competitor builds similar tool | Low | Medium | Speed to market + HQ's domain expertise = defensible moat |

### Business Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Tool doesn't drive conversions | Medium | High | Instrument the full funnel; iterate on CTA and follow-up flow |
| Data sensitivity concerns | Medium | Medium | Clear privacy policy, SOC 2 consideration, transparent data handling |
| Prospects use tool without converting | Medium | Low | This is acceptable — builds brand awareness; optimize conversion touchpoints over time |

---

## 12. Quality Assurance & Testing

### Testing Strategy

- **File parsing tests:** Validate against 10+ real-world QuickBooks aging report exports covering edge cases (negative balances, empty cells, special characters in customer names, varying row counts)
- **Dashboard accuracy:** Cross-reference dashboard totals against raw XLSX data for every test upload
- **Auth flow:** Test full signup → confirm → login → session persistence flow
- **Browser compatibility:** Chrome, Firefox, Safari, Edge (modern versions)
- **Mobile responsiveness:** Verify dashboard is usable on tablet and mobile screens
- **Performance:** Load test with aging reports of 50, 200, 500, and 1000+ rows

### Edge Cases to Handle

- Negative balances (credits/overpayments) — present in the sample data
- Customers with all-zero or all-null aging buckets
- Duplicate customer names
- Non-standard characters or very long customer names
- Files that aren't valid QuickBooks aging exports (graceful error handling)

---

## 13. Accessibility & Inclusion

### Accessibility Standards

- WCAG 2.1 AA compliance target
- Color-coded elements (heatmap, summary cards) must also have text labels for color-blind users
- Data table must be navigable via keyboard
- Screen reader compatibility for dashboard summary cards

### Device Compatibility

- Primary: Desktop web browsers (Chrome, Firefox, Safari, Edge)
- Secondary: Tablet (responsive layout)
- Tertiary: Mobile (read-only dashboard view)

---

## 14. Appendix

### Sample Data Structure

Based on the reference file (MFNY Summary.xlsx, 352 records):

- **Total AR:** $2,117,324
- **Current:** $1,254,375 (59.2%)
- **1-30 Days:** $592,249 (28.0%)
- **31-60 Days:** $198,463 (9.4%)
- **61-90 Days:** $51,647 (2.4%)
- **Over 90:** $20,589 (1.0%)

This distribution — heavily weighted toward Current with a long tail of overdue balances — is typical of cannabis brand A/R profiles and validates the dashboard's ability to surface meaningful patterns.

### Glossary

| Term | Definition |
|---|---|
| Aging bucket | A time-based category for grouping receivables by how overdue they are (Current, 1-30 days, 31-60 days, etc.) |
| Aging report | A financial report showing outstanding receivables broken down by customer and aging bucket |
| Retailer group | A parent company or ownership entity that operates multiple dispensary/shop locations — a cannabis industry nuance |
| A/R (Accounts Receivable) | Money owed to a business by its customers for goods or services delivered |
| QuickBooks | The most prevalent accounting software used by cannabis brands in the U.S. |
| Heatmap | A color-coded visualization where colors represent the severity of aging (green = current, red = severely overdue) |

---

*This PRD was generated using the SLC (Simple, Lovable, Complete) methodology. All features are validated against the three criteria to ensure the product delivers immediate, complete value while remaining intuitive and delightful to use.*
