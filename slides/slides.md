---
theme: slidev-theme-tahta
title: 4thspace
info: Youth Impact Hack 2026, Community Service Track
themeConfig:
  variant: muse
transition: slide-left | slide-right
mdc: true
routerMode: hash
layout: lead
index: "01"
bg: mesh
subtitle: "An extension of Singapore's third spaces that turns heartland youth <em>interests</em> into community leadership.<br><br>Community Service Track, Youth Impact Hack 2026<br>Joseph, Joey, Hao Ming, Aslam"
---

<div class="hero-cover-backdrop">
  <img src="/hero-thirdspace.png" alt="Singapore heartland youths collaborating around hobby equipment in a neighbourhood third space" />
</div>

<!--
[0:00 to 0:15 | 15s]
Hi everyone, we are 4thspace, an extension of Singapore's third spaces that turns heartland youth interests into community leadership. For the Community Service track, we focus on lower-income heartland youths aged 15 to 21 in ComLink+, public rental, and MOE FAS households.
-->

---
layout: default
transition: slide-down | slide-up
ghost: "01"
bg: dots
title: "3 barriers keep <em>lower-income youths aged 15 to 21</em> away"
---

<div class="grid-3">
  <div v-click="1" class="p-card anim-from-left">
    <div class="p-card-title rust">52.9% end month at $0 or debt</div>
    <ul class="p-card-list">
      <li><span class="c-rust">Financial &amp; bandwidth tax:</span> 41% of secondary STSPMF youths get &lt;= $40/mo pocket money (SUSS, 2025)</li>
      <li>26% to 31% of ITE and sec young workers work shifts and 27% report anxiety (NUS SSR, 2025); clearing debt lifts cognition +0.25 SD (Ong et al., 2019)</li>
    </ul>
  </div>
  <div v-click="2" class="p-card anim-from-left">
    <div class="p-card-title ochre">46 sq m flats, median 4 pax</div>
    <ul class="p-card-list">
      <li><span class="c-ochre">Cramped homes &amp; caregiving:</span> 51% of 11,006 ComLink+ families have not reached stability (MSF, 2026)</li>
      <li>23,900 children &lt;= 18 live in rental flats (~5,300 households with primary kids), leaving zero gear storage and pushing teens into sibling care</li>
    </ul>
  </div>
  <div v-click="3" class="p-card anim-from-left">
    <div class="p-card-title olive">58% unsure how to start</div>
    <ul class="p-card-list">
      <li><span class="c-olive">Entry friction, not apathy:</span> Hobbies rank #3 in NYC's 2025 survey, yet only 42% are satisfied with access (NCSS, 2025)</li>
      <li>58% aged 15 to 19 do not know how to start (29% lack info; SG Youth Plan, 2026) and assume hobbies need spare cash or prior skill (NVPC, 2025)</li>
    </ul>
  </div>
</div>

<div class="p-strip">
  Target sub-group: ComLink+, public rental, and MOE FAS heartland youths (69% sec FAS in Normal streams, &gt;70% ITE on bursaries, 75% of working 15 to 17 year olds still schooling).
</div>

<!--
[0:15 to 0:50 | 35s]
Our needs assessment targets lower-income heartland youths aged 15 to 21 in ComLink+, public rental, and MOE FAS households, where 69% of secondary FAS students are in Normal streams, over 70% of ITE students receive bursaries, and 75% of working 15 to 17 year olds are still schooling. 3 verified root causes hold them back.
First, financial and bandwidth tax: 52.9% of STSPMF low-income families end the month at $0 or in debt, 41% of secondary beneficiaries get $40 or less a month, and 26% to 31% of young ITE and secondary workers work shifts while 27% report anxiety symptoms. Ong and colleagues proved in Singapore FSC clients that relieving financial strain lifts cognitive function by 0.25 SD and cuts anxiety 11%.
Second, cramped home space and caregiving: 51% of 11,006 ComLink+ families have not reached stability, and 2-room rental flats average 46 sq m for 4 occupants, leaving no room to store gear and pulling teens into sibling care.
Third, entry friction, not apathy: hobbies rank #3 in NYC's 2025 youth survey, yet only 42% are satisfied with access, and 58% aged 15 to 19 do not know how to start.
-->

