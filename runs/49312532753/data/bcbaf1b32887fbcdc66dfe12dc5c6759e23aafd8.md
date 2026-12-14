# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/navigation.spec.ts >> Navigation & page load @US-002 >> /services returns 200 with a real title and content
- Location: tests/e2e/navigation.spec.ts:7:9

# Error details

```
Error: expect(page).toHaveTitle(expected) failed

Expected pattern: /Engineering Services \| Techdome/
Received string:  "Techdome Services: Software, Dedicated Teams, GCC, AI"
Timeout: 10000ms

Call log:
  - Expect "toHaveTitle" with timeout 10000ms
    3 × locator resolved to <html lang="en" class="__variable_7c7bf3 __variable_231f96">…</html>
      - unexpected value "Techdome Services: Software, Dedicated Teams, GCC, AI"
    17 × locator resolved to <html lang="en" data-header="visible" class="__variable_7c7bf3 __variable_231f96">…</html>
       - unexpected value "Techdome Services: Software, Dedicated Teams, GCC, AI"

```

```yaml
- link "Skip to main content":
  - /url: "#main-content"
- banner:
  - link "Techdome Venture Studio — home":
    - /url: /
    - img "Techdome"
    - text: Venture Studio
  - navigation "Primary":
    - button "Services"
    - button "Portfolio"
    - button "Insights"
    - button "Company"
    - link "Ventures":
      - /url: /ventures
  - link "Contact Us":
    - /url: /contact
- main:
  - text: Services & Practice Areas
  - heading "One engineering standard. Three disciplined ways to deploy." [level=1]
  - paragraph: Co-found new software ventures, embed senior engineers inside scaling sprint teams, or architect enterprise AI automation pipelines. Pick the engagement that matches your stage and commercial ambition.
  - link "Scope an Engagement":
    - /url: /contact
  - link "Explore Practice Areas":
    - /url: "#practice-areas"
  - text: 3 Practice Areas 80+ Senior Engineers In-House < 2w Pod Assembly to Sprint 100% Job Success on Upwork Practice Overview
  - heading "Three specialized ways to work together." [level=2]
  - paragraph: Whether you need a full venture built from an empty Git repo, senior engineers embedded inside an active sprint, or enterprise automation pipelines, explore each practice area below.
  - img "Venture Studio"
  - text: Zero to One
  - heading "Venture Studio" [level=3]
  - paragraph: From Blank Repo to First Paying Customer in 8 Weeks
  - paragraph: We co-found and engineer high-conviction software ventures.
  - paragraph: Point our 5-step Blueprint and a dedicated senior pod at your venture. System architecture, day-zero HIPAA/SOC2 compliance, database schemas, full-stack MVP, and customer launch.
  - text: Core Capabilities & Deliverables
  - list:
    - listitem: Blueprint 5-step delivery with deliverable and duration locked on Day 0
    - listitem: First 30 days week-by-week de-risking roadmap
    - listitem: Dedicated senior engineering pod with full repo & IP handover
    - listitem: Day-zero compliance posture (HIPAA, SOC2, PCI-DSS)
  - link "Explore Venture Studio in detail":
    - /url: /studio
  - link "Scope engagement":
    - /url: /contact
  - text: Commercial Engagement
  - paragraph: Fixed-Scope Sprint (from $8K) or Dedicated Pod
  - paragraph: "Best for: Domain founders and serial operators building generation-defining SaaS products."
  - text: Shipped Proof Healthcare 311
  - paragraph: Monthly Encounters — A US & UK Telehealth Platform (GLP-1 Space)
  - link "Read case study":
    - /url: /work/telehealth-platform-glp1
  - img "Dedicated Pods"
  - text: Senior Bench
  - heading "Staff Augmentation" [level=3]
  - paragraph: Vetted Senior Engineers, Embedded in Your Sprint in 2 Weeks
  - paragraph: Not a resume-forwarding agency. The engineers who build our own ventures.
  - paragraph: Screened on live production code through JustInterview.ai, our engineers embed seamlessly into your existing Git workflows, ticketing boards, and sprint rituals with 4–6 hours daily US overlap.
  - text: Core Capabilities & Deliverables
  - list:
    - listitem: Pre-screened on live system design and algorithmic code challenges
    - listitem: Direct sprint integration within 2 weeks of scoping
    - listitem: 4–6 hours daily real-time US timezone overlap
    - listitem: Transparent replacement guarantee with zero bench latency
  - link "Explore Staff Augmentation in detail":
    - /url: /staff-augmentation
  - link "Scope engagement":
    - /url: /contact
  - text: Commercial Engagement
  - paragraph: Monthly Retainer with Rolling SOWs
  - paragraph: "Best for: Fast-moving CTOs and scaling engineering teams needing proven senior firepower."
  - text: Shipped Proof Healthcare 13 Days
  - paragraph: Follow-on SOW — A Multi-Vendor Telehealth Care Ecosystem
  - link "Read case study":
    - /url: /work/unified-care-ecosystem-sso
  - img "n8n"
  - text: Moat Practice
  - heading "n8n & AI Automation" [level=3]
  - paragraph: Enterprise Automation That Actually Runs in Mission-Critical Production
  - paragraph: "#1 n8n ranking agency: self-hosted clusters, GraphRAG, and voice agents."
  - paragraph: We build high-volume automated back-office pipelines with enterprise self-hosted n8n clusters, GraphRAG knowledge graphs (Apache AGE + pgvector), WhatsApp bridges, and low-latency voice AI agents.
  - text: Core Capabilities & Deliverables
  - list:
    - listitem: Enterprise self-hosted n8n clusters with Docker and Kubernetes orchestration
    - listitem: GraphRAG memory engines over private corporate knowledge bases
    - listitem: Proven 80% workload reduction benchmarked on mortgage & healthcare pipelines
    - listitem: Retry telemetry, dead-letter queues, and compliance audit logging
  - link "Explore n8n & AI Automation in detail":
    - /url: /automation
  - link "Scope engagement":
    - /url: /contact
  - text: Commercial Engagement
  - paragraph: Automation Audit, Sprint Pipeline, or Dedicated Pod
  - paragraph: "Best for: Operations leaders and product executives automating complex manual workflows."
  - text: Shipped Proof AI & Automation 80%
  - paragraph: Workload Cut — Five Rapid Automation Deployments
  - link "Read case study":
    - /url: /work/automation-sprints-grid
  - text: Global Capability Centre
  - heading "Need a team that is yours, not a vendor's?" [level=3]
  - paragraph: We recruit, manage and run a named engineering team for you in Hyderabad and Indore, and can hand the centre over to you later.
  - link "See GCC services":
    - /url: /gcc
  - text: Industry Sectors
  - heading "Engineered for mission-critical, regulated verticals." [level=2]
  - paragraph: We combine technical rigor with deep domain fluency across HIPAA healthcare, SOC2 financial systems, high-concurrency EdTech, and global retail logistics.
  - heading "Healthcare & HealthTech" [level=3]
  - paragraph: HIPAA-compliant telehealth platforms, synchronous/asynchronous EMRs, e-prescribing engines, nationwide pharmacy routing, and clinical data orchestration.
  - text: Verified Execution US Telehealth GLP-1 Platform — 38 clinics, 12,400+ patients operating at scale.
  - link "View Telehealth Case Study":
    - /url: /work/telehealth-platform-glp1
  - heading "Fintech & Financial Services" [level=3]
  - paragraph: Real-time payment rails, automated split-billing, loan origination engines, mortgage document OCR, and strict PCI-DSS & SOC2 Type II compliance.
  - text: Verified Execution Pan-African payments infrastructure and high-throughput financial clearing rails.
  - link "View Payment Rails Case Study":
    - /url: /work/pan-african-payment-infrastructure
  - heading "Education & EdTech" [level=3]
  - paragraph: Interactive learning management platforms, asynchronous assessment scoring, AI-driven proctoring, and high-concurrency student engagement telemetry.
  - text: Verified Execution AI career guidance and interactive mentorship platform serving 100K+ students.
  - link "View Mentorship Platform Case Study":
    - /url: /work/career-guidance-mentorship-platform
  - heading "Information Technology & SaaS" [level=3]
  - paragraph: Multi-tenant cloud backends, enterprise SSO federation, API gateway infrastructure, developer productivity tooling, and microservice governance.
  - text: Verified Execution High-throughput distributed systems engineering pod and enterprise SSO architecture.
  - link "View Distributed Pod Case Study":
    - /url: /work/distributed-systems-engineering-pod
  - heading "E-Commerce & Retail Supply" [level=3]
  - paragraph: High-conversion headless storefronts, multi-warehouse inventory synchronization, omnichannel loyalty engines, and automated checkout funnels.
  - text: Verified Execution Retail health omnichannel platform delivering 99.99% peak availability.
  - link "View Retail Health Case Study":
    - /url: /work/retail-health-chain-crm
  - heading "Manufacturing & Logistics" [level=3]
  - paragraph: Supply chain telemetry, ERP pipeline integrations, real-time inventory dispatch algorithms, and automated warehouse routing engines.
  - text: Verified Execution Food manufacturing automation platform and wholesale pharmaceutical dispatch.
  - link "View Food Manufacturing Case Study":
    - /url: /work/food-manufacturing-automation-platform
  - text: Microsoft Azure
  - heading "Azure migration and modernisation." [level=2]
  - paragraph: "We build and run workloads on Azure, and we move older Microsoft-based systems onto a modern stack. We are members of the Microsoft for Startups Founders Hub, at Level 4. Two examples from our own work:"
  - heading "Cloud analytics on Azure Synapse" [level=3]
  - paragraph: Data Factory pipelines bring policy and claims feeds into one data lake for an insurance analytics platform.
  - link "Read the case study":
    - /url: /work/insurance-risk-analytics-synapse
  - heading "From Power Platform to an offline-first web app" [level=3]
  - paragraph: A stalled Microsoft Power Platform medical records system was rebuilt as an offline-first Next.js app with zero downtime.
  - link "Read the case study":
    - /url: /work/clinic-operating-system-pwa
  - link "See all Azure work":
    - /url: /work?q=azure#case-studies
  - link "Talk to an engineer":
    - /url: /contact
  - text: Contracting & Scope
  - heading "Two transparent commercial structures. Zero rate cards." [level=2]
  - paragraph: We contract under standard Delaware (US), Dubai (UAE), and Indian entities. All intellectual property transfers 100% upon milestone completion.
  - text: Monthly Retainer Rolling SOWs
  - heading "Dedicated Pod" [level=3]
  - paragraph: Monthly Retainer
  - paragraph: We're not a resume-forwarding agency — the engineers we place are the engineers who build our own ventures.
  - list:
    - listitem: The engineers who build our own ventures (JustInterview.ai screened)
    - listitem: Embedded in 2 weeks with direct sprint integration
    - listitem: 4–6 hrs daily US overlap
    - listitem: Replacement guarantee
    - listitem: US (Delaware) + Dubai contracting entities
  - link "Book Discovery Call":
    - /url: /contact
  - text: Fixed Scope · 2–4 Weeks 2–4 Weeks Fixed Duration
  - heading "Fixed-Scope Sprint" [level=3]
  - paragraph: From $8,000
  - paragraph: From blank repo to first paying customer — a time-boxed sprint with defined deliverable and duration.
  - list:
    - listitem: Fixed-Scope Sprint, 2–4 weeks from $8K
    - listitem: Blueprint deliverable + duration locked from Day 0
    - listitem: "Speed proof: Kickoff signed 2–20 days after final proposal"
    - listitem: Zero rate cards or open-ended hourly billing
    - listitem: Full source code repository & IP handover
  - link "Scope a Sprint":
    - /url: /contact
  - text: Buyer Guide & FAQs
  - heading "Software development & engagement FAQs." [level=2]
  - paragraph:
    - text: Clear answers on vetting partners, pricing models, timelines, and intellectual property protection.
    - link "See the full FAQ.":
      - /url: /faq
  - heading "How do I choose the right custom software development partner?" [level=3]:
    - button "How do I choose the right custom software development partner?" [expanded]
  - region:
    - paragraph: Evaluate whether the partner has verifiable skin in the game (building and shipping their own software products, not just billing client hours), verifiable third-party metrics ($300K+ / 100% Job Success on Upwork), transparent milestone-based pricing without rate cards, and direct communication with principal architects rather than non-technical account managers.
  - heading "How much does it cost to outsource software development or build an MVP?" [level=3]:
    - button "How much does it cost to outsource software development or build an MVP?"
  - 'heading "In-house vs. outsourced software development: what is the right choice?" [level=3]':
    - 'button "In-house vs. outsourced software development: what is the right choice?"'
  - heading "What is the difference between IT staff augmentation and project outsourcing?" [level=3]:
    - button "What is the difference between IT staff augmentation and project outsourcing?"
  - heading "What are the red flags to watch for when hiring a software development agency?" [level=3]:
    - button "What are the red flags to watch for when hiring a software development agency?"
  - heading "How long does it take to build an MVP from scratch?" [level=3]:
    - button "How long does it take to build an MVP from scratch?"
  - text: Start a conversation
  - heading "Where is your team still doing this by hand?" [level=2]
  - paragraph: Whether it's co-founding a venture from a blank repo, embedding a senior pod, or automating the back office — bring us the architecture problem and we'll tell you honestly whether we're the right team for it.
  - link "Start a conversation":
    - /url: /contact
  - link "rahul.joshi@techdome.net.in":
    - /url: mailto:rahul.joshi@techdome.net.in
  - text: What you get either way
  - list:
    - listitem: You talk to a senior architect, not an account manager
    - listitem: 24-hour response on any scoped request
    - listitem: Mutual NDA and IP assignment as standard
- contentinfo:
  - heading "Subscribe to our newsletter" [level=2]
  - paragraph: Bi-weekly architectural breakdowns, system design notes and engineering insights.
  - textbox "Enter your work email"
  - button "Subscribe"
  - checkbox "I agree to receive updates from Techdome. I can unsubscribe at any time."
  - text: I agree to receive updates from Techdome. I can unsubscribe at any time. Every other Monday. Unsubscribe anytime.
  - link "Privacy Notice":
    - /url: /privacy
  - link "Techdome Product venture studio":
    - /url: /
    - img "Techdome"
    - text: Product venture studio
  - paragraph: "We build software ventures two ways: our own products, and yours. Senior engineering pods, a proven blueprint, and production AI automation."
  - link "Book a 30-minute call":
    - /url: /contact
  - link "WhatsApp":
    - /url: /go/whatsapp
  - link "+91 9652049922":
    - /url: tel:+919652049922
  - link "Techdome, 3rd floor, 91springboard, Laxmi Cyber City, Whitefields, Kondapur, HITEC City, Hyderabad, Telangana 500084":
    - /url: https://www.google.com/maps/search/?api=1&query=17.45731%2C78.36569
  - link "Upwork $300K+ · 100% Upwork":
    - /url: https://www.upwork.com/agencies/techdome
    - img "Upwork"
    - text: $300K+ · 100% Upwork
  - link "Clutch verified agency profile":
    - /url: https://clutch.co/profile/techdome
    - img "Clutch verified agency profile"
  - navigation "Services":
    - heading "Services" [level=2]:
      - link "Services":
        - /url: /services
    - list:
      - listitem:
        - link "Venture Studio":
          - /url: /studio
      - listitem:
        - link "Techdome Ventures (fund)":
          - /url: /ventures
      - listitem:
        - link "MVP development":
          - /url: /studio#mvp
      - listitem:
        - link "Staff Augmentation":
          - /url: /staff-augmentation
      - listitem:
        - link "Hire React developers":
          - /url: /staff-augmentation#role-react-nextjs
      - listitem:
        - link "Hire Node.js developers":
          - /url: /staff-augmentation#role-nodejs-backend
      - listitem:
        - link "Techdome Automation (n8n & AI) Moat":
          - /url: /automation
      - listitem:
        - link "GCC Services":
          - /url: /gcc
      - listitem:
        - link "Pricing":
          - /url: /pricing
      - listitem:
        - link "AI voice agents":
          - /url: /automation#ai-voice-agents
  - navigation "Industries":
    - heading "Industries" [level=2]:
      - link "Industries":
        - /url: /work
    - list:
      - listitem:
        - link "Healthcare":
          - /url: /industries/healthcare-software-development
      - listitem:
        - link "Enterprise & ERP":
          - /url: /work?domain=Enterprise%20%26%20ERP#case-studies
      - listitem:
        - link "AI & Automation":
          - /url: /work?domain=AI%20%26%20Automation#case-studies
      - listitem:
        - link "FinTech":
          - /url: /work?domain=FinTech#case-studies
      - listitem:
        - link "Consumer & Marketplace":
          - /url: /work?domain=Consumer%20%26%20Marketplace#case-studies
      - listitem:
        - link "Public Sector":
          - /url: /work?domain=Public%20Sector#case-studies
      - listitem:
        - link "Education":
          - /url: /work?domain=EdTech%20%26%20Education#case-studies
      - listitem:
        - link "Telehealth":
          - /url: /industries/telehealth-software-development
  - navigation "Products":
    - heading "Products" [level=2]:
      - link "Products":
        - /url: /products
    - list:
      - listitem:
        - 'link "Sparrow PH #4 ×2"':
          - /url: /products/sparrow
      - listitem:
        - link "JustInterview.ai":
          - /url: /products/justinterview-ai
      - listitem:
        - link "Saral Funding":
          - /url: /products/saral-funding
      - listitem:
        - link "Geolytics":
          - /url: /products/geolytics
      - listitem:
        - link "Aether Voice":
          - /url: /products/aether-voice
      - listitem:
        - link "Catalyst":
          - /url: /products/catalyst
      - listitem:
        - link "ARC Studio OS":
          - /url: /products/arc
  - navigation "Company":
    - heading "Company" [level=2]
    - list:
      - listitem:
        - link "About & entities":
          - /url: /about
      - listitem:
        - link "Portfolio":
          - /url: /work
      - listitem:
        - link "Engineering insights":
          - /url: /insights
      - listitem:
        - link "Topics":
          - /url: /topics
      - listitem:
        - link "Glossary":
          - /url: /glossary
      - listitem:
        - link "Free tools":
          - /url: /tools
      - listitem:
        - link "n8n templates":
          - /url: /automation/templates
      - listitem:
        - link "Newsletter":
          - /url: /newsletter
      - listitem:
        - link "Life at Techdome":
          - /url: /life-at-techdome
      - listitem:
        - link "Careers Hiring":
          - /url: /careers
      - listitem:
        - link "FAQ":
          - /url: /faq
  - paragraph:
    - link "Privacy Notice":
      - /url: /privacy
    - text: "Grievance Officer: Abhishek Mishra"
    - link "grievance@techdome.net.in":
      - /url: mailto:grievance@techdome.net.in
  - link "Techdome on LinkedIn":
    - /url: https://www.linkedin.com/company/techdome-solutions
    - img "LinkedIn"
  - link "Techdome on X":
    - /url: https://x.com/techdomesolves
    - img "X (Twitter)"
  - link "Techdome on Instagram":
    - /url: https://www.instagram.com/techdome.io/
    - img "Instagram"
  - link "Techdome on GitHub":
    - /url: https://github.com/techdome-io
    - img "GitHub"
  - link "Techdome on Facebook":
    - /url: https://www.facebook.com/techdomesolutions
    - img "Facebook"
  - link "Techdome on YouTube":
    - /url: https://www.youtube.com/@automationsbyrahul
    - img "YouTube"
  - paragraph: © 2026 Techdome Solutions. All rights reserved.
  - navigation "Legal":
    - link "Privacy Policy":
      - /url: /privacy
    - link "Terms of Use":
      - /url: /terms
    - link "Cookie Policy":
      - /url: /cookie-policy
    - button "Cookie settings"
    - link "Security":
      - /url: /security
    - link "Client reviews":
      - /url: /reviews
    - link "Sitemap":
      - /url: /sitemap.xml
  - img "ISO Accredited"
  - text: ISO
  - img "DPIIT Recognized": DPIIT GOVT. OF INDIA
  - text: DPIIT
  - link "Startup Benchmarks":
    - /url: https://startupbenchmarks.com/product/techdome
    - img "Startup Benchmarks"
  - link "Launched on StartupBase":
    - /url: https://startupbase.io/products/techdome-solutions?utm_source=startupbase&utm_medium=badge&utm_campaign=launch-badge-neutral
    - img "Launched on StartupBase"
  - link "Featured on the Postmake directory":
    - /url: https://postmake.io/submit
    - img "Featured on the Postmake directory"
  - link "TechBehemoths Verification":
    - /url: https://techbehemoths.com/company/techdome
    - img "TechBehemoths Verification"
  - link "BusinessFirms certified company":
    - /url: https://businessfirms.co/company/techdome
    - img "BusinessFirms certified company"
- alert
- paragraph: Ask about Services • Studio, pods or automation
- button "Dismiss greeting"
- button "Open Pod chat"
- region "Cookie banner":
  - paragraph:
    - text: We use cookies to make this site work, to understand which content interests visitors, and to deliver content and ads tailored to your interests. Nothing beyond what the site needs runs until you choose. For more information, review our
    - link "Cookies Policy":
      - /url: /cookie-policy
    - text: and
    - link "Privacy Notice":
      - /url: /privacy
    - text: .
  - button "Cookies Settings"
  - button "Reject All"
  - button "Accept All Cookies"
```

