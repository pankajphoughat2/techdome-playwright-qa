# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/navigation.spec.ts >> Navigation & page load @US-002 >> /contact returns 200 with a real title and content
- Location: tests/e2e/navigation.spec.ts:7:9

# Error details

```
Error: expect(page).toHaveTitle(expected) failed

Expected pattern: /Talk to an Architect/
Received string:  "Contact Techdome: Book a 30-Minute Call with an Architect"
Timeout: 10000ms

Call log:
  - Expect "toHaveTitle" with timeout 10000ms
    - locator resolved to <html lang="en" class="__variable_d8ebd1 __variable_231f96">…</html>
    22 × unexpected value "Contact Techdome: Book a 30-Minute Call with an Architect"
       - locator resolved to <html lang="en" data-header="visible" class="__variable_d8ebd1 __variable_231f96">…</html>
    - unexpected value "Contact Techdome: Book a 30-Minute Call with an Architect"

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
- main:
  - text: Schedule a Call
  - heading "Talk to an architect. 30 minutes." [level=1]
  - paragraph: A Techdome discovery call is a 30-minute conversation with an architect about what you are building. You leave knowing which engagement fits and roughly what it costs.
  - list:
    - listitem: You speak directly with Prateek Gupta, our architect, not a salesperson
    - listitem: Standard mutual NDA before any proprietary code or IP is shared
    - listitem: Zero follow-up spam or pressure if it is not the right fit
  - heading "Let's find you a time." [level=2]
  - paragraph: 30 minutes with a principal architect. Straight answers.
  - text: First name *
  - textbox "First name *"
  - text: Last name
  - textbox "Last name"
  - text: Work email *
  - textbox "Work email *"
  - text: Company
  - textbox "Company"
  - button "Next"
  - paragraph:
    - text: Not starting a project?
    - link "Existing client":
      - /url: /contact?for=client
    - link "Student or learner":
      - /url: /contact?for=student
  - paragraph:
    - link "rahul.joshi@techdome.net.in":
      - /url: mailto:rahul.joshi@techdome.net.in
    - link "+91 9652049922":
      - /url: tel:+919652049922
  - text: What happens on your 30-minute call
  - list:
    - listitem:
      - text: "1"
      - heading "Pick a time slot" [level=2]
      - paragraph: Choose 30 minutes on Rahul’s calendar. Confirmation and a calendar invitation arrive straight away.
    - listitem:
      - text: 2 15 min
      - heading "Architecture walkthrough" [level=2]
      - paragraph: Discuss your product scope, key bottlenecks, and tech stack constraints.
    - listitem:
      - text: 3 10 min
      - heading "Clear recommendation" [level=2]
      - paragraph: Direct advice on which engagement model fits best — or if none do.
    - listitem:
      - text: 4 5 min
      - heading "Scoped proposal" [level=2]
      - paragraph: Clear deliverables, transparent sprint pricing, and milestone dates.
  - text: Why teams trust this call
  - link "Upwork 100% Job Success on Upwork (7,155+ Hrs) View agency profile":
    - /url: https://www.upwork.com/agencies/techdome
    - img "Upwork"
    - text: 100% Job Success on Upwork (7,155+ Hrs) View agency profile
  - 'link "Product Hunt Product Hunt Product of the Day #4 ×2 · Sparrow launch"':
    - /url: https://www.producthunt.com/products/sparrow-4
    - img "Product Hunt"
    - text: "Product Hunt Product of the Day #4 ×2 · Sparrow launch"
  - text: 6 Years Shipping Software Since 2020
  - link "Venture Studio The blueprint at full size — an architecture document became a multi-tenant clinical platform running real clinics, with HIPAA from day one and automated pharmacy routing underneath it. 311 Monthly Encounters · A US & UK Telehealth Platform (GLP-1 Space)":
    - /url: /work/telehealth-platform-glp1
    - text: Venture Studio
    - paragraph: The blueprint at full size — an architecture document became a multi-tenant clinical platform running real clinics, with HIPAA from day one and automated pharmacy routing underneath it.
    - text: 311 Monthly Encounters · A US & UK Telehealth Platform (GLP-1 Space)
  - link "Staff Augmentation Five senior systems and security engineers embedded to collapse five vendor logins into one identity layer. Mid-sprint they found the care partner’s “SSO” was a proprietary token redirect with no webhooks, and re-architected around it without moving the date. 13 Days Follow-on SOW · A Multi-Vendor Telehealth Care Ecosystem":
    - /url: /work/unified-care-ecosystem-sso
    - text: Staff Augmentation
    - paragraph: Five senior systems and security engineers embedded to collapse five vendor logins into one identity layer. Mid-sprint they found the care partner’s “SSO” was a proprietary token redirect with no webhooks, and re-architected around it without moving the date.
    - text: 13 Days Follow-on SOW · A Multi-Vendor Telehealth Care Ecosystem
  - link "n8n & AI Automation Five deployments across four countries — document extraction for a mortgage lender, municipal complaint monitoring in New York, clinical intake in Toronto, insurer quoting over WhatsApp in Mumbai and a self-hosted voice concierge in the Gulf. 80% Workload Cut · Five Rapid Automation Deployments":
    - /url: /work/automation-sprints-grid
    - text: n8n & AI Automation
    - paragraph: Five deployments across four countries — document extraction for a mortgage lender, municipal complaint monitoring in New York, clinical intake in Toronto, insurer quoting over WhatsApp in Mumbai and a self-hosted voice concierge in the Gulf.
    - text: 80% Workload Cut · Five Rapid Automation Deployments
  - link "rahul.joshi@techdome.net.in":
    - /url: mailto:rahul.joshi@techdome.net.in
  - link "+91 9652049922":
    - /url: tel:+919652049922
  - link "Techdome, 3rd floor, 91springboard, Laxmi Cyber City, Whitefields, Kondapur, HITEC City, Hyderabad, Telangana 500084":
    - /url: https://www.google.com/maps/search/?api=1&query=17.45731%2C78.36569
  - text: We reply within 24 hours, from an engineer. Security & regulatory posture
  - heading "Compliance from day zero." [level=2]
  - paragraph: We build architectures that pass healthcare, financial and government security review on first submission — because retrofitting compliance is where budgets die.
  - heading "HIPAA & BAA Architecture" [level=3]
  - img "HIPAA Compliant"
  - paragraph: Day-zero end-to-end data encryption in transit and at rest, automated audit trails, role-based tenant isolation, and formal Business Associate Agreements.
  - text: Healthcare Compliance
  - heading "PCI-DSS Payment Security" [level=3]
  - paragraph: Zero-trust tokenized payment processing architectures ensuring sensitive credit card numbers never touch raw backend servers.
  - text: Fintech Standard
  - heading "WCAG 2.2 AA & EN 301 549" [level=3]
  - paragraph: Rigorous digital accessibility testing against international standards including screen reader compatibility and live testing with People of Determination.
  - text: Universal Accessibility
  - heading "ISO & DPIIT Accredited" [level=3]
  - img "ISO Accredited"
  - img "DPIIT Recognized": DPIIT GOVT. OF INDIA
  - paragraph: Formally recognized and accredited organizational processes adhering to international quality management and security standards.
  - text: Certified Quality
  - heading "Microsoft for Startups, Level 4" [level=3]
  - img "Microsoft"
  - img "AWS"
  - paragraph: Direct partner access to enterprise tier cloud credits, architectural reviews, and prioritized compute pipelines.
  - text: Cloud Tier 1
  - heading "US (Delaware) & Dubai Entities" [level=3]
  - paragraph: Direct international contracting, enforceable IP assignments, standard US master services agreements, and 4–6 hours daily US working overlap.
  - text: Global Contracting
  - heading "GDPR-Aligned Architecture" [level=3]
  - img "GDPR Aligned"
  - paragraph: Data minimization by design, right-to-erasure workflows, and EU/UK data-residency options built into the schema from day zero, not retrofitted after a client review.
  - text: UK & EU Data Standard Straight answers
  - heading "What buyers ask before they engage." [level=2]
  - paragraph: On the studio model, pod structure, pricing, IP and compliance.
  - heading "How does Techdome differ from a traditional software dev agency?" [level=3]:
    - button "How does Techdome differ from a traditional software dev agency?" [expanded]
  - region:
    - paragraph: Traditional dev agencies forward resumes or build generic spec work without skin in the game. Techdome is a venture studio. We fund and build our own software ventures (Sparrow, JustInterview.ai, Aether Voice, ARC) using the exact same engineering pods and Blueprint we deploy for client ventures. We co-own technical risk and build for long-term production survival.
  - heading "Why are client projects anonymized on your website?" [level=3]:
    - button "Why are client projects anonymized on your website?"
  - heading "How quickly can a Dedicated Engineering Pod start working?" [level=3]:
    - button "How quickly can a Dedicated Engineering Pod start working?"
  - heading "What engagement models and pricing structures do you offer?" [level=3]:
    - button "What engagement models and pricing structures do you offer?"
  - heading "How do you handle intellectual property (IP) and data compliance?" [level=3]:
    - button "How do you handle intellectual property (IP) and data compliance?"
  - heading "What happens during the 30-minute architecture scoping call?" [level=3]:
    - button "What happens during the 30-minute architecture scoping call?"
  - heading "How to choose a custom software development partner for startups?" [level=3]:
    - button "How to choose a custom software development partner for startups?"
  - heading "What is the difference between IT staff augmentation and outsourcing?" [level=3]:
    - button "What is the difference between IT staff augmentation and outsourcing?"
  - heading "How long does it take to build an MVP from scratch?" [level=3]:
    - button "How long does it take to build an MVP from scratch?"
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
- alert
- paragraph: Ask about Scoping • 30m architecture review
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