---
layout: default
transition: slide-left | slide-right
ghost: "02"
bg: aurora
title: "Why <em>skill-first empowerment</em> beats charity models"
---

<div class="impact-split">
  <div class="impact-left">
    <div class="impact-hero">
      <div class="impact-num">2x</div>
      <div class="impact-kicker">higher youth impact from targeted skill mentoring (g = 0.25 vs 0.11)</div>
    </div>
    <div class="muse-photo-wrap impact-photo-wrap">
      <img src="/skill-mentoring.png" alt="Adult mentor guiding a heartland youth setting up a camera lens" class="muse-photo" />
    </div>
  </div>
  <div class="impact-right">
    <div v-click="1" class="p-card anim-from-left">
      <div class="p-card-head">
        <Icon name="lucide:heart-handshake" size="1.3rem" />
        <div class="p-card-title olive">Empowerment over charity (volunteering optional)</div>
      </div>
      <div class="p-card-sub">Community Empowerment and Relational Autonomy outperform deficit models for disadvantaged SG youths (Chung et al., 2025, N = 843); 5 Cs of PYD predict resilience (beta = 0.33 to 0.36, Tan &amp; Lee, 2026, N = 460).</div>
    </div>
    <div v-click="2" class="p-card anim-from-left">
      <div class="p-card-head">
        <Icon name="lucide:target" size="1.3rem" />
        <div class="p-card-title rust">Structured skill mentoring &amp; peer leadership</div>
      </div>
      <div class="p-card-sub">Targeted mentoring yields &gt;2x effect across 48 studies (Christensen et al., 2020); structured OST builds competence &amp; relatedness (Shirzad et al., 2025, N = 832); cross-age peer mentoring with adult oversight hits g = 0.45 (Burton et al., 2022).</div>
    </div>
    <div v-click="3" class="p-strip compact anim-from-left">
      Personal skills, confidence, and strengths come first; <span class="hl-sweep">youths do not need to volunteer</span>.
    </div>
  </div>
</div>

<!--
[0:50 to 1:15 | 25s]
Positive youth development research in Singapore shows why personal growth must come before volunteering.
[Click 1] Chung and colleagues studied 843 disadvantaged Singapore youths aged 13 to 17 at SUSS and validated Community Empowerment and Relational Autonomy over charity models, while Tan and Lee at NUS showed the 5 Cs predict resilience across 460 Singapore youths.
[Click 2] Across 48 mentoring studies, targeted skill mentoring yields over 2x the impact of general befriending, structured out-of-school activities build competence beyond unstructured hangouts, and cross-age peer mentoring with adult supervision achieves an effect size of 0.45.
[Click 3] So youths build skills and confidence for themselves first; volunteering is never required.
-->

---
layout: default
transition: slide-down | slide-up
ghost: "03"
bg: grid
title: "4thspace plugs a <em>shared gear &amp; mentor layer</em> into SG hubs"
---

<div class="grid-2x2">
  <div class="p-card">
    <div class="p-card-title olive">SG Youth Plan 12 Hubs &amp; Credits</div>
    <div class="p-card-sub">11 active hubs reaching &gt;4,000 youths as at Nov 2026 (Circle @ Nee Soon Central next; Jurong, Tampines, Punggol uncovered). S$500 Curiosity Credits (13 to 17 SHG) felt too open without guidance (Acting Min David Neo).</div>
  </div>
  <div class="p-card">
    <div class="p-card-title rust">NLB MakeIT at Libraries</div>
    <div class="p-card-sub">4 regional libraries only (Jurong, Tampines, Woodlands, Punggol), closed Mon and Tue, built for solo tinkering rather than group mentoring or youth worker referrals.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title ochre">3Pumpkins, Impart SG, SHINE &amp; Youth GO!</div>
    <div class="p-card-sub">3Pumpkins serves ages 7 to 14 in 2 estates; Impart and SHINE are caseworker-heavy; Youth GO! (ages 12 to 21) street outreach still needs local hobby spaces to refer youths into.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title slate">Youth Corps &amp; Volunteer.gov</div>
    <div class="p-card-sub">National portals depend on youths opting into preset shifts, missing lower-income teens held back by entry friction, shift work, and sibling care.</div>
  </div>