# Test source

```ts
  1   | import { test, expect } from '../../utils/fixtures';
  2   | import { CORE_PAGES, knownBug, mapWithConcurrency, statusOf } from '../../utils/helpers';
  3   | import { BasePage } from '../../pages/BasePage';
  4   | 
  5   | test.describe('Navigation & page load @US-002', () => {
  6   |   for (const { path, titleIncludes } of CORE_PAGES) {
  7   |     test(`${path} returns 200 with a real title and content`, async ({ page }) => {
  8   |       const base = new BasePage(page);
  9   |       const response = await base.goto(path);
  10  |       expect(response?.status(), `${path} HTTP status`).toBe(200);
> 11  |       await expect(page).toHaveTitle(titleIncludes);
      |                          ^ Error: expect(page).toHaveTitle(expected) failed
  12  |       await expect(page.getByRole('heading', { level: 1 }).first()).toBeVisible();
  13  |       // "Not a blank page": meaningful rendered text inside <main>.
  14  |       const text = await page.getByRole('main').innerText();
  15  |       expect(text.trim().length, `${path} main content length`).toBeGreaterThan(200);
  16  |     });
  17  |   }
  18  | 
  19  |   test('every internal link in header and footer resolves (no 4xx/5xx)', async ({ page, request }) => {
  20  |     const base = new BasePage(page);
  21  |     await base.goto('/');
  22  |     const hrefs = await page.locator('header a[href^="/"], footer a[href^="/"]').evaluateAll((as) =>
  23  |       Array.from(new Set(as.map((a) => (a as HTMLAnchorElement).getAttribute('href')!.split('#')[0]))),
  24  |     );
  25  |     expect(hrefs.length).toBeGreaterThan(15);
  26  | 
  27  |     const results = await mapWithConcurrency(hrefs, 3, async (href) => ({ href, status: await statusOf(request, href) }));
  28  |     const broken = results.filter((r) => r.status >= 400);
  29  |     expect(broken, `Broken internal links: ${JSON.stringify(broken)}`).toEqual([]);
  30  |   });
  31  | 
  32  |   test('desktop "What we do" menu opens and routes to Staff Augmentation', async ({ page }) => {
  33  |     const base = new BasePage(page);
  34  |     await base.goto('/');
  35  |     const trigger = base.navMenuButton('What we do');
  36  |     await expect(trigger).toHaveAttribute('aria-expanded', 'false');
  37  |     await trigger.click();
  38  |     await expect(trigger).toHaveAttribute('aria-expanded', 'true');
  39  |     // Scoped to <header>: an unscoped locator once matched the footer link instead.
  40  |     await base.header.getByRole('link', { name: 'Staff Augmentation' }).click();
  41  |     await expect(page).toHaveURL(/\/staff-augmentation$/);
  42  |     await expect(page).toHaveTitle(/Staff Augmentation/);
  43  |   });
  44  | 
  45  |   test('"Services Overview" is reachable from the header menu', async ({ page }) => {
  46  |     knownBug('BUG-008', '/services is linked only from the footer, not from any header menu');
  47  |     const base = new BasePage(page);
  48  |     await base.goto('/');
  49  |     await base.navMenuButton('What we do').click();
  50  |     await expect(base.header.getByRole('link', { name: /Services/ })).toBeVisible({ timeout: 3000 });
  51  |   });
  52  | 
  53  |   test('trailing-slash URLs permanently redirect to the canonical path', async ({ request }) => {
  54  |     for (const [from, to] of [['/contact/', '/contact'], ['/products/sparrow/', '/products/sparrow']]) {
  55  |       const res = await request.get(from, { maxRedirects: 0, failOnStatusCode: false });
  56  |       expect([301, 308], from).toContain(res.status());
  57  |       expect(res.headers()['location']).toBe(to);
  58  |     }
  59  |   });
  60  | 
  61  |   test('campaign query strings do not break pages (ad / newsletter links)', async ({ page }) => {
  62  |     const res = await page.goto('/?utm_source=newsletter&utm_medium=email&utm_campaign=qa&fbclid=abc123');
  63  |     expect(res?.status()).toBe(200);
  64  |     await expect(page.getByRole('heading', { level: 1 })).toHaveText(/Your product team/);
  65  |     // Canonical must drop the tracking params, or every campaign URL becomes a duplicate page.
  66  |     await expect(page.locator('link[rel="canonical"]')).toHaveAttribute('href', /^https:\/\/techdome\.io\/?$/);
  67  |   });
  68  | 
  69  |   test('browser Back and Forward restore the right pages', async ({ homePage, page }) => {
  70  |     await homePage.open();
  71  |     await homePage.seeWorkCta.click();
  72  |     await expect(page).toHaveURL(/\/work$/);
  73  |     await page.goBack();
  74  |     await expect(page).toHaveURL(/techdome\.io\/?$/);
  75  |     await expect(homePage.heroHeading).toBeVisible();
  76  |     await page.goForward();
  77  |     await expect(page).toHaveURL(/\/work$/);
  78  |     await expect(page).toHaveTitle(/Case Studies/);
  79  |   });
  80  | 
  81  |   test('keyboard focus is visible on the first focusable element', async ({ page }) => {
  82  |     await page.goto('/');
  83  |     await page.keyboard.press('Tab');
  84  |     const style = await page.evaluate(() => {
  85  |       const el = document.activeElement as HTMLElement;
  86  |       const cs = getComputedStyle(el);
  87  |       return { tag: el.tagName, outline: cs.outlineStyle, width: parseFloat(cs.outlineWidth), shadow: cs.boxShadow };
  88  |     });
  89  |     expect(style.tag).not.toBe('BODY');
  90  |     expect(style.outline !== 'none' && style.width > 0 || style.shadow !== 'none', JSON.stringify(style)).toBe(true);
  91  |   });
  92  | 
  93  |   test('a "skip to content" link is the first Tab stop', async ({ page }) => {
  94  |     knownBug('BUG-013', 'No skip link — keyboard users tab through the whole header on every page');
  95  |     await page.goto('/');
  96  |     await page.keyboard.press('Tab');
  97  |     const focused = page.locator(':focus');
  98  |     await expect(focused).toHaveText(/skip/i);
  99  |     await expect(focused).toHaveAttribute('href', /^#/);
  100 |   });
  101 | 
  102 |   test('logo returns the user to the homepage from a deep page', async ({ page }) => {
  103 |     const base = new BasePage(page);
  104 |     await base.goto('/products/sparrow');
  105 |     await base.homeLink.click();
  106 |     await expect(page).toHaveURL(/techdome\.io\/?$/);
  107 |   });
  108 | 
  109 |   test('unknown URL returns a real 404 with a way back', async ({ page }) => {
  110 |     const base = new BasePage(page);
  111 |     const response = await base.goto('/this-page-does-not-exist-qa');
```