# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: security/injection.spec.ts >> Script injection @US-018 >> server error messages are rendered as text, not HTML
- Location: tests/security/injection.spec.ts:55:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('main').getByText('<img src=x onerror="window.__xss=1"><b id="injected">bold</b>')
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('main').getByText('<img src=x onerror="window.__xss=1"><b id="injected">bold</b>') with timeout 10000ms
  - waiting for getByRole('main').getByText('<img src=x onerror="window.__xss=1"><b id="injected">bold</b>')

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
  - text: Techdome Newsletter
  - heading "Engineering insights, directly to your inbox." [level=1]
  - paragraph: Architectural breakdowns, system design notes, and venture lessons from our engineering pods across the US, Dubai, Mumbai, Hyderabad, and Indore.
  - group "I am a":
    - text: I am a
    - radio "Business" [checked]
    - text: Business
    - radio "Past client"
    - text: Past client
    - radio "Student"
    - text: Student
  - textbox "Enter your email": user@localhost
  - button "Subscribe"
  - checkbox "I agree to receive updates from Techdome. I can unsubscribe at any time."
  - text: I agree to receive updates from Techdome. I can unsubscribe at any time. Please tick the box to agree to receive updates. Every other Monday. Unsubscribe anytime.
  - link "Privacy Notice":
    - /url: /privacy
  - img "Techdome Engineering Publication"
  - text: Featured Edition
  - heading "Latest publication" [level=2]
  - link:
    - /url: /newsletter/php2shell-queues-webhooks-work-2026-10-28
    - article:
      - img "PHP2Shell checks, queues, webhooks, and new work"
      - text: Featured Edition Oct 28, 2026 2 min read
      - heading "PHP2Shell checks, queues, webhooks, and new work" [level=3]
      - paragraph: Security notes, backend architecture posts, anonymised case studies, and new n8n templates.
      - paragraph: This edition covers PHP2Shell checks, queue and stream choices, webhook safety, API testing, mortgage automation, and new work.
      - text: Techdome Engineering Engineering Team Read edition
  - text: Archive
  - heading "Past editions" [level=2]
  - textbox "Search past editions..."
  - tablist "Filter newsletter issues by topic":
    - tab "All editions 5" [selected]
    - tab "newsletter 4"
    - tab "Engineering 3"
    - tab "Techdome 2"
    - tab "case studies 1"
    - tab "products 1"
    - tab "n8n 1"
    - tab "learning 1"
    - tab "anniversary 1"
  - text: Showing
  - strong: "5"
  - text: of
  - strong: "5"
  - text: editions
  - link:
    - /url: /newsletter/meet-techdome-first-newsletter-2026-10-16
    - article:
      - 'img "Meet Techdome: what we build and how to start"'
      - text: Oct 16, 2026 2 min read
      - 'heading "Meet Techdome: what we build and how to start" [level=3]'
      - paragraph: Our case studies, our products, and a free path to learn n8n
      - paragraph: "A first look at Techdome: the case studies to explore, the products we run, and a free n8n learning path with our Skool community."
      - text: Techdome Engineering Read
  - link:
    - /url: /newsletter/techdome-turns-6-from-two-laptops-in-indore-to-three-countries-and-150-people
    - article:
      - 'img "Techdome Turns 6: From Two Laptops in Indore to Three Countries and 150+ People"'
      - text: Sep 25, 2026 2 min read
      - 'heading "Techdome Turns 6: From Two Laptops in Indore to Three Countries and 150+ People" [level=3]'
      - paragraph: Techdome's 6th Anniversary
      - paragraph: Six years ago Techdome started with two laptops in Indore. A look back at six years of engineering, our own products and automation.
      - text: Techdome Engineering Read
  - link:
    - /url: /newsletter/plug-and-play-automations-for-agencies-teams-what-systems-you-should-deploy-first
    - article:
      - 'img "Plug-and-Play Automations for Agencies & Teams: What Systems You Should Deploy First"'
      - text: November 3, 2025 5 min read
      - 'heading "Plug-and-Play Automations for Agencies & Teams: What Systems You Should Deploy First" [level=3]'
      - text: Techdome Solutions Read
  - link:
    - /url: /newsletter/introducing-nxtpitch-the-automation-freelancers-teams-have-been-waiting-for
    - article:
      - 'img "Introducing NxtPitch: The Automation Freelancers & Teams Have Been Waiting For"'
      - text: October 18, 2025 5 min read
      - 'heading "Introducing NxtPitch: The Automation Freelancers & Teams Have Been Waiting For" [level=3]'
      - text: Techdome Solutions Read
  - link:
    - /url: /newsletter/inside-techdomes-vision-for-2026-self-driven-automations-with-agentic-ai
    - article:
      - 'img "Inside Techdome’s Vision for 2026: Self-Driven Automations with Agentic AI"'
      - text: October 13, 2025 5 min read
      - 'heading "Inside Techdome’s Vision for 2026: Self-Driven Automations with Agentic AI" [level=3]'
      - text: Techdome Solutions Read
  - paragraph:
    - text: Looking for an earlier edition?
    - link "Browse the full archive":
      - /url: https://techdome.beehiiv.com
    - text: .
  - paragraph: Looking to collaborate with our engineering team or explore venture studio partnerships?
  - link "Get in touch with Techdome":
    - /url: /contact
