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
[0:00 - 0:15 | 15s]
We are 4thspace, an extension of Singapore's third spaces that turns heartland youth interests into community leadership. We serve youths aged 15 to 25 living in rental and 1 to 3-room flats who lack the money and space at home to pursue what they care about.
-->

---
layout: default
transition: slide-down | slide-up
ghost: "01"
bg: dots
title: "Youths in <em>rental &amp; 1 to 3-room flats</em>&#8202; lack space and backing"
---

<div class="slide2-wrap">
  <div class="slide2-stats">
    <Reveal :delay="0">
      <div class="s2-stat">
        <Icon name="lucide:home" class="s2-icon s2-warn" />
        <div class="s2-num-row s2-warn"><Num :value="4" /><span class="s2-unit"> ppl</span></div>
        <div class="s2-label">median occupants per 2-room rental flat with kids</div>
      </div>
    </Reveal>
    <Reveal :delay="90">
      <div class="s2-stat">
        <Icon name="lucide:clock" class="s2-icon s2-info" />
        <div class="s2-num-row s2-info"><Num :value="2.53" /><span class="s2-unit"> hrs</span></div>
        <div class="s2-label">weekly enrichment for 1 to 3-room primary kids vs 5.01 in landed homes</div>
      </div>
    </Reveal>
    <Reveal :delay="180">
      <div class="s2-stat">
        <Icon name="lucide:shield-alert" class="s2-icon s2-bad" />
        <div class="s2-num-row s2-bad"><Num :value="9" /><span class="s2-unit">/10</span></div>
        <div class="s2-label">low-income children face adversity where trusted adults protect</div>
      </div>
    </Reveal>
  </div>

  <div class="evidence-desk">
    <div v-click="1" class="evidence-card tilt-left">
      <img src="/2026-parl-reply.png" alt="Parliamentary reply on HDB public rental households, February 2026" class="evidence-shot" />
      <div class="evidence-caption">Parliamentary Reply, Feb 2026</div>
    </div>
    <div v-click="2" class="evidence-card tilt-right">
      <img src="/IPS-survey.png" alt="IPS 2026 survey on family tuition and enrichment hours" class="evidence-shot" />
      <div class="evidence-caption">IPS Survey, Sep 2026</div>
    </div>
    <div v-click="3" class="evidence-card tilt-slight">
      <img src="/childrens-society-research.png" alt="Singapore Children's Society study on adverse childhood experiences" class="evidence-shot" />
      <div class="evidence-caption">Singapore Children's Society, 2019</div>
    </div>
  </div>
</div>

<!--
[0:15 - 0:45 | 30s]
3 numbers show why this group needs support. First, a February 2026 parliamentary reply showed 2-room rental flats with kids hold a median of 4 residents, leaving little space at home. Second, an IPS 2026 survey of 1,500 parents found children in 1 to 3-room flats get 2.5 hours of weekly enrichment versus 5 in landed homes, and I should note this survey covered primary-school children. Third, Children's Society research found 9 in 10 low-income children face adversity where trusted adults should step in.
-->

---
layout: default
transition: slide-left | slide-right
ghost: "02"
bg: grid
title: "4 key barriers that <em>4thspace directly addresses</em>"
---

<div class="grid-2x2">
  <div v-click class="p-card anim-from-left">
    <div class="p-card-title olive">Cost and tight home space</div>
    <div class="p-card-sub">A <span class="hl-sweep">shared equipment pool</span> inside local hubs removes the $300 to $800 kit barrier.</div>
  </div>
  <div v-click class="p-card anim-from-left">
    <div class="p-card-title rust">Work and caregiving duties</div>
    <div class="p-card-sub"><span class="hl-sweep">Drop-in sessions</span> with no fixed shifts fit around school, jobs, and sibling care.</div>
  </div>
  <div v-click class="p-card anim-from-left">
    <div class="p-card-title ochre">Low confidence to join</div>
    <div class="p-card-sub">Youths <span class="hl-sweep">start from their own hobby</span> instead of forcing them.</div>
  </div>
  <div v-click class="p-card anim-from-left">
    <div class="p-card-title slate">Lack of trusted guidance</div>
    <div class="p-card-sub"><span class="hl-sweep">Adult mentoring</span> builds skills safely before youths guide peers.</div>
  </div>
