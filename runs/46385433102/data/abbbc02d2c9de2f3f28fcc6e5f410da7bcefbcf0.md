# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: integration/form-network.spec.ts >> Form → network integration @US-014 >> footer newsletter form on other pages tags a different utmSource
- Location: tests/integration/form-network.spec.ts:28:7

# Error details

```
TimeoutError: page.waitForRequest: Timeout 15000ms exceeded while waiting for event "request"
=========================== logs ===========================
waiting for request "**/api/newsletter/subscribe"
============================================================
```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - link "Skip to main content" [ref=e2] [cursor=pointer]:
    - /url: "#main-content"
  - banner [ref=e4]:
    - generic [ref=e5]:
      - link "Techdome Venture Studio — home" [ref=e6] [cursor=pointer]:
        - /url: /
        - generic [ref=e7]:
          - img "Techdome" [ref=e8]
          - generic [ref=e10]: Venture Studio
      - navigation "Primary" [ref=e11]:
        - button "Services" [ref=e13]
        - button "Portfolio" [ref=e18]
        - button "Insights" [ref=e23]
        - button "Company" [ref=e28]
        - link "Ventures" [ref=e32] [cursor=pointer]:
          - /url: /ventures
      - link "Contact Us" [ref=e34] [cursor=pointer]:
        - /url: /contact
  - main [ref=e39]:
    - generic [ref=e40]:
      - generic [ref=e41]:
        - generic [ref=e44]:
          - generic [ref=e45]:
            - generic [ref=e46]: Engineering foundry careers
            - heading "Build real venture software. Zero bureaucracy." [level=1] [ref=e49]:
              - generic [ref=e50]: Build
              - generic [ref=e51]: real
              - generic [ref=e52]: venture
              - generic [ref=e53]: software.
              - generic [ref=e54]: Zero
              - generic [ref=e55]: bureaucracy.
            - paragraph [ref=e57]: Techdome Solutions hires senior engineers and architects to build software that runs in production. We build software ventures and proprietary products and embed dedicated engineering pods in client teams.
            - generic [ref=e59]:
              - link "View open roles" [ref=e60] [cursor=pointer]:
                - /url: "#roles"
              - link "Meet the leadership" [ref=e64] [cursor=pointer]:
                - /url: /about#leadership
          - figure "Discovery awaits — Techdome team gathering" [ref=e70]:
            - img "Techdome engineers together at a company gathering" [ref=e72]
        - generic [ref=e76]:
          - generic [ref=e77]:
            - generic [ref=e78]: 80+
            - generic [ref=e80]: Full-time engineers
          - generic [ref=e81]:
            - generic [ref=e82]: "3"
            - generic [ref=e84]: Global hubs
          - generic [ref=e85]:
            - generic [ref=e86]: "2020"
            - generic [ref=e88]: Shipping since
          - generic [ref=e89]:
            - generic [ref=e90]: "31"
            - generic [ref=e92]: Open positions
      - generic [ref=e94]:
        - generic [ref=e95]:
          - generic [ref=e96]: Why join us
          - heading "The culture we wanted to work in." [level=2] [ref=e98]:
            - generic [ref=e99]: The
            - generic [ref=e100]: culture
            - generic [ref=e101]: we
            - generic [ref=e102]: wanted
            - generic [ref=e103]: to
            - generic [ref=e104]: work
            - generic [ref=e105]: in.
          - paragraph [ref=e107]: Autonomy, real product ownership, senior peers, and zero corporate fluff between you and the work.
        - list [ref=e108]:
          - listitem [ref=e109]:
            - generic [ref=e110]:
              - generic [ref=e115]: Senior Talent
              - heading "Passion for Innovation" [level=3] [ref=e116]
              - paragraph [ref=e117]: Join an engineering collective dedicated to advancing modern software architecture. At Techdome, you'll work on high-conviction venture projects, collaborate with senior architects, and expand your technical depth while solving mission-critical engineering challenges.
          - listitem [ref=e118]:
            - generic [ref=e119]:
              - generic [ref=e126]: Autonomous Pods
              - heading "Collaborative & Inclusive Culture" [level=3] [ref=e127]
              - paragraph [ref=e128]: Experience a high-trust engineering environment where architectural ideas are debated on merit, not seniority. Our transparent culture promotes open communication, autonomous pods, and zero bureaucratic red tape.
          - listitem [ref=e129]:
            - generic [ref=e130]:
              - generic [ref=e136]: Production-First
              - heading "Make a Meaningful Impact" [level=3] [ref=e137]
              - paragraph [ref=e138]: Contribute to software systems that power real-world enterprises, clinical health networks, and open-source developer platforms. At Techdome, your code ships directly to production and impacts thousands of end-users worldwide.
      - generic [ref=e140]:
        - generic [ref=e141]:
          - generic [ref=e142]:
            - generic [ref=e143]: Culture & growth
            - heading "Where the work feels worth doing." [level=2] [ref=e145]:
              - generic [ref=e146]: Where
              - generic [ref=e147]: the
              - generic [ref=e148]: work
              - generic [ref=e149]: feels
              - generic [ref=e150]: worth
              - generic [ref=e151]: doing.
            - paragraph [ref=e153]: We fund and engineer our own proprietary products and venture platforms on the same modern stack we deploy for global partners. You work directly with technical founders, not layers of non-technical management.
            - list [ref=e154]:
              - listitem [ref=e155]:
                - generic [ref=e156]: Competitive compensation with performance incentives.
              - listitem [ref=e161]:
                - generic [ref=e162]: Autonomous 3-person pods (Architect, Full-Stack, QA).
              - listitem [ref=e167]:
                - generic [ref=e168]: Access to cloud credits, enterprise AI models & testing labs.
              - listitem [ref=e173]:
                - generic [ref=e174]: Collaborative workspaces across India, the US and Dubai.
          - generic [ref=e179]:
            - figure "Pods at work — architecture reviewed before code ships." [ref=e181]:
              - img "Techdome engineers collaborating on production architecture" [ref=e183]
            - figure "Collaborative workspaces — designed for deep engineering focus." [ref=e187]:
              - img "The Techdome team together at the workspace" [ref=e189]
        - generic [ref=e193]:
          - link "Read articles Engineering Insights Check our engineering blog Explore our architecture breakdowns, AI pipeline patterns, and lessons learned shipping high-throughput production systems." [ref=e194] [cursor=pointer]:
            - /url: /insights
            - generic [ref=e195]: Read articles
            - generic [ref=e203]:
              - generic [ref=e204]: Engineering Insights
              - heading "Check our engineering blog" [level=3] [ref=e205]
              - paragraph [ref=e206]: Explore our architecture breakdowns, AI pipeline patterns, and lessons learned shipping high-throughput production systems.
          - link "Meet the team Founders & Leadership Meet the leadership team Meet Rahul Joshi, Gaurav Chouhan, and our core technical directors who mentor and build directly alongside our engineering pods." [ref=e207] [cursor=pointer]:
            - /url: /about#leadership
            - generic [ref=e208]: Meet the team
            - generic [ref=e219]:
              - generic [ref=e220]: Founders & Leadership
              - heading "Meet the leadership team" [level=3] [ref=e221]
              - paragraph [ref=e222]: Meet Rahul Joshi, Gaurav Chouhan, and our core technical directors who mentor and build directly alongside our engineering pods.
      - generic [ref=e224]:
        - generic [ref=e225]:
          - generic [ref=e226]: Current openings
          - heading "Open positions." [level=2] [ref=e228]:
            - generic [ref=e229]: Open
            - generic [ref=e230]: positions.
          - paragraph [ref=e232]: Engineers are reviewed on production code depth, architecture thinking, and problem-solving. Filter by team or search by role below.
        - generic [ref=e233]:
          - generic [ref=e234]:
            - textbox "Search roles, tech, or skills (e.g. Next.js, AWS, Python)..." [ref=e236]
            - generic [ref=e237]:
              - button "All 31" [ref=e238]:
                - generic [ref=e239]: All
                - generic [ref=e240]: "31"
              - button "Engineering 18" [ref=e241]:
                - generic [ref=e242]: Engineering
                - generic [ref=e243]: "18"
              - button "Business Development 3" [ref=e244]:
                - generic [ref=e245]: Business Development
                - generic [ref=e246]: "3"
              - button "Human Resources 3" [ref=e247]:
                - generic [ref=e248]: Human Resources
                - generic [ref=e249]: "3"
              - button "Design 2" [ref=e250]:
                - generic [ref=e251]: Design
                - generic [ref=e252]: "2"
              - button "Project Management 2" [ref=e253]:
                - generic [ref=e254]: Project Management
                - generic [ref=e255]: "2"
              - button "Quality Assurance 1" [ref=e256]:
                - generic [ref=e257]: Quality Assurance
                - generic [ref=e258]: "1"
              - button "Finance 2" [ref=e259]:
                - generic [ref=e260]: Finance
                - generic [ref=e261]: "2"
          - generic [ref=e263]:
            - text: Showing
            - strong [ref=e264]: "31"
            - text: positions
          - generic [ref=e265]:
            - generic [ref=e267]:
              - generic [ref=e268]:
                - generic [ref=e269]:
                  - generic [ref=e270]: Engineering
                  - generic [ref=e271]: ·
                  - generic [ref=e272]: Indore / Hyderabad
                  - generic [ref=e276]: ·
                  - generic [ref=e277]: 5+ yrs
                  - generic [ref=e281]: ·
                  - generic [ref=e282]: Full-time
                - heading "Software Architect" [level=3] [ref=e283]
                - paragraph [ref=e284]: "Experience: 6+ years in software engineering with proven architecture ownership Employment Type: Full-time Tech stack: Node.js, React.js, Next.js, TypeScript, PostgreSQL, Azure / AWS / GCP, Kubernetes, IaC About Techdome Techdome…"
              - link "Apply for role" [ref=e287] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/172113
            - generic [ref=e293]:
              - generic [ref=e294]:
                - generic [ref=e295]:
                  - generic [ref=e296]: Business Development
                  - generic [ref=e297]: ·
                  - generic [ref=e298]: Hyderabad / Indore
                  - generic [ref=e302]: ·
                  - generic [ref=e303]: 2+ years
                  - generic [ref=e307]: ·
                  - generic [ref=e308]: Full-time
                - heading "Business Development Executive – Online Bidding & Lead Generation (Upwork, IT Services)" [level=3] [ref=e309]
                - paragraph [ref=e310]: "Experience: 2+ years in business development or online bidding at an IT services company or agency Shift: Willingness to work US hours Focus: Upwork and freelance-platform bidding, proposal writing, lead qualification, closing…"
              - link "Apply for role" [ref=e313] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/172052
            - generic [ref=e319]:
              - generic [ref=e320]:
                - generic [ref=e321]:
                  - generic [ref=e322]: Engineering
                  - generic [ref=e323]: ·
                  - generic [ref=e324]: Hyderabad / Indore
                  - generic [ref=e328]: ·
                  - generic [ref=e329]: 3+ years
                  - generic [ref=e333]: ·
                  - generic [ref=e334]: Full-time
                - heading "Technical Product Manager – Generative AI (LLM, RAG & AI Agents)" [level=3] [ref=e335]
                - paragraph [ref=e336]: "Experience: 3+ years as a Product Manager delivering enterprise software, with hands-on GenAI exposure Focus: GenAI product delivery, LLM/RAG/agent productionisation, cross-functional leadership, risk and change control Tools:…"
              - link "Apply for role" [ref=e339] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/172051
            - generic [ref=e345]:
              - generic [ref=e346]:
                - generic [ref=e347]:
                  - generic [ref=e348]: Engineering
                  - generic [ref=e349]: ·
                  - generic [ref=e350]: Hyderabad / Indore
                  - generic [ref=e354]: ·
                  - generic [ref=e355]: 4+ years
                  - generic [ref=e359]: ·
                  - generic [ref=e360]: Full-time
                - heading "Senior Full-Stack Engineer – React, Next.js, Node.js (TypeScript), PostgreSQL & Azure" [level=3] [ref=e361]
                - paragraph [ref=e362]: "Experience: 4+ years in full-stack web development, including team leadership Tech stack: React, Next.js, Node.js, TypeScript, Express, PostgreSQL, Microsoft Azure, Docker, CI/CD Focus: End-to-end feature ownership, system…"
              - link "Apply for role" [ref=e365] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/172050
            - generic [ref=e371]:
              - generic [ref=e372]:
                - generic [ref=e373]:
                  - generic [ref=e374]: Engineering
                  - generic [ref=e375]: ·
                  - generic [ref=e376]: Hyderabad / Indore
                  - generic [ref=e380]: ·
                  - generic [ref=e381]: 2+ years
                  - generic [ref=e385]: ·
                  - generic [ref=e386]: Full-time
                - heading "Technical Support Executive - PST Shift" [level=3] [ref=e387]
                - paragraph [ref=e388]: "Shift: US Pacific Time (PT) hours Experience: 2+ years in technical support, helpdesk or client support Focus: L1/L2 application support, ticket triage, SLA management, healthcare (EMR) and SaaS products Tools: Zendesk, Freshdesk…"
              - link "Apply for role" [ref=e391] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/172049
            - generic [ref=e397]:
              - generic [ref=e398]:
                - generic [ref=e399]:
                  - generic [ref=e400]: Business Development
                  - generic [ref=e401]: ·
                  - generic [ref=e402]: Hyderabad / Indore
                  - generic [ref=e406]: ·
                  - generic [ref=e407]: 2+ years
                  - generic [ref=e411]: ·
                  - generic [ref=e412]: Full-time
                - heading "Growth Marketing Manager – B2B Demand Generation, Performance Marketing & SEO/GEO" [level=3] [ref=e413]
                - paragraph [ref=e414]: "Experience: 2–5 years in B2B digital marketing Focus: Paid media (Google, LinkedIn, Meta), SEO, AEO & GEO (AI search), marketing automation, pipeline analytics Core stack: Google Ads, LinkedIn Ads, GA4, GTM, Search Console,…"
              - link "Apply for role" [ref=e417] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/172048
            - generic [ref=e423]:
              - generic [ref=e424]:
                - generic [ref=e425]:
                  - generic [ref=e426]: Business Development
                  - generic [ref=e427]: ·
                  - generic [ref=e428]: Hyderabad / Indore
                  - generic [ref=e432]: ·
                  - generic [ref=e433]: 2+ years
                  - generic [ref=e437]: ·
                  - generic [ref=e438]: Full-time
                - heading "Digital Marketing & Content Executive – Social Media, Shopify & Email Marketing (AI-Powered)" [level=3] [ref=e439]
                - paragraph [ref=e440]: "Engagement: Client-facing role for an e-commerce & retail brand Focus: Social media content, short-form video, Shopify & TikTok Shop listings, Klaviyo/Mailchimp email, SMS & WhatsApp marketing Core stack: GoHighLevel (GHL),…"
              - link "Apply for role" [ref=e443] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/172047
            - generic [ref=e449]:
              - generic [ref=e450]:
                - generic [ref=e451]:
                  - generic [ref=e452]: Human Resources
                  - generic [ref=e453]: ·
                  - generic [ref=e454]: Hyderabad / Indore
                  - generic [ref=e458]: ·
                  - generic [ref=e459]: 0-1.5 yrs
                  - generic [ref=e463]: ·
                  - generic [ref=e464]: Full-time
                - heading "IT Recruiter – AI-Powered Hiring with JustInterview.ai" [level=3] [ref=e465]
                - paragraph [ref=e466]: "Location: Indore / Hyderabad Experience: 0–1.5 years (internship experience counts) Employment Type: Full-time Joining: Immediate joiners preferred Tools: JustInterview.ai (JIA), Keka, LinkedIn, Naukri, Boolean search Most…"
              - link "Apply for role" [ref=e469] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/172001
            - generic [ref=e475]:
              - generic [ref=e476]:
                - generic [ref=e477]:
                  - generic [ref=e478]: Engineering
                  - generic [ref=e479]: ·
                  - generic [ref=e480]: Indore / Hyderabad
                  - generic [ref=e484]: ·
                  - generic [ref=e485]: 6+ yrs
                  - generic [ref=e489]: ·
                  - generic [ref=e490]: Full-time
                - heading "Principle Engineer" [level=3] [ref=e491]
                - paragraph [ref=e492]: The Role Our clients build in healthcare, fintech, and payments, where an architecture mistake can become a compliance failure. As Principal Engineer, you’ll be the person who makes those architecture calls.
              - link "Apply for role" [ref=e495] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/171303
            - generic [ref=e501]:
              - generic [ref=e502]:
                - generic [ref=e503]:
                  - generic [ref=e504]: Design
                  - generic [ref=e505]: ·
                  - generic [ref=e506]: Indore / Hyderabad
                  - generic [ref=e510]: ·
                  - generic [ref=e511]: 4 - 8 yrs
                  - generic [ref=e515]: ·
                  - generic [ref=e516]: Full-time
                - heading "UI/UX Designer" [level=3] [ref=e517]
                - paragraph [ref=e518]: Why this role matters AI is only useful if people understand it, trust it, and can act on it. As our UI/UX Designer, you’ll shape how analysts, reviewers, and executives work alongside AI, from conversational interfaces to…
              - link "Apply for role" [ref=e521] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/170144
            - generic [ref=e527]:
              - generic [ref=e528]:
                - generic [ref=e529]:
                  - generic [ref=e530]: Engineering
                  - generic [ref=e531]: ·
                  - generic [ref=e532]: Hyderabad / Indore
                  - generic [ref=e536]: ·
                  - generic [ref=e537]: 3 - 8 yrs
                  - generic [ref=e541]: ·
                  - generic [ref=e542]: Full-time
                - heading "Data Engineer" [level=3] [ref=e543]
                - paragraph [ref=e544]: "Why this role matters Every AI agent, scorecard, and dashboard we deliver is only as good as the data underneath it. As a Data Engineer, you’ll build that foundation: the pipelines, connectors, indexes, vector stores, and data…"
              - link "Apply for role" [ref=e547] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/170143
            - generic [ref=e553]:
              - generic [ref=e554]:
                - generic [ref=e555]:
                  - generic [ref=e556]: Project Management
                  - generic [ref=e557]: ·
                  - generic [ref=e558]: Hyderabad / Indore
                  - generic [ref=e562]: ·
                  - generic [ref=e563]: 4 - 8 yrs
                  - generic [ref=e567]: ·
                  - generic [ref=e568]: Full-time
                - heading "Business Analyst" [level=3] [ref=e569]
                - paragraph [ref=e570]: Why this role matters AI products only succeed when they solve the right problem in a way people can trust. As our Business Analyst, you’ll be the bridge between business intent and what gets built, turning ambiguous needs into…
              - link "Apply for role" [ref=e573] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/170112
            - generic [ref=e579]:
              - generic [ref=e580]:
                - generic [ref=e581]:
                  - generic [ref=e582]: Engineering
                  - generic [ref=e583]: ·
                  - generic [ref=e584]: Hyderabad / Indore / Mumbai / Remote
                  - generic [ref=e588]: ·
                  - generic [ref=e589]: 5+ yrs
                  - generic [ref=e593]: ·
                  - generic [ref=e594]: Full-time
                - heading "Sitecore Developer" [level=3] [ref=e595]
                - paragraph [ref=e596]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e599] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168389
            - generic [ref=e605]:
              - generic [ref=e606]:
                - generic [ref=e607]:
                  - generic [ref=e608]: Engineering
                  - generic [ref=e609]: ·
                  - generic [ref=e610]: Hyderabad / Indore
                  - generic [ref=e614]: ·
                  - generic [ref=e615]: 5+ yrs
                  - generic [ref=e619]: ·
                  - generic [ref=e620]: Full-time
                - heading "Salesforce Developer / Consultant" [level=3] [ref=e621]
                - paragraph [ref=e622]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e625] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168381
            - generic [ref=e631]:
              - generic [ref=e632]:
                - generic [ref=e633]:
                  - generic [ref=e634]: Engineering
                  - generic [ref=e635]: ·
                  - generic [ref=e636]: Hyderabad / Indore / Mumbai / Remote
                  - generic [ref=e640]: ·
                  - generic [ref=e641]: 5+ yrs
                  - generic [ref=e645]: ·
                  - generic [ref=e646]: Full-time
                - heading "DevOps / Infrastructure Engineer" [level=3] [ref=e647]
                - paragraph [ref=e648]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e651] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168376
            - generic [ref=e657]:
              - generic [ref=e658]:
                - generic [ref=e659]:
                  - generic [ref=e660]: Engineering
                  - generic [ref=e661]: ·
                  - generic [ref=e662]: Hyderabad / Indore / Remote / Mumbai
                  - generic [ref=e666]: ·
                  - generic [ref=e667]: 5+ yrs
                  - generic [ref=e671]: ·
                  - generic [ref=e672]: Full-time
                - heading "ServiceNow Architect" [level=3] [ref=e673]
                - paragraph [ref=e674]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e677] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168374
            - generic [ref=e683]:
              - generic [ref=e684]:
                - generic [ref=e685]:
                  - generic [ref=e686]: Engineering
                  - generic [ref=e687]: ·
                  - generic [ref=e688]: Hyderabad / Indore / Mumbai / Remote
                  - generic [ref=e692]: ·
                  - generic [ref=e693]: 5+ yrs
                  - generic [ref=e697]: ·
                  - generic [ref=e698]: Full-time
                - heading "Full Stack Developer" [level=3] [ref=e699]
                - paragraph [ref=e700]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e703] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168372
            - generic [ref=e709]:
              - generic [ref=e710]:
                - generic [ref=e711]:
                  - generic [ref=e712]: Engineering
                  - generic [ref=e713]: ·
                  - generic [ref=e714]: Hyderabad / Indore / Mumbai / Remote
                  - generic [ref=e718]: ·
                  - generic [ref=e719]: 5+ yrs
                  - generic [ref=e723]: ·
                  - generic [ref=e724]: Full-time
                - heading "AI/ML Engineer" [level=3] [ref=e725]
                - paragraph [ref=e726]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e729] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168363
            - generic [ref=e735]:
              - generic [ref=e736]:
                - generic [ref=e737]:
                  - generic [ref=e738]: Engineering
                  - generic [ref=e739]: ·
                  - generic [ref=e740]: Hyderabad / Indore / Mumbai / Remote
                  - generic [ref=e744]: ·
                  - generic [ref=e745]: 5+ yrs
                  - generic [ref=e749]: ·
                  - generic [ref=e750]: Full-time
                - heading "Python Developer" [level=3] [ref=e751]
                - paragraph [ref=e752]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e755] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168348
            - generic [ref=e761]:
              - generic [ref=e762]:
                - generic [ref=e763]:
                  - generic [ref=e764]: Engineering
                  - generic [ref=e765]: ·
                  - generic [ref=e766]: Hyderabad / Indore / Mumbai / Remote
                  - generic [ref=e770]: ·
                  - generic [ref=e771]: 5+ yrs
                  - generic [ref=e775]: ·
                  - generic [ref=e776]: Full-time
                - heading "Data Engineer" [level=3] [ref=e777]
                - paragraph [ref=e778]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e781] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168347
            - generic [ref=e787]:
              - generic [ref=e788]:
                - generic [ref=e789]:
                  - generic [ref=e790]: Engineering
                  - generic [ref=e791]: ·
                  - generic [ref=e792]: Hyderabad
                  - generic [ref=e796]: ·
                  - generic [ref=e797]: 5+ yrs
                  - generic [ref=e801]: ·
                  - generic [ref=e802]: Full-time
                - heading "Data Architect" [level=3] [ref=e803]
                - paragraph [ref=e804]: About Techdome Techdome Solutions Pvt. Ltd. is a technology consultancy and product engineering company founded in 2020 and headquartered in Indore.
              - link "Apply for role" [ref=e807] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/168345
            - generic [ref=e813]:
              - generic [ref=e814]:
                - generic [ref=e815]:
                  - generic [ref=e816]: Engineering
                  - generic [ref=e817]: ·
                  - generic [ref=e818]: Hyderabad / Indore
                  - generic [ref=e822]: ·
                  - generic [ref=e823]: 10+ yrs
                  - generic [ref=e827]: ·
                  - generic [ref=e828]: Full-time
                - heading "Data Architect" [level=3] [ref=e829]
                - paragraph [ref=e830]: "Position: Data Architect (Supply Chain) Employment Type: Contract + Remote Domain: Supply Chain / Logistics / Manufacturing Technology Stack: Microsoft Azure, Azure Data Services, Databricks Position Summary We are seeking an…"
              - link "Apply for role" [ref=e833] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/166854
            - generic [ref=e839]:
              - generic [ref=e840]:
                - generic [ref=e841]:
                  - generic [ref=e842]: Human Resources
                  - generic [ref=e843]: ·
                  - generic [ref=e844]: Hyderabad
                  - generic [ref=e848]: ·
                  - generic [ref=e849]: 0-1 yrs
                  - generic [ref=e853]: ·
                  - generic [ref=e854]: Internship
                - heading "HR Operations Intern" [level=3] [ref=e855]
                - paragraph [ref=e856]: About Techdome Techdome is a fast-growing Product Venture. We’re looking for a motivated fresher to join our People Operations team and learn how HR runs in a scaling tech company, with hands-on exposure from day one.
              - link "Apply for role" [ref=e859] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/166604
            - generic [ref=e865]:
              - generic [ref=e866]:
                - generic [ref=e867]:
                  - generic [ref=e868]: Quality Assurance
                  - generic [ref=e869]: ·
                  - generic [ref=e870]: Remote / Hyderabad / Indore
                  - generic [ref=e874]: ·
                  - generic [ref=e875]: 5+ yrs
                  - generic [ref=e879]: ·
                  - generic [ref=e880]: Full-time
                - heading "QA Analyst" [level=3] [ref=e881]
                - paragraph [ref=e882]: Role Overview We are looking for an experienced QA Analyst / Test Analyst with hands-on SOFICO Miles experience to support quality assurance and testing activities for a client in the automotive leasing industry.
              - link "Apply for role" [ref=e885] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/166423
            - generic [ref=e891]:
              - generic [ref=e892]:
                - generic [ref=e893]:
                  - generic [ref=e894]: Engineering
                  - generic [ref=e895]: ·
                  - generic [ref=e896]: Noida
                  - generic [ref=e900]: ·
                  - generic [ref=e901]: 15+ yrs
                  - generic [ref=e905]: ·
                  - generic [ref=e906]: Full-time
                - heading "Solution Architect" [level=3] [ref=e907]
                - paragraph [ref=e908]: Role Overview We are looking for a hands-on Software Architect to own the end-to-end architecture of a multi-tenant AI platform, including the integration bus, semantic layer, agent runtime, workflow engine, and data stores.
              - link "Apply for role" [ref=e911] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/166393
            - generic [ref=e917]:
              - generic [ref=e918]:
                - generic [ref=e919]:
                  - generic [ref=e920]: Finance
                  - generic [ref=e921]: ·
                  - generic [ref=e922]: Hyderabad / Indore
                  - generic [ref=e926]: ·
                  - generic [ref=e927]: 0-2 yrs
                  - generic [ref=e931]: ·
                  - generic [ref=e932]: Full-time
                - heading "Chartered Accountant – Finance & Compliance" [level=3] [ref=e933]
                - paragraph [ref=e934]: About Techdome Techdome is a product-driven technology company building AI-first solutions across Healthcare, FinTech, HRTech, Payments, and Enterprise SaaS.
              - link "Apply for role" [ref=e937] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/164874
            - generic [ref=e943]:
              - generic [ref=e944]:
                - generic [ref=e945]:
                  - generic [ref=e946]: Engineering
                  - generic [ref=e947]: ·
                  - generic [ref=e948]: Hyderabad / Indore
                  - generic [ref=e952]: ·
                  - generic [ref=e953]: 6+ Months
                  - generic [ref=e957]: ·
                  - generic [ref=e958]: Internship
                - heading "Quality Assurance Engineer Intern" [level=3] [ref=e959]
                - paragraph [ref=e960]: About Techdome Techdome (founded 2020) builds products from scratch for clients, scales existing ones, and builds its own — Sparrow (API testing), Catalyst AI (ERP), Saral Funding (fintech), and JustInterview.ai (AI hiring).
              - link "Apply for role" [ref=e963] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/164306
            - generic [ref=e969]:
              - generic [ref=e970]:
                - generic [ref=e971]:
                  - generic [ref=e972]: Project Management
                  - generic [ref=e973]: ·
                  - generic [ref=e974]: Hyderabad / Indore
                  - generic [ref=e978]: ·
                  - generic [ref=e979]: 4-6 yrs
                  - generic [ref=e983]: ·
                  - generic [ref=e984]: Full-time
                - heading "Business Analyst" [level=3] [ref=e985]
                - paragraph [ref=e986]: "Role summary: The Business Analyst turns business intent into clear, testable requirements for AI and data products, and keeps the backlog, stakeholders, and validation aligned from discovery through UAT."
              - link "Apply for role" [ref=e989] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/164191
            - generic [ref=e995]:
              - generic [ref=e996]:
                - generic [ref=e997]:
                  - generic [ref=e998]: Human Resources
                  - generic [ref=e999]: ·
                  - generic [ref=e1000]: Hyderabad
                  - generic [ref=e1004]: ·
                  - generic [ref=e1005]: 2-4 yrs
                  - generic [ref=e1009]: ·
                  - generic [ref=e1010]: Full-time
                - heading "HR Operations Executive" [level=3] [ref=e1011]
                - paragraph [ref=e1012]: At Techdome, a fast-growing Product Venture, you'll own the people operations that keep our scaling tech team running smoothly — onboarding, HR systems, compliance, and the full employee lifecycle.
              - link "Apply for role" [ref=e1015] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/163379
            - generic [ref=e1021]:
              - generic [ref=e1022]:
                - generic [ref=e1023]:
                  - generic [ref=e1024]: Design
                  - generic [ref=e1025]: ·
                  - generic [ref=e1026]: Hyderabad / Indore
                  - generic [ref=e1030]: ·
                  - generic [ref=e1031]: 1+ yrs
                  - generic [ref=e1035]: ·
                  - generic [ref=e1036]: Full-time
                - heading "Graphic Designer" [level=3] [ref=e1037]
                - paragraph [ref=e1038]: About Techdome Techdome is a product-driven technology company building AI-first solutions across Healthcare, FinTech, HRTech, Payments, and Enterprise SaaS.
              - link "Apply for role" [ref=e1041] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/162242
            - generic [ref=e1047]:
              - generic [ref=e1048]:
                - generic [ref=e1049]:
                  - generic [ref=e1050]: Finance
                  - generic [ref=e1051]: ·
                  - generic [ref=e1052]: Dewas
                  - generic [ref=e1056]: ·
                  - generic [ref=e1057]: 1-2 yrs
                  - generic [ref=e1061]: ·
                  - generic [ref=e1062]: Full-time
                - heading "Accountant – GST & Inventory" [level=3] [ref=e1063]
                - paragraph [ref=e1064]: "Location: Near Dewas, Madhya Pradesh (Hybrid flexibility available) Experience: 1–2 Years Compensation: ₹20,000 – ₹25,000 / month Employment Type: Full-Time About the Role We are looking for a responsible, detail-oriented…"
              - link "Apply for role" [ref=e1067] [cursor=pointer]:
                - /url: https://techdome.keka.com/careers/jobdetails/162226
          - paragraph [ref=e1072]:
            - text: We will use your details only to process your job application and keep them for up to 12 months. See our Candidate Privacy Notice. For any privacy request, write to
            - link "grievance@techdome.net.in" [ref=e1074] [cursor=pointer]:
              - /url: mailto:grievance@techdome.net.in
            - text: .
  - contentinfo [ref=e1075]:
    - generic [ref=e1076]:
      - generic [ref=e1078]:
        - generic [ref=e1079]:
          - heading "Subscribe to our newsletter" [level=2] [ref=e1084]
          - paragraph [ref=e1085]: Bi-weekly architectural breakdowns, system design notes and engineering insights.
        - generic [ref=e1088]:
          - generic [ref=e1089]:
            - textbox "Enter your work email" [ref=e1091]
            - button "Subscribe" [ref=e1092] [cursor=pointer]
          - generic [ref=e1094] [cursor=pointer]:
            - checkbox "I agree to receive updates from Techdome. I can unsubscribe at any time." [ref=e1095]
            - generic [ref=e1096]: I agree to receive updates from Techdome. I can unsubscribe at any time.
          - generic [ref=e1098]:
            - text: Every other Monday. Unsubscribe anytime.
            - link "Privacy Notice" [ref=e1099] [cursor=pointer]:
              - /url: /privacy
      - generic [ref=e1100]:
        - generic [ref=e1101]:
          - link "Techdome Product venture studio" [ref=e1102] [cursor=pointer]:
            - /url: /
            - img "Techdome" [ref=e1103]
            - generic [ref=e1104]: Product venture studio
          - paragraph [ref=e1105]: "We build software ventures two ways: our own products, and yours. Senior engineering pods, a proven blueprint, and production AI automation."
          - link "Book a 30-minute call" [ref=e1106] [cursor=pointer]:
            - /url: /contact
          - generic [ref=e1110]:
            - link "WhatsApp" [ref=e1111] [cursor=pointer]:
              - /url: /go/whatsapp
            - link "+91 9652049922" [ref=e1115] [cursor=pointer]:
              - /url: tel:+919652049922
          - link "Techdome, 3rd floor, 91springboard, Laxmi Cyber City, Whitefields, Kondapur, HITEC City, Hyderabad, Telangana 500084" [ref=e1120] [cursor=pointer]:
            - /url: https://www.google.com/maps/search/?api=1&query=17.45731%2C78.36569
          - generic [ref=e1125]:
            - link "Upwork $300K+ · 100% Upwork" [ref=e1126] [cursor=pointer]:
              - /url: https://www.upwork.com/agencies/techdome
              - img "Upwork" [ref=e1127]
              - generic [ref=e1129]: $300K+ · 100% Upwork
            - link [ref=e1130] [cursor=pointer]:
              - /url: https://clutch.co/profile/techdome
              - img "Clutch verified agency profile" [ref=e1131]
              - generic [aria-hidden] [ref=e1132]: Clutch
        - generic [ref=e1133]:
          - navigation "Services" [ref=e1134]:
            - heading [level=2] [ref=e1135]:
              - link "Services" [ref=e1136] [cursor=pointer]:
                - /url: /services
            - list [ref=e1140]:
              - listitem [ref=e1141]:
                - link "Venture Studio" [ref=e1142] [cursor=pointer]:
                  - /url: /studio
              - listitem [ref=e1144]:
                - link "Techdome Ventures (fund)" [ref=e1145] [cursor=pointer]:
                  - /url: /ventures
              - listitem [ref=e1147]:
                - link "MVP development" [ref=e1148] [cursor=pointer]:
                  - /url: /studio#mvp
              - listitem [ref=e1150]:
                - link "Staff Augmentation" [ref=e1151] [cursor=pointer]:
                  - /url: /staff-augmentation
              - listitem [ref=e1153]:
                - link "Hire React developers" [ref=e1154] [cursor=pointer]:
                  - /url: /staff-augmentation#role-react-nextjs
              - listitem [ref=e1156]:
                - link "Hire Node.js developers" [ref=e1157] [cursor=pointer]:
                  - /url: /staff-augmentation#role-nodejs-backend
              - listitem [ref=e1159]:
                - link "Techdome Automation (n8n & AI) Moat" [ref=e1160] [cursor=pointer]:
                  - /url: /automation
                  - generic [ref=e1161]: Techdome Automation (n8n & AI)
                  - generic [ref=e1162]: Moat
              - listitem [ref=e1163]:
                - link "GCC Services" [ref=e1164] [cursor=pointer]:
                  - /url: /gcc
              - listitem [ref=e1166]:
                - link "Pricing" [ref=e1167] [cursor=pointer]:
                  - /url: /pricing
              - listitem [ref=e1169]:
                - link "AI voice agents" [ref=e1170] [cursor=pointer]:
                  - /url: /automation#ai-voice-agents
          - navigation "Industries" [ref=e1172]:
            - heading [level=2] [ref=e1173]:
              - link "Industries" [ref=e1174] [cursor=pointer]:
                - /url: /work
            - list [ref=e1178]:
              - listitem [ref=e1179]:
                - link "Healthcare" [ref=e1180] [cursor=pointer]:
                  - /url: /industries/healthcare-software-development
              - listitem [ref=e1182]:
                - link "Enterprise & ERP" [ref=e1183] [cursor=pointer]:
                  - /url: /work?domain=Enterprise%20%26%20ERP#case-studies
              - listitem [ref=e1185]:
                - link "AI & Automation" [ref=e1186] [cursor=pointer]:
                  - /url: /work?domain=AI%20%26%20Automation#case-studies
              - listitem [ref=e1188]:
                - link "FinTech" [ref=e1189] [cursor=pointer]:
                  - /url: /work?domain=FinTech#case-studies
              - listitem [ref=e1191]:
                - link "Consumer & Marketplace" [ref=e1192] [cursor=pointer]:
                  - /url: /work?domain=Consumer%20%26%20Marketplace#case-studies
              - listitem [ref=e1194]:
                - link "Public Sector" [ref=e1195] [cursor=pointer]:
                  - /url: /work?domain=Public%20Sector#case-studies
              - listitem [ref=e1197]:
                - link "Education" [ref=e1198] [cursor=pointer]:
                  - /url: /work?domain=EdTech%20%26%20Education#case-studies
              - listitem [ref=e1200]:
                - link "Telehealth" [ref=e1201] [cursor=pointer]:
                  - /url: /industries/telehealth-software-development
          - navigation "Products" [ref=e1203]:
            - heading [level=2] [ref=e1204]:
              - link "Products" [ref=e1205] [cursor=pointer]:
                - /url: /products
            - list [ref=e1209]:
              - listitem [ref=e1210]:
                - 'link "Sparrow PH #4 ×2" [ref=e1211] [cursor=pointer]':
                  - /url: /products/sparrow
                  - generic [ref=e1212]: Sparrow
                  - generic [ref=e1213]: "PH #4 ×2"
              - listitem [ref=e1214]:
                - link "JustInterview.ai" [ref=e1215] [cursor=pointer]:
                  - /url: /products/justinterview-ai
              - listitem [ref=e1217]:
                - link "Saral Funding" [ref=e1218] [cursor=pointer]:
                  - /url: /products/saral-funding
              - listitem [ref=e1220]:
                - link "Geolytics" [ref=e1221] [cursor=pointer]:
                  - /url: /products/geolytics
              - listitem [ref=e1223]:
                - link "Aether Voice" [ref=e1224] [cursor=pointer]:
                  - /url: /products/aether-voice
              - listitem [ref=e1226]:
                - link "Catalyst" [ref=e1227] [cursor=pointer]:
                  - /url: /products/catalyst
              - listitem [ref=e1229]:
                - link "ARC Studio OS" [ref=e1230] [cursor=pointer]:
                  - /url: /products/arc
          - navigation "Company" [ref=e1232]:
            - heading "Company" [level=2] [ref=e1233]
            - list [ref=e1234]:
              - listitem [ref=e1235]:
                - link "About & entities" [ref=e1236] [cursor=pointer]:
                  - /url: /about
              - listitem [ref=e1238]:
                - link "Portfolio" [ref=e1239] [cursor=pointer]:
                  - /url: /work
              - listitem [ref=e1241]:
                - link "Engineering insights" [ref=e1242] [cursor=pointer]:
                  - /url: /insights
              - listitem [ref=e1244]:
                - link "Topics" [ref=e1245] [cursor=pointer]:
                  - /url: /topics
              - listitem [ref=e1247]:
                - link "Glossary" [ref=e1248] [cursor=pointer]:
                  - /url: /glossary
              - listitem [ref=e1250]:
                - link "Free tools" [ref=e1251] [cursor=pointer]:
                  - /url: /tools
              - listitem [ref=e1253]:
                - link "n8n templates" [ref=e1254] [cursor=pointer]:
                  - /url: /automation/templates
              - listitem [ref=e1256]:
                - link "Newsletter" [ref=e1257] [cursor=pointer]:
                  - /url: /newsletter
              - listitem [ref=e1259]:
                - link "Life at Techdome" [ref=e1260] [cursor=pointer]:
                  - /url: /life-at-techdome
              - listitem [ref=e1262]:
                - link "Careers Hiring" [ref=e1263] [cursor=pointer]:
                  - /url: /careers
                  - generic [ref=e1264]: Careers
                  - generic [ref=e1265]: Hiring
              - listitem [ref=e1266]:
                - link "FAQ" [ref=e1267] [cursor=pointer]:
                  - /url: /faq
      - paragraph [ref=e1269]:
        - link "Privacy Notice" [ref=e1270] [cursor=pointer]:
          - /url: /privacy
        - text: "|"
        - generic [ref=e1271]: "Grievance Officer: Abhishek Mishra"
        - text: "|"
        - link "grievance@techdome.net.in" [ref=e1273] [cursor=pointer]:
          - /url: mailto:grievance@techdome.net.in
      - generic [ref=e1274]:
        - generic [ref=e1275]:
          - generic [ref=e1276]:
            - link "Techdome on LinkedIn" [ref=e1277] [cursor=pointer]:
              - /url: https://www.linkedin.com/company/techdome-solutions
              - img "LinkedIn" [ref=e1278]
            - link "Techdome on X" [ref=e1280] [cursor=pointer]:
              - /url: https://x.com/techdomesolves
              - img "X (Twitter)" [ref=e1281]
            - link "Techdome on Instagram" [ref=e1283] [cursor=pointer]:
              - /url: https://www.instagram.com/techdome.io/
              - img "Instagram" [ref=e1284]
            - link "Techdome on GitHub" [ref=e1287] [cursor=pointer]:
              - /url: https://github.com/techdome-io
              - img "GitHub" [ref=e1288]
            - link "Techdome on Facebook" [ref=e1290] [cursor=pointer]:
              - /url: https://www.facebook.com/techdomesolutions
              - img "Facebook" [ref=e1291]
            - link "Techdome on YouTube" [ref=e1293] [cursor=pointer]:
              - /url: https://www.youtube.com/@automationsbyrahul
              - img "YouTube" [ref=e1294]
          - paragraph [ref=e1296]: © 2026 Techdome Solutions. All rights reserved.
        - navigation "Legal" [ref=e1297]:
          - link "Privacy Policy" [ref=e1298] [cursor=pointer]:
            - /url: /privacy
          - link "Terms of Use" [ref=e1299] [cursor=pointer]:
            - /url: /terms
          - link "Cookie Policy" [ref=e1300] [cursor=pointer]:
            - /url: /cookie-policy
          - button "Cookie settings" [ref=e1301]
          - link "Security" [ref=e1302] [cursor=pointer]:
            - /url: /security
          - link "Client reviews" [ref=e1303] [cursor=pointer]:
            - /url: /reviews
          - link "Sitemap" [ref=e1304] [cursor=pointer]:
            - /url: /sitemap.xml
      - generic [ref=e1305]:
        - generic "ISO Accredited" [ref=e1306]:
          - img "ISO Accredited" [ref=e1307]
          - generic [ref=e1313]: ISO
        - generic "DPIIT Recognized" [ref=e1314]:
          - img "DPIIT Recognized" [ref=e1315]:
            - generic [ref=e1320]: DPIIT
            - generic [ref=e1321]: GOVT. OF INDIA
          - generic [ref=e1322]: DPIIT
        - link [ref=e1323] [cursor=pointer]:
          - /url: https://startupbenchmarks.com/product/techdome
          - img "Startup Benchmarks" [ref=e1324]
        - link [ref=e1325] [cursor=pointer]:
          - /url: https://startupbase.io/products/techdome-solutions?utm_source=startupbase&utm_medium=badge&utm_campaign=launch-badge-neutral
          - img "Launched on StartupBase" [ref=e1326]
        - link [ref=e1327] [cursor=pointer]:
          - /url: https://postmake.io/submit
          - img "Featured on the Postmake directory" [ref=e1328]
        - link [ref=e1329] [cursor=pointer]:
          - /url: https://techbehemoths.com/company/techdome
          - img "TechBehemoths Verification" [ref=e1330]
  - alert [ref=e1331]
  - button "Open Pod chat" [ref=e1332]
  - region "Cookie banner" [ref=e1340]:
    - generic [ref=e1341]:
      - paragraph [ref=e1342]:
        - text: We use cookies to make this site work, to understand which content interests visitors, and to deliver content and ads tailored to your interests. Nothing beyond what the site needs runs until you choose. For more information, review our
        - link "Cookies Policy" [ref=e1343] [cursor=pointer]:
          - /url: /cookie-policy
        - text: and
        - link "Privacy Notice" [ref=e1344] [cursor=pointer]:
          - /url: /privacy
        - text: .
      - generic [ref=e1345]:
        - button "Cookies Settings" [ref=e1346]
        - button "Reject All" [ref=e1347]
        - button "Accept All Cookies" [ref=e1348]