- contentinfo:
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
  1  | import { test, expect } from '../../utils/fixtures';
  2  | import { SUBSCRIBE_ENDPOINT } from '../../pages/NewsletterPage';
  3  | import { CHAT_ENDPOINT } from '../../pages/ChatWidget';
  4  | 
  5  | /**
  6  |  * Script-injection checks.
  7  |  *
  8  |  * Deliberate scoping decision: payloads are exercised against the browser UI
  9  |  * with the backend MOCKED. We never send XSS payloads to Techdome's live API —
  10 |  * that would be unsolicited attack traffic against a third party's production
  11 |  * system, and could land a stored-XSS string in a real CRM/mailing list.
  12 |  * Server-side validation was checked separately with invalid-but-benign input
  13 |  * (see tests/integration/api-status.spec.ts).
  14 |  *
  15 |  * Note: the brief says "name field", but techdome.io has no form with a name
  16 |  * field. The two free-text inputs that exist are the newsletter email field and
  17 |  * the Pod chat box, so those are tested instead.
  18 |  */
  19 | const PAYLOADS = [
  20 |   '<script>alert(1)</script>',
  21 |   '"><img src=x onerror=alert(1)>',
  22 |   "<svg/onload=alert('xss')>",
  23 |   'javascript:alert(1)',
  24 | ];
  25 | 
  26 | test.describe('Script injection @US-018', () => {
  27 |   let dialogs: string[];
  28 | 
  29 |   test.beforeEach(async ({ page }) => {
  30 |     dialogs = [];
  31 |     // Any dialog at all means a payload executed. (Throwing inside the listener
  32 |     // would not fail the test reliably, so collect and assert in afterEach.)
  33 |     page.on('dialog', async (d) => {
  34 |       dialogs.push(`${d.type()}: ${d.message()}`);
  35 |       await d.dismiss();
  36 |     });
  37 |     await page.addInitScript(() => { (window as any).__xss = 0; });
  38 |   });
  39 | 
  40 |   test.afterEach(() => {
  41 |     expect(dialogs, 'JavaScript dialogs fired — injected script executed').toEqual([]);
  42 |   });
  43 | 
  44 |   for (const payload of PAYLOADS) {
  45 |     test(`newsletter email field rejects ${JSON.stringify(payload)} before it leaves the browser`, async ({ newsletterPage, page }) => {
  46 |       const sent: string[] = [];
  47 |       await page.route(SUBSCRIBE_ENDPOINT, (route) => { sent.push(route.request().postData() ?? ''); return route.fulfill({ status: 400, json: { success: false, message: 'x' } }); });
  48 |       await newsletterPage.open();
  49 |       await newsletterPage.subscribe(payload);
  50 |       await expect(newsletterPage.emailInput).toHaveJSProperty('validity.valid', false);
  51 |       expect(sent, 'payload should be blocked client-side').toEqual([]);
  52 |     });
  53 |   }
  54 | 
  55 |   test('server error messages are rendered as text, not HTML', async ({ newsletterPage, page }) => {
  56 |     // Simulates a backend that (wrongly) echoes input back in its error message.
  57 |     const evil = '<img src=x onerror="window.__xss=1"><b id="injected">bold</b>';
  58 |     await page.route(SUBSCRIBE_ENDPOINT, (route) => route.fulfill({ status: 400, json: { success: false, message: evil } }));
  59 |     await newsletterPage.open();
  60 |     await newsletterPage.subscribe('user@localhost');
  61 | 
> 62 |     await expect(page.getByRole('main').getByText(evil)).toBeVisible(); // shown literally
     |                                                          ^ Error: expect(locator).toBeVisible() failed
  63 |     await expect(page.locator('#injected')).toHaveCount(0);
  64 |     expect(await page.evaluate(() => (window as any).__xss)).toBe(0);
  65 |   });
  66 | 
  67 |   test('chat renders a script payload typed by the user as inert text', async ({ homePage, chat, page }) => {
  68 |     await page.route(CHAT_ENDPOINT, (route) => route.fulfill({ status: 500, json: { error: 'mocked' } }));
  69 |     await homePage.open();
  70 |     await chat.open();
  71 |     const payload = '<img src=x onerror="window.__xss=1" id="chat-injected">';
  72 |     await chat.send(payload);
  73 | 
  74 |     await expect(chat.dialog.getByText(payload)).toBeVisible();
  75 |     await expect(page.locator('#chat-injected')).toHaveCount(0);
  76 |     expect(await page.evaluate(() => (window as any).__xss)).toBe(0);
  77 |   });
  78 | 
  79 |   test('chat does not render executable HTML or javascript: links from the assistant response', async ({ homePage, chat, page }) => {
  80 |     // The assistant output is LLM-generated and therefore attacker-influenced (prompt injection).
  81 |     // Response contract is JSON { reply } — verified by probing the client with mocked variants.
  82 |     const evil = 'Sure-thing-marker <img src=x onerror="window.__xss=1" id="bot-injected"> [click me](javascript:window.__xss=2)';
  83 |     await page.route(CHAT_ENDPOINT, (route) => route.fulfill({ status: 200, json: { reply: evil } }));
  84 |     await homePage.open();
  85 |     await chat.open();
  86 |     await chat.send('hello');
  87 | 
  88 |     // Guard against a vacuous pass: the reply must actually have been rendered.
  89 |     await expect(chat.dialog.getByText(/Sure-thing-marker/)).toBeVisible();
  90 |     await expect(page.locator('#bot-injected')).toHaveCount(0);
  91 |     await expect(chat.dialog.locator('a[href^="javascript:" i]')).toHaveCount(0);
  92 |     expect(await page.evaluate(() => (window as any).__xss)).toBe(0);
  93 |   });
  94 | });
  95 | 
```