</div>

<div class="slide-bottom-source">Sources: MSF ComLink+ Trends Report, 2026; NVPC National Giving Study Youth Report, 2025.</div>

<!--
[0:45 - 1:10 | 25s]
Here are the 4 key barriers. Over half of ComLink+ families lack full stability, blocking expensive equipment, so we place a shared equipment pool in local hubs. NVPC found only 20% of youths volunteered due to work and family care. No fixed shifts. Youths start from their own hobby rather than forcing them. Adult mentoring builds skills safely before youths guide peers.
-->

---
layout: default
transition: slide-down | slide-up
ghost: "03"
bg: aurora
title: "Empowerment <em>comes naturally</em>&#8202; after developing real skills"
---

<div class="impact-split">
  <div class="impact-left">
    <div class="impact-hero">
      <div class="impact-num">2x</div>
      <div class="impact-kicker">higher impact over befriending</div>
    </div>
    <div class="muse-photo-wrap impact-photo-wrap">
      <img src="/skill-mentoring.png" alt="Adult mentor guiding a heartland youth setting up a camera lens" class="muse-photo" />
    </div>
  </div>
  <div class="impact-right">
    <div v-click class="p-card anim-from-left">
      <div class="p-card-head">
        <Icon name="lucide:target" size="1.35rem" />
        <div class="p-card-title olive">Targeted skill mentoring</div>
      </div>
      <div class="p-card-sub">Over 2x the effect of befriending across 48 studies</div>
    </div>
    <div v-click class="p-card anim-from-left">
      <div class="p-card-head">
        <Icon name="lucide:users" size="1.35rem" />
        <div class="p-card-title rust">Cross-age peer coaching</div>
      </div>
      <div class="p-card-sub">Over 2x adult-only mentoring effects in supervised hubs</div>
    </div>
    <div v-click class="p-card anim-from-left">
      <div class="p-card-head">
        <Icon name="lucide:sparkles" size="1.35rem" />
        <div class="p-card-title ochre">Empowerment for coaches</div>
      </div>
      <div class="p-card-sub">Teen peer mentors gain self-esteem and connectedness</div>
    </div>
    <div v-click class="p-strip compact anim-from-left">
      Real skill comes first so <span class="hl-sweep">empowerment follows naturally</span>.
    </div>
  </div>
</div>

<div class="slide-bottom-source">Sources: Christensen et al., 2020; Burton et al., 2022; Karcher, 2009.</div>

<!--
[1:15 - 1:40 | 25s]
Research backs why this model empowers disadvantaged youths. Christensen's studies showed targeted skill mentoring delivers over double the effect of general befriending. Burton's 2022 analysis found cross-age peer mentoring delivers more than double the effect of adult-only mentoring. Karcher showed teen peer mentors gain confidence themselves, so building skill builds leadership naturally.
-->

---
layout: default
transition: slide-left | slide-right
ghost: "04"
bg: grid
title: "4thspace adds an <em>equipment pool</em>&#8202; to Singapore's spaces"
---

<div class="grid-2x2">
  <div class="p-card">
    <div class="p-card-title olive">SG Youth Plan 12 Hubs</div>
    <div class="p-card-sub">Free heartland third spaces whose equipment stays fixed on site</div>
  </div>
  <div class="p-card">
    <div class="p-card-title rust">NLB MakeIT at Libraries</div>
    <div class="p-card-sub">Free fabrication tools for ages 15+ designed for solo tinkering</div>
  </div>
  <div class="p-card">
    <div class="p-card-title ochre">3Pumpkins, Impart &amp; SHINE</div>
    <div class="p-card-sub">Deep local mentoring closely tied to select estates and dedicated staff</div>
  </div>
  <div class="p-card">
    <div class="p-card-title slate">Youth Corps &amp; Volunteer.gov</div>
    <div class="p-card-sub">National matching portals that rely on youths signing up for preset shifts</div>
  </div>
</div>

<div v-click class="p-strip">
  <span class="accent2">4thspace</span> plugs into these existing hubs as a <span class="ul-sweep">shared hobby equipment pool and youth peer coaching path</span>.