```

# Test source

```ts
  1  | import { test, expect } from '../../utils/fixtures';
  2  | import { SUBSCRIBE_ENDPOINT } from '../../pages/NewsletterPage';
  3  | import { CHAT_ENDPOINT } from '../../pages/ChatWidget';
  4  | 
  5  | test.describe('Form → network integration @US-014', () => {
  6  |   test('newsletter submit sends POST /api/newsletter/subscribe with the expected JSON payload', async ({ newsletterPage, page }) => {
  7  |     await page.route(SUBSCRIBE_ENDPOINT, (route) => route.fulfill({ status: 200, json: { success: true, message: 'ok' } }));
  8  |     await newsletterPage.open();
  9  | 
  10 |     const [request] = await Promise.all([
  11 |       page.waitForRequest(SUBSCRIBE_ENDPOINT),
  12 |       newsletterPage.subscribe('  qa.candidate@example.com  '),
  13 |     ]);
  14 | 
  15 |     expect(request.method()).toBe('POST');
  16 |     expect(new URL(request.url()).pathname).toBe('/api/newsletter/subscribe');
  17 |     expect(request.headers()['content-type']).toContain('application/json');
  18 | 
  19 |     const body = request.postDataJSON();
  20 |     expect(Object.keys(body).sort()).toEqual(['email', 'utmMedium', 'utmSource']);
  21 |     expect(body).toEqual({
  22 |       email: 'qa.candidate@example.com', // client trims whitespace before sending
  23 |       utmSource: 'newsletter_page',
  24 |       utmMedium: 'form_submission',
  25 |     });
  26 |   });
  27 | 
  28 |   test('footer newsletter form on other pages tags a different utmSource', async ({ page }) => {
  29 |     // Same component is reused site-wide; attribution only works if each placement reports its own source.
  30 |     await page.route(SUBSCRIBE_ENDPOINT, (route) => route.fulfill({ status: 200, json: { success: true, message: 'ok' } }));
  31 |     await page.goto('/careers');
  32 |     const form = page.locator('form').filter({ has: page.locator('input[type="email"]') }).last();
  33 |     await form.scrollIntoViewIfNeeded();
  34 |     const [request] = await Promise.all([
> 35 |       page.waitForRequest(SUBSCRIBE_ENDPOINT),
     |            ^ TimeoutError: page.waitForRequest: Timeout 15000ms exceeded while waiting for event "request"
  36 |       (async () => {
  37 |         await form.getByPlaceholder('Enter your email').fill('qa.candidate@example.com');
  38 |         await form.getByRole('button').last().click();
  39 |       })(),
  40 |     ]);
  41 |     const { utmSource } = request.postDataJSON();
  42 |     expect(utmSource).toBeTruthy();
  43 |     expect(utmSource).not.toBe('newsletter_page');
  44 |   });
  45 | 
  46 |   test('chat message sends POST /api/chat with {message, history}', async ({ homePage, chat, page }) => {
  47 |     // Mocked: every real call hits an LLM on Techdome's bill.
  48 |     await page.route(CHAT_ENDPOINT, (route) => route.fulfill({ status: 500, json: { error: 'Pod is temporarily unavailable.' } }));
  49 |     await homePage.open();
  50 |     await chat.open();
  51 | 
  52 |     const [request] = await Promise.all([page.waitForRequest(CHAT_ENDPOINT), chat.send('How long is an MVP sprint?')]);
  53 | 
  54 |     expect(request.method()).toBe('POST');
  55 |     expect(request.headers()['content-type']).toContain('application/json');
  56 |     const body = request.postDataJSON();
  57 |     expect(body.message).toBe('How long is an MVP sprint?');
  58 |     expect(Array.isArray(body.history)).toBe(true);
  59 |     for (const turn of body.history) {
  60 |       expect(['user', 'assistant']).toContain(turn.role);
  61 |       expect(typeof turn.content).toBe('string');
  62 |     }
  63 |     // The user's own message must remain visible, and the server's error must be surfaced and dismissable.
  64 |     await expect(chat.dialog.getByText('How long is an MVP sprint?')).toBeVisible();
  65 |     await expect(chat.dialog.getByText('Pod is temporarily unavailable.')).toBeVisible();
  66 |     await chat.dialog.getByRole('button', { name: 'Dismiss error' }).click();
  67 |     await expect(chat.dialog.getByText('Pod is temporarily unavailable.')).toBeHidden();
  68 |   });
  69 | 
  70 |   test('chat renders the assistant reply from the { reply } response contract', async ({ homePage, chat, page }) => {
  71 |     await page.route(CHAT_ENDPOINT, (route) => route.fulfill({ status: 200, json: { reply: 'Our MVP sprint is 8 weeks.' } }));
  72 |     await homePage.open();
  73 |     await chat.open();
  74 |     await chat.send('How long is an MVP sprint?');
  75 |     await expect(chat.dialog.getByText('Our MVP sprint is 8 weeks.')).toBeVisible();
  76 | 
  77 |     // Second turn must carry the first exchange as history.
  78 |     const [second] = await Promise.all([page.waitForRequest(CHAT_ENDPOINT), chat.send('And pricing?')]);
  79 |     const { history } = second.postDataJSON();
  80 |     expect(history).toEqual(expect.arrayContaining([
  81 |       { role: 'user', content: 'How long is an MVP sprint?' },
  82 |       { role: 'assistant', content: 'Our MVP sprint is 8 weeks.' },
  83 |     ]));
  84 |   });
  85 | });
  86 | 
```