</div>

<div v-click class="p-strip">
  <span class="accent2">4thspace</span> equips these hubs with <span class="ul-sweep">shared kits, transport &amp; meal support, and optional peer coaching</span>.
</div>

<!--
[1:15 to 1:40 | 25s]
Singapore already has strong infrastructure, so 4thspace builds on top of it. 11 of 12 SG Youth Plan hubs are active reaching over 4,000 youths, with Nee Soon Central coming soon, though major heartlands like Jurong, Tampines, and Punggol lack hubs, and Acting Minister David Neo noted that S$500 Curiosity Credits felt too open without guidance. NLB MakeIT runs at only 4 regional libraries, closed Monday and Tuesday, for solo tinkering. 3Pumpkins serves younger ages in 2 estates, Impart and SHINE rely heavily on caseworkers, Youth GO! outreach workers need local hobby spaces to refer into, and Youth Corps expects opt-in shifts.
[Click 1] 4thspace adds shared equipment pools, practical transport and meal support, and an optional peer coaching ladder inside existing hubs.
-->

---
layout: diagram
transition: slide-left | slide-right
bg: grain
title: "<em>Learn, certify, peer coach</em>"
build: true
note: "Tailored to target barriers: zero-cost kits solve home storage, $5 transport + $8 meal support relieve bandwidth tax, and peer coaching ages 10 to 14 stays strictly optional."
---

```mermaid
flowchart LR
  A["1. Warm Handoff &amp; Access<br/>Youth GO! &amp; school counsellors<br/>Zero-cost kits + QR Crew Card"] --> B["2. Learn &amp; Certify<br/>Adult mentor teaches skills<br/>$5 transport + $8 meal support"]
  B --> C["3. Optional Peer Coach<br/>Ages 15 to 21 guide ages 10 to 14<br/>Under adult supervision + NYAA hours"]
  C -.->|"Trust record, skills &amp; starter kit eligibility"| A
```

<!--
[1:40 to 2:10 | 30s]
Here is the concrete Learn, Certify, Peer Coach mechanism designed around those 3 barriers.
First, warm handoffs from Youth GO! outreach workers and school counsellors bring hesitant youths into a neighbourhood hub with an offline QR Crew Card or Member Code and zero-cost shared kits stored on site, removing both entry friction and home storage limits.
Second, practical $5 transport and $8 hot meal support remove out-of-pocket strain while an adult mentor teaches hands-on skills and signs off safety certification.
Third, youths can keep learning for personal growth, or optionally step up as peer coaches guiding younger kids aged 10 to 14 under adult supervision, earning verified NYAA hours and starter kit eligibility.
-->

---
layout: default
transition: slide-down | slide-up
ghost: "LIVE"
bg: mesh
title: "Live demo: <em>digital removes friction</em>, humans build belonging"
---

<div class="grid-2">
  <div class="p-card">
    <div class="p-card-title rust">Why standalone apps drop off</div>
    <ul class="p-card-list">
      <li><span class="c-rust">3.3% 30-day retention</span> across 93 apps (&gt;80% drop by Day 10, Baumel, 2019)</li>
      <li>Gamification alone fails; belonging and human check-ins sustain participation (MOST, 2025)</li>
    </ul>
  </div>
  <div class="p-card">
    <div class="p-card-title olive">4thspace real-world bridge</div>
    <ul class="p-card-list">
      <li>Youth GO! / counsellor warm handoffs + <span class="c-olive">72-hour human follow-up</span> (2.68x to 3.30x completion odds, Anand &amp; Desai, 2023)</li>
      <li>QR pass + wallet connect youths to in-person mentors &amp; coaching ages 10 to 14</li>
    </ul>
  </div>
</div>

<div class="p-strip">
  Live at <span class="hl-warm">fourthspace.lovable.app</span>: Alex &rarr; Interests &rarr; Discover &rarr; Join &rarr; Staff QR scan &rarr; Wallet
</div>

<!--
[2:10 to 3:35 | 85s LIVE DEMO]
[15s framing] Standalone youth apps lose over 80% of users by Day 10 and keep just 3.3% at 30 days across 93 apps, because gamification without belonging fails. 4thspace uses our web platform only to remove friction, paired with Youth GO! warm handoffs and 72-hour human follow-ups that raise completion odds 2.68x to 3.30x into real-world mentoring and coaching kids aged 10 to 14.