</div>

<!--
[1:40 - 2:00 | 20s]
Singapore already has 12 SG Youth Plan hubs, library makerspaces, estate mentoring programmes, and volunteer portals. None of them pair a shared equipment pool with a youth peer coaching pathway, so 4thspace plugs directly into existing hubs to add both.
-->

---
layout: diagram
transition: slide-down | slide-up
bg: grain
title: "<em>Learn, certify, peer coach</em>"
note: "Adult mentors teach and supervise while certified youths aged 15 and above step up as peer coaches for younger kids aged 10 to 16."
---

<img src="/core-loop.svg" alt="Learn, certify, peer coach loop" class="excalidraw-svg" />

<!--
[2:00 - 2:30 | 30s]
Here is how the loop works with Alex, a 17-year-old who loves drones. First, Alex walks into his local hub, gets a QR Crew Card, and builds trust on low-risk gear through clean returns. Second, an adult mentor teaches him on indoor drones and certifies him. Third, trained youths like him coach younger kids under adult supervision, earning meal credits and starter kit eligibility.
-->

---
layout: default
transition: slide-left | slide-right
ghost: "LIVE"
bg: mesh
title: "From <em>1 quick check-in</em>&#8202; to offline mentoring"
---

<div class="grid-3">
  <div class="p-card">
    <div class="p-card-title olive">Pick an interest</div>
    <div class="p-card-sub">Alex picks a hobby he cares about and books a nearby drop-in slot in seconds.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title rust">Check in via QR</div>
    <div class="p-card-sub">Staff scan his QR pass at the door to unlock gear and issue meal support.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title ochre">Grow offline</div>
    <div class="p-card-sub">Inside the room, real mentoring, confidence, and friendships happen face to face.</div>
  </div>
</div>

<div class="p-strip">
  The app gets Alex into a room with an adult mentor so <span class="hl-sweep">everything that matters happens offline</span>.
</div>

<!--
[2:30 - 3:15 | 45s LIVE DEMO]
Pre-stage: Desktop already logged in as Alex on fourthspace.lovable.app, with Organiser /portal ready in a second tab.
Switch from Slide 7 directly to Desktop browser:
1. Click A icon -> Profile & interests -> select Science & Technology -> Save changes. ("Our app has 1 job: get a disadvantaged youth like Alex into a room with an adult mentor, because everything that matters happens offline. Alex starts by picking what he likes.")
2. Click Discover -> Stargazing Night Guide -> Join this activity -> Confirm my place -> QR pass appears. ("He books a nearby drop-in slot in 2 clicks and gets his QR pass.")
3. Switch to Organiser tab -> Check in -> Verify completion and issue rewards -> show Alex's Rewards wallet. ("Staff scan his pass to unlock gear and issue meal support, while everything that matters happens offline in the room.")
Switch back to Slidev and advance to Slide 8.
-->

---
layout: default
transition: slide-down | slide-up
ghost: "05"
bg: dots
title: "Safety &amp; <em>trust tiers</em>"
---

<div class="grid-2">
  <div v-click class="p-card anim-drop">
    <div class="p-card-title olive">Shared roles</div>
    <ul class="p-card-list">
      <li><span class="c-rust">Adult mentor</span> teaches skills and <span class="hl-sweep">supervises every workshop</span></li>
      <li><span class="c-ochre">Youth peer coach</span> co-leads beginner sessions and guides younger kids</li>
      <li><span class="c-olive">Youth learner</span> signs the safety form and <span class="hl-sweep">builds trust</span> through undamaged returns</li>
    </ul>
  </div>
  <div v-click class="p-card anim-drop">
    <div class="p-card-title rust">3 risk tiers</div>
    <ul class="p-card-list">
      <li><span class="c-olive">Low:</span> art kits and guitars on site from day 1</li>
      <li><span class="c-ochre">Medium:</span> cameras, tablets, and DJ controllers</li>
      <li><span class="c-rust">High:</span> specialised kits following <span class="hl-sweep">safety rules</span> and adult supervision</li>
    </ul>
  </div>
</div>

<!--
[3:15 - 3:40 | 25s]
Safety sits inside clear roles. Adult mentors teach and supervise every workshop, peer coaches guide beginners, and learners unlock 3 equipment risk tiers through clean returns.
-->

---
layout: two-cols
transition: slide-left | slide-right
ghost: "06"
bg: aurora
title: "How 4thspace <em>pays for itself</em>"
---

<div class="chart-panel">
  <div class="chart-caption">Cost per small-group session under 10 youths ($)</div>
  <Plot
    type="bar"
    :horizontal="false"
    :categories="['Typical CC', '4thspace']"
    :series="[{ name: 'Cost per session ($)', data: [90, 65] }]"
    height="255px"
  />
</div>

::right::

<div class="stack-col">
  <div v-click="1" class="p-card anim-from-right">
    <div class="p-card-title olive">Small, supervised sessions</div>
    <div class="p-card-sub">Caps groups <span class="hl-sweep">under 10 youths</span> with paid or volunteer adult supervision</div>
  </div>
  <div v-click="2" class="p-card anim-from-right">
    <div class="p-card-title rust">Free rooms &amp; seed grants</div>
    <div class="p-card-sub">Uses free rooms in <span class="hl-sweep">12 SG Youth Plan hubs</span> and 95 PA Youth Networks with NYC and YCM backing</div>
  </div>
  <div v-click="3" class="p-card anim-from-right">
    <div class="p-card-title ochre">Equipment &amp; upkeep</div>
    <div class="p-card-sub">Sourced from <span class="hl-sweep">poly and uni club upgrades</span> plus IPC-routed corporate cash sponsors</div>
  </div>
</div>

<div class="slide-bottom-source">Sources: OnePA Course Benchmarks, 2026; MCCY &amp; NYC SG Youth Plan, 2026.</div>

<!--
[3:25 - 4:05 | 40s]
Workshops must pay for themselves after launch grants. 4thspace uses free rooms inside SG Youth Plan hubs and PA Youth Networks, and we keep every session small at under 10 youths. Where typical CC workshops run $90 or more per session, paying a peer coach $30 in meal and transport allowances, $25 for adult supervision, and $10 for gear upkeep costs $65, saving hosts money while a trained adult mentor or staff supervises and handles admin. Launch kits tap National Youth Council's $20 million fund and $5,000 Young ChangeMakers grants, while poly and uni club upgrades plus IPC corporate sponsors sustain equipment.
-->

---
layout: end
transition: slide-left | slide-right
bg: mesh
title: 4thspace
subtitle: "An extension of Singapore's third spaces that turns youth <em>interests</em> into community leadership."
contact: Youth Impact Hack 2026, Community Service Track
---

<div class="end-photo-wrap">
  <img src="/peer-coaching.png" alt="Certified youth peer coach guiding younger neighbourhood kids with an indoor caged practice drone" class="muse-photo" />
</div>

<!--
[4:25 - 4:40 | 15s]
4thspace is an extension of Singapore's third spaces that turns heartland youth interests into community leadership. Thank you.
-->

---
layout: two-cols
ghost: "FAQ"
bg: grid
title: "12-week heartland pilot &amp; <em>targets</em>"
---

<div class="stack-col">
  <div class="p-card">
    <div class="p-card-title olive">Pilot location &amp; group size</div>
    <div class="p-card-sub">1 SG Youth Plan hub paired with 1 PA Youth Network, running 5 to 10 youths per workshop</div>
  </div>
  <div class="p-card">
    <div class="p-card-title rust">Age bands &amp; overlap</div>
    <div class="p-card-sub">Younger learners aged 10 to 16; certified peer coaches aged 15+ overlap intentionally by maturity</div>
  </div>
  <div class="p-card">
    <div class="p-card-title ochre">Youth credentials</div>
    <div class="p-card-sub">Logged coaching hours count toward NYAA 20 to 60-hour tracks and starter kits</div>
  </div>
</div>

::right::

<div class="meter-stack">
  <div>
    <Meter :value="60" label="4-week youth return rate" display="60%+" tone="good" />
  </div>
  <div>
    <Meter :value="30" label="Learner-to-peer-coach conversion" display="30%+" tone="good" />
  </div>