[70s live demo on https://fourthspace.lovable.app; Pre-stage: Alex logged in on desktop, Partner staff logged in on phone]
1. Click A icon -> Profile & interests -> select Science & Technology + Coding & Robotics -> Save changes. ("Alex starts by picking interests he already cares about, like science and robotics.")
2. Click Discover -> Stargazing Night Guide -> Join this activity -> Confirm my place -> QR code appears. ("He finds a nearby in-person session, books his spot in 2 clicks, and receives his QR pass.")
3. Hold up phone in face bubble -> Scan with camera on desktop QR -> Check in -> Verify completion and issue rewards. ("At the session, host staff scan his pass to check him in, then verify completion once he finishes.")
4. Close modal -> click Rewards -> show updated vouchers. ("Back in Alex's wallet, his $5 transport and $8 meal support appear right away.")
-->

---
layout: default
transition: slide-left | slide-right
ghost: "04"
bg: dots
title: "Safety, <em>child protection</em> &amp; trust tiers"
---

<div class="grid-2">
  <div v-click="1" class="p-card anim-drop">
    <div class="p-card-title olive">Child protection &amp; governance</div>
    <ul class="p-card-list">
      <li><span class="c-olive">MSF-screened staff present:</span> MSF and MHA confirmed (May &amp; Sep 2026) no statutory criminal checks exist for unregulated volunteers and SPF COC is overseas-only, so sessions run inside host hubs with SSA or CC staff present</li>
      <li><span class="c-ochre">NCSS VMT 3.0 vetting:</span> mentor interviews, reference checks, 4h induction, Code of Conduct, and CYPA 1800-777-0000 escalation</li>
      <li><span class="c-rust">Warm day-1 bridge:</span> Youth GO! and school counsellors introduce hesitant youths</li>
    </ul>
  </div>
  <div v-click="2" class="p-card anim-drop">
    <div class="p-card-title rust">3 risk tiers &amp; CAAS indoor rules</div>
    <ul class="p-card-list">
      <li><span class="c-olive">Low:</span> art kits and acoustic guitars on site from day 1</li>
      <li><span class="c-ochre">Medium:</span> cameras, drawing tablets, and DJ gear after mentor briefing</li>
      <li><span class="c-rust">High (CAAS Reg 3A):</span> fully enclosed CC rooms (top + 4 sides; no open void decks), &lt;= 250g, &lt;= 50 pax, non-competitive discovery matching PAYM workshops</li>
    </ul>
  </div>
</div>

<!--
[3:35 to 4:00 | 25s]
Safety and child protection sit inside verified Singapore rules.
[Click 1] Because MSF and MHA confirmed in 2026 there are no statutory criminal checks for unregulated volunteers and SPF Certificates of Clearance are overseas-only, 4thspace operates inside host hubs with MSF-screened SSA or CC staff present alongside NCSS VMT 3.0 vetting: interviews, reference checks, 4-hour induction, Code of Conduct, and CYPA escalation.
[Click 2] Gear unlocks across 3 risk tiers, and indoor drones stay strictly inside fully enclosed CC rooms with top and 4 sides, under 250g, 50 pax or fewer, and non-competitive discovery under CAAS rules.
-->

---
layout: two-cols
transition: slide-down | slide-up
ghost: "05"
bg: aurora
title: "How 4thspace <em>pays for itself</em>"
---

<div class="chart-panel">
  <div class="chart-caption">Hourly workshop facilitation benchmark (S$ midpoint)</div>
  <Plot
    type="bar"
    :horizontal="false"
    :categories="['Freelance', 'NAC-AEP', '4thspace']"
    :series="[{ name: 'Cost (S$)', data: [80, 210, 20] }]"
    height="300px"
  />
</div>

::right::

<div class="stack-col">
  <div v-click="1" class="p-card anim-from-right">
    <div class="p-card-title olive">Rent-free hubs &amp; 2026 seed grants</div>
    <div class="p-card-sub">Co-locates inside <span class="hl-sweep">12 SG Youth Plan hubs</span> &amp; 95 PA Youth Networks; seeded via $20M SG Youth Plan fund &amp; NYC YCM ($3k to $5k, up to 100%).</div>
  </div>
  <div v-click="2" class="p-card anim-from-right">
    <div class="p-card-title rust">50%+ facilitation savings</div>
    <div class="p-card-sub">MOE/NAC-AMIS/PA freelance trainers cost S$60 to $100/hr (NAC-AEP S$120 to $300/hr; group enrichment S$31 to $64/hr per youth) vs <span class="hl-sweep">S$15 to $25 peer coach support</span>.</div>
  </div>
  <div v-click="3" class="p-card anim-from-right">
    <div class="p-card-title ochre">Hardware &amp; IRAS 250% pipeline</div>
    <div class="p-card-sub">Poly/uni club upgrades + ESG buybacks (eg DBS x Engineering Good: 4,400+ laptops, S$96,800). IPC cash &amp; CVS ($10/$20 hr) earn <span class="hl-sweep">250% IRAS deduction</span> through 2029 (hardware excluded under s37(3)).</div>
  </div>
</div>

<!--
[4:00 to 4:25 | 25s]
Ongoing sessions must pay for themselves.
[Click 1] Rooms are rent-free inside the 12 SG Youth Plan hubs and 95 PA Youth Networks, with seed kits backed by the $20M SG Youth Plan fund and $3,000 to $5,000 NYC Young ChangeMakers grants.
[Click 2] Freelance specialist trainers cost S$60 to $100 an hour and institutional workshops cost S$120 to $300, whereas S$15 to $25 peer coach credits cut host costs by over 50%.
[Click 3] Hardware comes from poly and uni club upgrades plus ESG buyback models like DBS and Engineering Good, while corporate cash donations and CVS volunteer hours routed via an IPC qualify for IRAS's 250% tax deduction through 2029.
-->

---
layout: end
transition: slide-left | slide-right
bg: mesh
title: 4thspace
subtitle: "An extension of Singapore's third spaces that turns heartland youth <em>interests</em> into community leadership."
contact: Youth Impact Hack 2026, Community Service Track
---

<div class="end-photo-wrap">
  <img src="/peer-coaching.png" alt="Certified youth peer coach guiding younger neighbourhood kids with an indoor caged practice drone" class="muse-photo" />
</div>

<!--
[4:25 to 4:35 | 10s]
4thspace is an extension of Singapore's third spaces that turns lower-income heartland youth interests into skills, belonging, and optional community leadership. Thank you.
-->

---
layout: default
transition: slide-down | slide-up
ghost: "FAQ1"
bg: dots
title: "FAQ 1: <em>Target sub-group &amp; data verification</em>"
---

<div class="grid-2">
  <div class="p-card">
    <div class="p-card-title olive">Target sub-group (15 to 21)</div>
    <ul class="p-card-list">
      <li><span class="c-olive">Who we serve:</span> lower-income heartland youths in ComLink+, 2-room public rental, and MOE FAS households</li>
      <li><span class="c-ochre">Schooling &amp; work overlap:</span> 69% of sec MOE FAS students are in Normal streams, &gt;70% of ITE students receive bursaries, and 75% of working 15 to 17 year olds still school</li>
      <li><span class="c-rust">Why not 15 to 34:</span> narrows focus to school-to-work transition teens facing acute bandwidth, space, and caregiving pressure</li>
    </ul>
  </div>
  <div class="p-card">
    <div class="p-card-title slate">Primary vs secondary verification</div>
    <ul class="p-card-list">
      <li><span class="c-olive">Secondary evidence base:</span> every problem and PYD stat cites peer-reviewed studies or official SG reports (MSF 2026, SUSS STSPMF 2025, NUS SSR 2025, NYC/NCSS/NVPC 2025, Ong et al. 2019)</li>
      <li><span class="c-rust">Zero uncited claims:</span> removed generic $800 hardware assumptions and broad 15 to 34 volunteer figures</li>
      <li><span class="c-ochre">Organiser audit readiness:</span> deck cites published SG datasets directly; any pilot intake surveys and Youth GO! records will be logged with consent for YIH verification</li>
    </ul>
  </div>
</div>

<!--
FAQ 1: Use when judges ask who the exact target sub-group is or how needs data is verified.
-->

---
layout: columns
transition: slide-left | slide-right
ghost: "FAQ2"
bg: grid
title: "FAQ 2: <em>Digital-to-real-world bridge &amp; support design</em>"
columns:
  - title: "Why standalone apps fail"
    items:
      - "3.3% 30-day retention across 93 apps; >80% drop by Day 10 (Baumel, 2019)"
      - "MOST (2025) confirms badges and points alone fail without human belonging"
      - "App serves only as low-friction booking, QR pass, and wallet layer"
  - title: "Human bridge &amp; offline fallback"
    items:
      - "Youth GO! &amp; school counsellor warm handoffs solve intimidating first walk-ins"
      - "72-hour human follow-up lifts completion odds 2.68x to 3.30x (Anand &amp; Desai, 2023)"
      - "Physical QR Crew Card &amp; Member Code let youths join with zero phone or data plan"
  - title: "SingStat meal &amp; transport logic"
    items:
      - "SingStat (Sep 2026) hawker meal costs S$3.81 to $4.61 + S$1.45 drink"
      - "S$8 meal + S$5 transport support offsets real participation costs, not cash bribery"
      - "Keeps bandwidth clear while in-person mentoring &amp; ages 10 to 14 coaching build ties"
---

<!--
FAQ 2: Use when judges ask how digital engagement translates to real-world relationships or why vouchers will not create drop-off.
-->

---
layout: default
transition: slide-down | slide-up
ghost: "FAQ3"
bg: aurora
title: "FAQ 3: <em>Child protection, CAAS &amp; venue rules</em>"
---

<div class="grid-3">
  <div class="p-card">
    <div class="p-card-head">
      <Icon name="lucide:shield-check" size="1.3rem" />
      <div class="p-card-title olive">Child protection (MSF &amp; NCSS)</div>
    </div>
    <ul class="p-card-list">
      <li>MSF/MHA (May &amp; Sep 2026): no statutory checks for unregulated volunteers; SPF COC is overseas-only</li>
      <li>MSF-screened SSA or CC staff stay on site for every youth and junior session</li>
      <li>NCSS VMT 3.0 tiered vetting: interview, ref checks, 4h induction, Code of Conduct, CYPA 1800-777-0000</li>
    </ul>
  </div>
  <div class="p-card">
    <div class="p-card-head">
      <Icon name="lucide:plane" size="1.3rem" />
      <div class="p-card-title rust">CAAS indoor rules (Reg 3A)</div>
    </div>
    <ul class="p-card-list">
      <li>High-risk indoor drones stay &lt;= 250g inside fully enclosed CC rooms (top + all 4 sides)</li>
      <li>Open void decks do not qualify as enclosed indoor venues under CAAS rules</li>
      <li>Capped at &lt;= 50 pax and non-competitive discovery, matching PAYM Drone Discovery Workshop</li>
    </ul>
  </div>
  <div class="p-card">
    <div class="p-card-head">
      <Icon name="lucide:building-2" size="1.3rem" />
      <div class="p-card-title ochre">CCMC / PAYM vs OnePA</div>
    </div>
    <ul class="p-card-list">
      <li>Public OnePA bookings cap rooms at 2h max and bar external coaching</li>
      <li>4thspace partners directly with CCMC / PA Youth Networks and SG Youth Plan hubs</li>
      <li>Unlocks recurring 2h+ slots, locked cabinet storage, and verified peer coaching</li>
    </ul>
  </div>
</div>

<!--
FAQ 3: Use when judges ask about safeguarding children, volunteer screening gaps in Singapore, CAAS drone compliance, or CC room booking rules.
-->

---
layout: two-cols
transition: slide-left | slide-right
ghost: "FAQ4"
bg: grain
title: "FAQ 4: <em>12-week pilot, NYAA &amp; funding rails</em>"
---

<div class="stack-col">
  <div class="p-card">
    <div class="p-card-title olive">12-week heartland pilot</div>
    <div class="p-card-sub">Yishun (The Chop Community) + Nee Soon Central (Circle + PA YN): 20 youths, 5 modular kits, 4 rotating adult mentors; NYAA logs 20 / 40 / 60h toward 6 / 12 / 18-month award tracks.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title rust">Disbursement rails</div>
    <div class="p-card-sub">PayNow reimbursement during the 12-week pilot, scaling to RedeemSG (~$0.0022 per $ disbursed) for zero-leakage meal and transport claims.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title ochre">IRAS 250% &amp; ESG hardware rules</div>
    <div class="p-card-sub">IRAS 250% deduction (through 31 Dec 2029) covers IPC cash &amp; CVS ($10/$20 hr) only; hardware is excluded under s37(3) ITA 1947, so gear uses poly/uni upgrades + ESG buybacks (DBS x Engineering Good: 4,400+ laptops, 448 buybacks = S$96,800).</div>
  </div>
</div>

::right::

<div class="meter-stack" style="gap: 1.2rem; padding: 1.5rem 1.65rem; justify-content: space-evenly;">
  <div>
    <Meter :value="60" label="4-week youth return rate" display="60%+" tone="good" />
  </div>
  <div>
    <Meter :value="30" label="Learner-to-peer-coach conversion" display="30%+" tone="good" />
  </div>
  <div>
    <Meter :value="95" label="Clean equipment retention (<5% loss)" display="95%+" tone="good" />
  </div>
  <div>
    <Meter :value="50" label="Session cost savings vs commercial" display="50%+" tone="good" />
  </div>
</div>

<!--
FAQ 4: Use when judges ask about the 12-week pilot site, NYAA integration, payout rails, IRAS tax rules on hardware vs cash, or KPIs.
-->

---
layout: default
transition: slide-left | slide-right
bg: grain
title: "References (1 of 4)"
---

<div class="apa-list">
  <p class="apa-item">Anand, P., &amp; Desai, N. (2023). Correlation of warm handoffs versus electronic referrals and engagement with mental health services. <em>Journal of Adolescent Health</em>, 73(2), 325 to 330. https://www.jahonline.org/article/S1054-139X%2823%2900142-8/abstract</p>
  <p class="apa-item">Ang, H. S., &amp; Ong, L. (2025). <em>Impact measurement and strategic discovery of needs of STSPMF (n = 569)</em>. Singapore University of Social Sciences.</p>
  <p class="apa-item">Alvarez-Jimenez, M., et al. (2025). Blended digital youth mental health intervention (MOST). <em>JMIR</em>, 27, e73793. https://doi.org/10.2196/73793</p>
  <p class="apa-item">Baumel, A., et al. (2019). Objective user engagement with mental health apps (93 apps; 3.3% 30-day retention). <em>JMIR</em>, 21(9), e14567. https://doi.org/10.2196/14567</p>
  <p class="apa-item">Burton, S., et al. (2022). Cross-age peer mentoring for youth: A meta-analysis (g = 0.45). <em>American Journal of Community Psychology</em>, 70(1 to 2), 211 to 227. https://doi.org/10.1002/ajcp.12579</p>
  <p class="apa-item">Christensen, K. M., Hagler, M. A., Stams, G.-J., Raposa, E. B., Burton, S., &amp; Rhodes, J. E. (2020). Non-specific versus targeted approaches to youth mentoring. <em>Journal of Youth and Adolescence</em>, 49(5), 959 to 972. https://doi.org/10.1007/s10964-020-01233-x</p>
</div>

<!--
Appendix references (APA 7th edition, 1 of 4).
-->

---
layout: default
transition: slide-down | slide-up
bg: grain
title: "References (2 of 4)"
---

<div class="apa-list">
  <p class="apa-item">Chung, Y. J., Lim, Q. P., Goh, C. P., Chong, S., &amp; Hor, K. K. L. (2025). Positive youth development revisited for disadvantaged youth in Singapore (N = 843). <em>Youth</em>, 5(4), 109. https://doi.org/10.3390/youth5040109</p>
  <p class="apa-item">Civil Aviation Authority of Singapore. (2019; 2026). <em>Air Navigation (101 - Unmanned Aircraft Operations) Regulations 2019</em> (Reg 3A) &amp; <em>UA requirements</em>. https://sso.agc.gov.sg/SL/ANA1966-S833-2019</p>
  <p class="apa-item">Engineering Good. (2025). <em>Digital inclusion &amp; DBS buyback partnership (4,400+ laptops; S$96,800)</em>. https://www.engineeringgood.org/digital-inclusion</p>
  <p class="apa-item">Fei Yue Community Services. (2025). <em>Youth GO! youth services</em>. https://fycs.org/youth/youth-go/</p>
  <p class="apa-item">Inland Revenue Authority of Singapore. (2026). <em>Donations, tax deductions &amp; Corporate Volunteer Scheme (s37(3) ITA 1947)</em>. https://www.iras.gov.sg/taxes/other-taxes/charities/donations-tax-deductions</p>
  <p class="apa-item">Ministry of Culture, Community and Youth, &amp; National Youth Council. (2026). <em>SG Youth Plan: Developing third spaces &amp; youth-led projects</em>. https://www.youthplan.gov.sg/connected/developing-third-spaces/</p>
</div>

<!--
Appendix references (APA 7th edition, 2 of 4).
-->

---
layout: default
transition: slide-left | slide-right
bg: grain
title: "References (3 of 4)"
---

<div class="apa-list">
  <p class="apa-item">Ministry of Social and Family Development. (2026). <em>Supporting lower-income households trends report 2026</em>. https://www.msf.gov.sg/media-room/article/supporting-lower-income-households-trends-report-2026</p>
  <p class="apa-item">Ministry of Home Affairs. (2026). <em>Parliamentary replies on volunteer screening mechanisms (May &amp; Sep 2026)</em>. https://www.mha.gov.sg/media-room/newsroom/screening-mechanisms-for-job-roles-involving-access-to-children-and-young-persons/</p>
  <p class="apa-item">National Council of Social Service. (2025). <em>Volunteer Management Toolkit 3.0</em>. https://www.ncss.gov.sg/research-and-insights/capability-capacity/volunteer-management/</p>
  <p class="apa-item">National Library Board. (2026). <em>MakeIT at Libraries</em>. https://www.nlb.gov.sg/main/services/MakeIT-at-Libraries</p>
  <p class="apa-item">Ng, I. Y. H., et al. (2025). <em>In-Work Poverty Report 2: Young workers (n = 1,120)</em>. NUS Social Service Research Centre. https://fass.nus.edu.sg/ssr/wp-content/uploads/sites/8/2025/06/IWP-Report2.pdf</p>
  <p class="apa-item">National Volunteer &amp; Philanthropy Centre. (2026). <em>National Giving Study 2025 youth report</em>. https://nvpc.org.sg/research/ngs-2025-youth-report/</p>
</div>

<!--
Appendix references (APA 7th edition, 3 of 4).
-->

---
layout: default
transition: slide-down | slide-up
bg: grain
title: "References (4 of 4)"
---

<div class="apa-list">
  <p class="apa-item">National Youth Achievement Award Council Singapore. (2025). <em>Service learning programme requirements</em>. https://nyaa.org/service-learning/</p>
  <p class="apa-item">National Youth Council. (2026). <em>Young ChangeMakers grant</em>. https://www.nyc.gov.sg/programmes-grants/grants/young-changemakers/</p>
  <p class="apa-item">Ong, Q., Theseira, W., &amp; Ng, I. Y. H. (2019). Reducing debt improves psychological functioning in the poor (n = 196). <em>PNAS</em>, 116(15), 7244 to 7249. https://doi.org/10.1073/pnas.1810901116</p>
  <p class="apa-item">Shirzad, K., Hanna, S. R., Caraynoff, A. R., &amp; Agans, J. P. (2025). Need satisfaction in structured and unstructured out-of-school-time (N = 832). <em>Youth &amp; Society</em>. https://doi.org/10.1177/0044118X251372197</p>
  <p class="apa-item">Singapore Department of Statistics. (2026). <em>Average retail prices of selected consumer items, Sep 2026 (Table M213761)</em>. https://tablebuilder.singstat.gov.sg/api/table/tabledata/M213761</p>
  <p class="apa-item">Tan, T. T. J. Y., &amp; Lee, L. N. (2026). The Five Cs of Positive Youth Development in Singapore (N = 460). <em>Journal of Youth Development</em>, 21(2), 7. https://doi.org/10.34068/jyd.21.02.07</p>
</div>

<!--
Appendix references (APA 7th edition, 4 of 4).
-->