</div>

<!--
FAQ slide: 12-week pilot rollout, small 5 to 10 youth group cap, age 15 to 16 overlap, and success metrics for Q&A.
-->

---
layout: default
ghost: "FAQ"
bg: dots
title: "Key <em>risks, supervision &amp; funding FAQ</em>"
---

<div class="grid-2x2">
  <div class="p-card">
    <div class="p-card-title slate">Hardest first walk-in</div>
    <div class="p-card-sub">Youths juggling family duties or low confidence rarely walk in alone, so <span class="hl-warm">MSF Youth GO!</span> workers and school counsellors make warm day-1 introductions.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title rust">Adult supervision &amp; mentor focus</div>
    <div class="p-card-sub">A <span class="hl-warm">paid adult staff or trained adult volunteer</span> supervises every workshop and handles room admin so peer coaches stay focused on their craft.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title olive">Missing niche equipment</div>
    <div class="p-card-sub">When a youth's nearest hub lacks a specific kit, nearby hubs <span class="hl-warm">swap modular kits</span> based on unmet hobby requests logged at check-in.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title ochre">Corporate cash sponsors</div>
    <div class="p-card-sub">Cash sponsorships routed through an approved IPC partner fund repairs and specialised kits with a <span class="hl-warm">250% IRAS tax deduction</span> through 2029.</div>
  </div>
</div>

<!--
FAQ slide: key adoption, adult supervision, equipment-supply, and corporate sponsorship details for Q&A.
-->

---
layout: default
ghost: "FAQ"
bg: grid
title: "Educator &amp; mentor <em>field feedback</em>"
---

<div class="grid-2x2">
  <div class="p-card">
    <div class="p-card-title slate">Introverted first step</div>
    <div class="p-card-sub">All 5 Singapore educators and youth leaders flagged that shy or low-mood youths avoid big CCAs, so <span class="hl-warm">bring-a-friend passes</span> ease day 1.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title olive">Peer coaching demand</div>
    <div class="p-card-sub">All 5 backed <span class="hl-warm">15+ peer coaching for ages 10 to 16</span> because 1 to 2-child and strained single-parent homes leave youths without role models.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title rust">Continuity beyond uni exams</div>
    <div class="p-card-sub">Hub staff and <span class="hl-warm">local 15+ peer coaches</span> hold weekly bonds while rotating uni interest clubs run 1- to 2-session skill clinics.</div>
  </div>
  <div class="p-card">
    <div class="p-card-title ochre">0 teacher follow-up</div>
    <div class="p-card-sub">Overworked teachers only drop <span class="hl-warm">1 quick interest link</span> while 4thspace runs concurrent taster tables and onboarding.</div>
  </div>
</div>

<!--
FAQ slide: feedback from 5 Singapore educators and youth leaders (Raffles Institution / Canberra Secondary, ITE / Bukit Timah rental flat, private primary/secondary tuition, Cornerstone Church, secondary history) and operational mitigations.
-->

---
layout: default
bg: grain
title: "References: <em>Needs &amp; Empowerment</em>"
---

<div class="apa-list">
  <p class="apa-item">Burton, S., Raposa, E. B., Poon, C. Y. S., Stams, G. J. J. M., &amp; Rhodes, J. (2022). Cross-age peer mentoring for youth: A meta-analysis. <em>American Journal of Community Psychology</em>, 70(1-2), 211-227. https://doi.org/10.1002/ajcp.12579</p>
  <p class="apa-item">Christensen, K. M., Hagler, M. A., Stams, G.-J., Raposa, E. B., Burton, S., &amp; Rhodes, J. E. (2020). Non-specific versus targeted approaches to youth mentoring: A follow-up meta-analysis. <em>Journal of Youth and Adolescence</em>, 49(5), 959-972. https://doi.org/10.1007/s10964-020-01233-x</p>
  <p class="apa-item">Institute of Policy Studies. (2026, September 26). <em>Families spending more on tuition and enrichment; peer pressure a factor</em>. The Straits Times / NUS NewsHub. https://nus.edu.sg/newshub/news/2026/2026-09/2026-09-26/TUITION-st-26sep-pA14.pdf</p>
  <p class="apa-item">Karcher, M. J. (2009). Increases in academic connectedness and self-esteem among high school students who serve as cross-age peer mentors. <em>Professional School Counseling</em>, 12(4), 292-299. https://doi.org/10.1177/2156759X0901200403</p>
  <p class="apa-item">Ministry of National Development. (2026, February 24). <em>Profile of occupants in HDB public rental households</em> [Parliamentary reply]. https://telescope.gov.sg/transcript/28243</p>
  <p class="apa-item">Ministry of Social and Family Development. (2026). <em>Supporting lower-income households trends report 2026</em>. https://www.msf.gov.sg/media-room/article/supporting-lower-income-households-trends-report-2026</p>
</div>

<!--
Appendix references (APA 7th edition): youth needs, rental-flat statistics, mentoring, and peer coaching research.
-->

---
layout: default
bg: grain
title: "References: <em>Resilience &amp; Youth Data</em>"
---

<div class="apa-list">
  <p class="apa-item">National Volunteer &amp; Philanthropy Centre. (2026). <em>National Giving Study 2025 youth report</em>. https://nvpc.org.sg/research/ngs-2025-youth-report/</p>
  <p class="apa-item">Need satisfaction in structured and unstructured out-of-school-time: A positive youth development approach. (2025). <em>Youth &amp; Society</em>. https://doi.org/10.1177/0044118X251372197</p>
  <p class="apa-item">Singapore Children's Society. (2019). <em>What difficult life events do children from low-income families experience?</em> (Research Bites Issue 6). https://www.childrensociety.org.sg/wp-content/uploads/2022/07/research-bites-issue-6-february-2019-1.pdf</p>
  <p class="apa-item">Toh, S. M., Khong, J., &amp; Fu, C. (2026). Promoting resilience among children and adolescents from low-income families: Three key insights. <em>SSR Snippet</em>, 2026(3). NUS Social Service Research Centre. https://fass.nus.edu.sg/ssr/snippet-2026-issue-3/</p>
  <p class="apa-item">Fei Yue Community Services. (2025). <em>Youth GO! youth services</em>. https://fycs.org/youth/youth-go/</p>
  <p class="apa-item">National Youth Achievement Award Council Singapore. (2025). <em>Service learning programme requirements</em>. https://nyaa.org/service-learning/</p>
</div>

<!--
Appendix references (APA 7th edition): local resilience research, volunteering data, and youth development programmes.
-->

---
layout: default
bg: grain
title: "References: <em>Singapore Infrastructure &amp; Rules</em>"
---

<div class="apa-list">
  <p class="apa-item">Civil Aviation Authority of Singapore. (2019). <em>Air Navigation (101 - Unmanned Aircraft Operations) Regulations 2019</em>. Singapore Statutes Online. https://sso.agc.gov.sg/SL/ANA1966-S833-2019</p>
  <p class="apa-item">Civil Aviation Authority of Singapore. (2026). <em>Unmanned aircraft registration and deregistration</em>. https://www.caas.gov.sg/unmanned-aircraft/registration-deregistration/</p>
  <p class="apa-item">Engineering Good. (2025). <em>Digital inclusion</em>. https://www.engineeringgood.org/digital-inclusion</p>
  <p class="apa-item">Inland Revenue Authority of Singapore. (2026). <em>Donations and tax deductions</em>. https://www.iras.gov.sg/taxes/other-taxes/charities/donations-tax-deductions</p>
  <p class="apa-item">Ministry of Culture, Community and Youth, &amp; National Youth Council. (2026). <em>SG Youth Plan: Developing third spaces and turning ideas into action</em>. https://www.youthplan.gov.sg/connected/developing-third-spaces/</p>
  <p class="apa-item">National Library Board. (2026). <em>MakeIT at Libraries</em>. https://www.nlb.gov.sg/main/services/MakeIT-at-Libraries</p>
  <p class="apa-item">People's Association. (2026). <em>OnePA community club courses and workshops</em>. https://www.onepa.gov.sg/courses</p>
</div>

<!--
Appendix references (APA 7th edition): Singapore third spaces, PA courses, safety regulations, and tax rules.
-->
