# Research: DDC M-EBS and QIRA risk assessment

Researched 2026-12-10. Primary sources only (ddc.moph.go.th PDFs, WHO IRIS). Thai quotes are paraphrased; page numbers refer to the PDF's printed page.

## Sources

| Key | Document | URL |
|---|---|---|
| S1 | ร่างคู่มือ M-EBS v3 (draft user manual for the M-EBS program, 170 pp, undated) | https://ddc.moph.go.th/uploads/ckeditor2//files/ร่างคู่มือM-EBS_v3.pdf |
| S2 | SOP-DDCE-SAT02-WATCH, การเฝ้าระวังเหตุการณ์ผิดปกติ (WATCH), effective 26 Jun 2024 (26 มิ.ย. 67) | https://ddc.moph.go.th/uploads/ckeditor2/ddce/files/01%20SOP-DDCE-SAT02-WATCH.pdf |
| S3 | SOP-DDCE-SAT04-RRA, การประเมินความเสี่ยงด้านโรคและภัยสุขภาพอย่างรวดเร็ว, effective 26 Jun 2024 | https://ddc.moph.go.th/uploads/ckeditor2/ddce/files/02%20SOP-DDCE-SAT04-RRA.pdf |
| S4 | SOP-DDCE-SAT03-RA, การประเมินความเสี่ยงด้านโรคและภัยสุขภาพ (weekly RA), effective 26 Jun 2024 | https://ddc.moph.go.th/uploads/ckeditor2/ddce/files/03%20SOP-DDCE-SAT03-RA.pdf |
| S5 | เงื่อนไขการตรวจสอบข่าวของกรมควบคุมโรค 2568 (DDC news-verification criteria, DCIR vs SME levels) | https://ddc.moph.go.th/uploads/ckeditor2//files/เกณฑ์การตรวจสอบข่าว_กรมควบคุมโรค_68.pdf |
| S6 | Slides: การเฝ้าระวังเหตุการณ์ ทีมตระหนักรู้สถานการณ์ และกระบวนการตรวจสอบเหตุการณ์ (นพ.เจษฎา ธนกิจเจริญกุล, กองควบคุมโรคและภัยสุขภาพในภาวะฉุกเฉิน) | https://ddc.moph.go.th/uploads/ckeditor2/files/02_Verification%20process%20edit%20BG.pdf |
| S7 | การประเมินระบบเฝ้าระวังเหตุการณ์กรมควบคุมโรค ปี 2561 (evaluation of DDC EBS, 2018) | https://www.ddc.moph.go.th/uploads/publish/1170620211201072050.pdf |
| S8 | WHO (2026). User manual for the Quick and Immediate Risk Assessment (QIRA) algorithm for Member States. ISBN 978-92-4-011279-7 | https://www.who.int/publications/i/item/9789240112797 (PDF: https://iris.who.int/server/api/core/bitstreams/7559a5ef-115f-4043-a3ea-3a4b060cc8fc/content) |
| S9 | WHO (2012). Rapid risk assessment of acute public health events. WHO/HSE/GAR/ARO/2012.1 | https://www.who.int/publications-detail-redirect/rapid-risk-assessment-of-acute-public-health-events (PDF: https://iris.who.int/server/api/core/bitstreams/53e9bf3f-55f6-412b-b90a-1ec37abd36e0/content) |
| S10 | WHO WPRO (2014). A guide to establishing event-based surveillance. ISBN 9789290613213 | https://www.who.int/publications/i/item/9789290613213 (PDF: https://iris.who.int/server/api/core/bitstreams/1e38533c-30b3-419e-89b5-94d63b30df6f/content) |
| S11 | DDC THIRA 2023 (Threat & Hazard Identification and Risk Assessment) | https://ddc.moph.go.th/uploads/ckeditor2/ddce/files/THIRA%20%202023.pdf |
| S12 | DDS (Digital Disease Surveillance) report manual, กองระบาดวิทยา | https://ddsdoe.ddc.moph.go.th/ddss/dds/dds_report_man_20250502.pdf |

---

## 1. M-EBS (กรมควบคุมโรค)

### What it is
- M-EBS is a web program at `https://mebs-ddce.ddc.moph.go.th`. Users open it in a desktop browser: Edge, Chrome, or Firefox. Safari works but the manual does not recommend it. (S1 p.1)
- The `ddce` subdomain and the SOP owner suggest that the operator is the กองควบคุมโรคและภัยสุขภาพในภาวะฉุกเฉิน (DDCE). The owning unit is กลุ่มตระหนักรู้สถานการณ์ (SAT) of DDCE. (S2 §4, S3 §4)
- **Not found:** none of the documents expands the "M" in M-EBS. The manual does not describe a native mobile app. Do not assume that "M" means "mobile."
- Lineage: กองระบาดวิทยา started the DDC EBS database in 2548 (2005). It became the "Outbreak verification version 1.0" program in 2556 (2013) and was later tied to the EOC/SAT/JIT structure from 2557 (2014). (S7 ch.1) The SOPs call the EBS tool "โปรแกรมตรวจสอบข่าวการระบาด (Event-Based Surveillance)". (S2 flowchart)

### Who uses it (roles)
- Self-registration is only for DDC staff or related agencies (บุคลากรของกรมควบคุมโรค หรือ หน่วยงานที่เกี่ยวข้อง). Registrants upload a signed copy of their official staff ID as a PDF, and an Admin approves each account. (S1 pp.2–6)
- Registration fields: username, email, password, organisation type, organisation, and user role. (S1 pp.2–5)
- User roles at registration (S1 §3.3):
  1. **Watch / SAT / Supervisor**
  2. **SMEs / PM**, with a sub-role by disease group. A user can add Watch/SAT as an "additional role".
  3. **JIT / ทีมสอบสวนโรค**, with optional Watch/SAT
  4. **Director**
  5. **Admin**, implied because Admin approves registrations
- Only SAT/WATCH members get the "เพิ่มเหตุการณ์ใหม่" (add event) button. (S1 p.11, item 3)
- Organisation levels in the event form tabs are **จังหวัด (สสจ.) / สคร. / ส่วนกลาง**. Reporting routes: สสจ. reports to its responsible สคร. สคร. reports to สสจ. and/or ส่วนกลาง. ส่วนกลาง reports only to สคร. and สปคม. (S1 pp.118–119)
- **Public and อสม.:** no evidence that the public or village health volunteers (อสม.) report directly into M-EBS. The terms อสม. and อาสาสมัคร do not appear in S1–S6. Registration requires an official staff ID, which rules out public accounts. Public information enters indirectly through the 1422 hotline, media and social media, and other channels, which the Watch team then records (see Channels). The 2018 evaluation describes community surveillance by อสม. only as a generic surveillance type and in a cited Surin study. It does not describe it as a feature of the DDC system. (S7 pp.~10, 17)

### Workflow (signal → verification → assessment → response)
From S2 (WATCH SOP), S3 (RRA SOP), S5, and S6:
1. **Receive signals** (รับแจ้งข่าว) from these sources: the EBS program, IBS and sentinel systems, SAT of สคร., กองด่าน, IHR, lab results, the **1422 DDC hotline**, public media (**EIOS**, websites, social media), and the `satmanager.ddc@gmail.com` mailbox. (S2 flowchart step 1) Older slides also list รง.506, `outbreak@health.moph.go.th`, TV, and LINE groups "SAT DDC" and "MERS T14". (S6)
2. **Verify** (ตรวจสอบข่าว) against the news-verification criteria (S5). The Watch team and Supervisor confirm with the source that the event is real. (S3 §9)
3. **Triage into importance level:**
   - **DCIR** (Director Critical Information Requirement): the Watch team reports to executives **within 30 minutes** by phone and email and notifies SMEs. A JIT investigation follows if the event meets the investigation criteria. (S2, S5 header)
   - **Meets SME criteria but not DCIR:** the Watch team notifies SMEs and follows up.
   - **Meets neither, but the Supervisor judges it unusual:** the Watch team opens an event anyway. (S2 flowchart step 2)
4. **Risk assessment:**
   - **RRA (for DCIR events):** the Watch team notifies SMEs within 30 min. SMEs complete the RRA within 115 min. The Watch team sends it to executives (อธิบดี/รองอธิบดี/ผอ.ครฉ./ผอ.กองโรค) through a LINE group and email, and attaches it to the event in the EBS program within 5 min. Total time: **120 min**. (S3 §8–9)
   - **Weekly RA:** the Watch team requests the RA by Wednesday 12:00. SMEs present it at the Monday 08:00 "SAT & SMEs" meeting. The triggers are a rising trend, wider geographic spread, a new population group, re-emergence in a previously controlled area, or an executive request. (S4 §5.8, §8–9)
5. **Response:** the Supervisor decides on field investigation and coordinates with JIT. SAT can propose opening or closing the EOC. (S2 §2.4, S6)
6. **Outputs:** a daily summary sent by LINE. Weekly outputs are a slide deck, the **Outbreak Verification List**, an executive summary, and an RA report. (S2 §5.11) M-EBS can also download a **spot report** per event. (S1 p.12)

### Event statuses and importance levels in M-EBS
- **สถานะเหตุการณ์ (follow-up status), 3 values:** รอดำเนินการ (pending) → อยู่ระหว่างการติดตาม (under follow-up) → สิ้นสุดการติดตาม (follow-up closed). (S1 pp.11, 15, 118)
- **ระดับความสำคัญ (importance level), 5 values:** รอดำเนินการ, รอตรวจสอบ (awaiting verification), ไม่เข้าเกณฑ์ตรวจสอบข่าวของ SAT, เข้าเกณฑ์ตรวจสอบข่าว แต่ไม่เข้าเกณฑ์ DCIR, เข้าเกณฑ์ตรวจสอบข่าวและเข้าเกณฑ์ DCIR. (S1 pp.11–12, 15) The event form offers 4 of these values and omits รอดำเนินการ. (S1 p.118)
- **Notification rules in the form** (S1 p.118, สาธารณภัย cluster form):
  - Notify SMEs/PM when the event meets the news-verification criteria, with or without DCIR.
  - Notify JIT and notify executives (แจ้งเตือนผู้บริหาร) when the event meets DCIR.
  - "รายงานเหตุการณ์" escalates the event to another level when it concerns that area.
- Every event keeps an edit history (ประวัติการแก้ไข). SME/PM/JIT users can attach investigation forms and reports later through "ความคิดเห็น/ข้อมูลเพิ่มเติม". (S1 pp.12, 86)

### Event categories and required data
- Event categories (หมวดหมู่) × types: **โรค** (เฉพาะราย / กลุ่มก้อน), **RTI**, **สาธารณภัย** (กลุ่มก้อน / เฉพาะราย), **การบาดเจ็บอื่นๆ** (กลุ่มก้อน / เฉพาะราย). (S1 TOC)
- The **โรค** category includes the disease group **"โรคจากการประกอบอาชีพและสิ่งแวดล้อม"** (occupational and environmental diseases). (S1 p.77)
- The **สาธารณภัย** category uses the legal disaster definition: fire, storm, flood, drought, epidemics, "other hazards", and others. Event names come from a dropdown, such as อัคคีภัย, วาตภัย/พายุ, and อุทกภัย, or are free text if the user picks "อื่นๆ". (S1 pp.105–107)

**Fields, disease cluster form** (S1 pp.76–86). Tabs are listed in order.
- **ข้อมูลทั่วไป:**
  - disease group and disease
  - date and time received
  - reporting organisation type and organisation
  - reporter name and phone
- **ข้อมูลกลุ่มผู้ป่วย:**
  - case-level data: name, sex, age in years and months, occupation, nationality, underlying disease
  - case class: PUI / suspected / probable / confirmed / excluded
  - flags: migrant worker, foreign tourist, "found in animal/environment, not in patient"
  - auto-calculated rates: attack rate = cases×100/population at risk; CFR = deaths×100/cases
  - vaccination history, including the place of vaccination (province/district/subdistrict)
- **สถานที่:**
  - domestic or abroad
  - จังหวัด → อำเภอ/เขต → ตำบล/แขวง → หมู่ที่
  - place type (e.g. เรือนจำ) and place name
- **ตัวอย่างส่งตรวจ / Lab:**
  - specimen and specimen count
  - collecting agency and collection/sent dates
  - testing lab and method
  - result date and result (positive / negative / pending)
  - attached file, max 10 MB
- **ปัจจัยเสี่ยง:** free-text risk factors, ≤300 characters each, multiple allowed.
- **ข้อมูลเหตุการณ์/มาตรการ** (separate sub-tabs for จังหวัด / สคร. / ส่วนกลาง):
  - importance level and status
  - investigation yes/no, with start date, end date, and days
  - notify SME/PM, JIT, executives, or other units
  - measures taken as free text
  - **risk assessment as free text**: M-EBS has no structured risk-assessment field or matrix (S1 p.86, p.104)

**สาธารณภัย cluster form** (S1 pp.107–118). It adds:
- date and time of the event, separate from the date received
- aggregate counts: IPD / OPD / injured but not hospitalised or uninjured / dead at scene / dead in transit / dead at facility / dead during referral, with an auto total
- migrant and tourist flags
- **พื้นที่ที่เกี่ยวข้อง**: related areas, more than one allowed

The RTI form adds structured person, vehicle, and road/environment risk factors. (S1 pp.96–101)

### Location capture
- Location uses cascading dropdowns: **จังหวัด → อำเภอ/เขต → ตำบล/แขวง**, each filtered by its parent, plus a numeric **หมู่ที่** field, place type, and place name. A "ต่างประเทศ" option takes a country instead. (S1 pp.79–80, 112–115)
- Search and export filter by the same 3 levels. Export is Excel or CSV. (S1 pp.19–20)
- **No GPS or lat/long field** appears anywhere in the manual.

### Channels
- **Web:** M-EBS web app (S1).
- **LINE:**
  - the user profile stores a **LINE UUID**, which suggests LINE push notifications, but the manual does not say what is pushed (S1 pp.164–165)
  - helpdesk is a LINE Official Account, "IM Help Desk" (S1 p.43ff)
  - executives receive RRAs and daily summaries through LINE groups (S2, S3)
- **In-app notifications:** a bell icon (S1 p.162).
- **Other intake:** email, phone, the 1422 hotline, EIOS, and media. Staff enter these into the system; they do not feed it automatically. (S2, S6)
- **Mobile app:** none found.

### Environmental, occupational, and pollution coverage
Yes. The verification criteria (S5, section 2) contain "โรคจากการประกอบอาชีพและสิ่งแวดล้อม". Rendered pages 26–28 confirm the column assignment ("-" means no criterion at that level).

**Occupational diseases under พ.ร.บ.ควบคุมโรคจากการประกอบอาชีพและโรคจากสิ่งแวดล้อม พ.ศ. 2562** (SME level):
- lead
- silica
- asbestos
- confined space
- pesticide poisoning

**Environmental diseases:**
- **Lead** (SME level).
- **PM2.5** (SME level). An area counts as affected when the PCD or another certified station shows a 24-h mean above **37.5 µg/m³**. The event is a cluster of **≥20 OPD/IPD cases in 1 week** in the same place (school, factory, workplace, or village) with:
  - COPD exacerbation
  - acute asthma
  - acute ischaemic heart disease
  - STEMI/NSTEMI
  - or other PM2.5-related events

**Events not listed in the Act:**
- **SME level:**
  - gas leak in a non-occupational enclosed space, with ≥3 deaths or >3 injured
  - landfill fire not contained within 72 h, plus ≥10 affected, ≥5 OPD, ≥3 IPD, or evacuation
  - suspected heavy-metal or VOC poisoning, ≥10 cases
  - heat stroke death, ≥1 (ICD-10 T67.0)
  - ≥2 deaths with a suspected common cause in one workplace, or a novel occupational/environmental disease (≥1 case)
- **DCIR level:**
  - **radioactive material lost or leaked**
  - **explosion, fire, or chemical release at an industrial site** meeting 2 of 3 conditions: impact radius >500 m; ≥3 deaths or ≥15 people affected or injured; evacuation declared or shelter opened
  - **chemical or oil spill into water >1,000 t with widespread impact**

S6 shows that EBS event types in DDC training explicitly include "environmental hazards including chemical and radio-nuclear events". It also lists *Complexity Analysis Factors* such as toxic and chemical contamination and temperature/climate/environment.

### Sibling and adjacent systems
- **DDS (Digital Disease Surveillance), กองระบาดวิทยา:** `ddsdoe.ddc.moph.go.th/ddss/`. This is indicator-based case reporting that replaced paper รง.506 from 1 Jan 2024 and is fed by hospital API. It is **not** EBS. (S12, plus search results citing WESR/OSIR papers)
- **กองโรคจากการประกอบอาชีพและสิ่งแวดล้อม (DOED):** I found no evidence of a separate DOED event-based reporting system. DOED's event criteria are built into the DDC verification criteria (S5) and the occupational/environmental disease group in M-EBS (S1). Statutory notification under the 2019 Act exists, but I did not find a public page that describes its online reporting system. **Unverified.**
- **EIOS** (WHO Epidemic Intelligence from Open Sources) is used by the Watch team as a media-scanning source. (S2)

### Inconsistencies worth noting
- The DCIR reporting deadline is "within 30 min" in S2 and S5. The DCIR definition in S2–S4 says "requires urgent response within 24 hours". These are different clocks: notification versus response.
- S1 is labelled "ร่าง" (draft) v3 and is undated, and its page numbers are inconsistent (x/168 vs x/170). Field lists may have changed.

---

## 2. QIRA

### Definition: found
**QIRA = Quick and Immediate Risk Assessment (algorithm).** It is a **WHO** tool, not a DDC-invented method. The global user manual was published in 2026 (ISBN 978-92-4-011279-7). (S8)
- It was first created and used by **WHO SEARO**, based on tools from WPRO and ECDC and on the WHO 2012 RRA principles. It was adapted for global use in 2024 after a survey of 19 Member States and pilots in 6. (S8 §2)
- **Thai link:** the acknowledgements list **Ministry of Public Health, Thailand – Pantila Taweewigyakarn and Jessada Thanakitjaroenkul**, and WHO Country Office Thailand, as contributors and testers. (S8 p.v) Jessada Thanakitjaroenkul also wrote the DDC verification slides (S6).
- **However, I found no DDC document that formally adopts QIRA.**
  - A site search of ddc.moph.go.th for "QIRA" returned nothing relevant.
  - DDC's own RRA and RA SOPs (S3, S4) tell SMEs to use the **"WHO's Risk matrix หรือ ECDC Algorithm"**, or a disease-specific accepted method. Their only cited methodological reference is *Rapid Risk Assessment of Acute Public Health Events, WHO 2012*.
  - QIRA derives from the SEARO/ECDC algorithm lineage, so the "ECDC Algorithm" in the DDC SOPs may be a predecessor. That link is my inference; no source confirms it.

### Where QIRA sits
QIRA sits inside the public health intelligence (PHI) workflow: **Detection → Verification → Risk assessment (QIRA immediate, then MS-RRA comprehensive) → Communication/Action.** (S8 Fig. 1)
- QIRA is meant for the routine detection/verification team, for **verified events**. It can also run on unverified **signals** when urgent. (S8 §1.4, glossary)
- **MS-RRA** (Member State Rapid Risk Assessment tool) is the deeper, multidisciplinary follow-on. (S8 §1.4)
- Definitions (S8 glossary):
  - **Signal:** data or information that may represent an acute risk to human health, from IBS or EBS.
  - **Verification:** proactively cross-checking validity with the original or additional sources, or by field investigation, to remove hoaxes, rumours, and artefacts.
  - **Event:** a verified signal.

### Structure (S8 §3, Fig. 2)
- The algorithm is a set of hierarchical questions with **yes / no / unknown** answers. It covers 5 domains, run in one direction, and assesses the likelihood of worsening and the impact.
- **Domains:**
  1. High-threat hazard
  2. Exposure
  3. Severity
  4. Potential spread and scale
  5. Capacity (including vulnerabilities)
- **Questions:**
  - Q1: Does the signal or event involve a hazard predefined as high-threat in your area? If there is no list, choose unknown.
  - Q2: Is further exposure likely?
  - Q3: Is the disease likely to be moderate to severe among cases in this population?
  - Q4.1: Are a significant number of people currently affected?
  - Q4.2: Could a high number of cases or substantial geographical spread be expected?
  - Q5.1: Is the health-care system likely to be overwhelmed?
  - Q5.2: Are capacities for prevention and control measures in place?
- **Output:** 5 levels: **very low, low, moderate, high, very high**. **It is not a likelihood × impact matrix.** It is a decision tree.
- **Pathways**, as I read them from the Fig. 2 image on PDF p.21 (check against the original):
  - Q1 = yes → Q5.2. Capacity in place → **High**; otherwise → **Very high**.
  - Q1 = no/unknown → Q2.
    - Q2 = no → Q4.1.
      - Q4.1 = no → **Very low**.
      - Q4.1 = yes/unknown → Q5.2: yes → **Very low**, no/unknown → **Low**.
    - Q2 = yes/unknown → Q3.
      - Q3 = no → Q4.2.
        - Q4.2 = no → Q5.2 (very low / low).
        - Q4.2 = yes/unknown → Q5.2 (low / moderate).
      - Q3 = yes/unknown → Q4.2.
        - Q4.2 = no → Q5.2 (low / moderate).
        - Q4.2 = yes/unknown → Q5.1.
          - Q5.1 = no → Q5.2 (moderate / high).
          - Q5.1 = yes/unknown → Q5.2 (high / very high).
  - Overall, "unknown" is treated as the worse answer.
- **Mapping to actions:** Member States **predefine immediate actions per risk level**. The tool leaves them blank ("Add immediate actions"). WHO's example actions:
  - inform top management
  - deploy rapid response teams
  - consider activating the emergency response plan
  - provide support: enhanced surveillance, lab, investigation, clinical management, supplies
  - monitor through routine surveillance
  - share information with neighbouring provinces
  - perform a comprehensive RRA
  - discard the signal or event
- **Footnotes:**
  - IHR Annex 2 notification decisions are independent of QIRA.
  - International spread → share information with neighbours.
  - High public concern or political sensitivity → faster release and more senior engagement.
  - For a novel hazard, the team decides which branch to take at Q1.
- **Confidence** (high / moderate / low) is recorded after the algorithm runs, using criteria on information gaps, expert agreement, and variability (Table 1). Results go on a **Results Recording Form** (Annex 1).
- **Scope** is defined first: event, why, area, population, and time window. (§4.2)
- **Limitations** (§4.7):
  - yes/no answers lose nuance
  - cannot estimate importation or zoonotic spillover likelihood, though assumptions allow workarounds
  - not recommended for the overall risk of multi-hazard disasters
- **All-hazards:** the high-threat list can include radiological, industrial, and chemical hazards. Lists may reference IHR Annex 2 and WHO's list of chemicals of public health concern. (§4.1) This makes it usable for pollution and chemical events.

### Contrast: WHO 2012 Rapid Risk Assessment (S9)

| | WHO 2012 RRA | QIRA (2026) |
|---|---|---|
| Method | Hazard + exposure + context assessment, then a **risk matrix** of likelihood × consequences | Yes/no/unknown **decision tree** over 5 domains |
| Likelihood scale | Almost certain (≥95%), highly likely (70–94%), likely (30–69%), unlikely (5–29%), very unlikely (<5%) | None explicit |
| Consequence scale | Minimal, minor, moderate, major, severe, defined by impact, disruption, extra control measures, and cost; consider STEEEP consequences | None explicit |
| Levels | **Low / Moderate / High / Very high** (4) | Very low / Low / Moderate / High / Very high (5) |
| Action mapping | Built in. **Low:** standard protocols and routine surveillance. **Moderate:** assign roles; specific monitoring or control such as enhanced surveillance or vaccination. **High:** senior management attention; may establish command and control; additional measures. **Very high:** immediate response even out of hours; command and control within hours; serious control measures likely | Member State predefines per level |
| Who and when | Multidisciplinary team, after confirmation | Detection/verification team, immediately, even pre-verification |
| Confidence | Required | Required (Table 1) |

The 2012 manual also gives **signal triage** questions (Box 1):
- Is the source official?
- Are there multiple independent sources?
- Are time, place, and person given?
- Is a clinical description given?
- Has a similar event happened before?

It also gives a triage outcome table (Table 1):
- false rumour → discard and possibly communicate
- confirmed but not an immediate risk → monitor
- confirmed and possibly an immediate risk → full RA with confidence, plus recommendations

DDC's RA and RRA SOPs cite this document (S3 §7.2, S4 §7.2).

### WHO EBS guidance (S10, WPRO 2014)
- **EBS definition:** "the organized and rapid capture of information about events that are a potential risk to public health" through formal and informal channels. Events are either human disease (clusters, unusual patterns, unexpected deaths) or **potential exposure**: animal disease or deaths, contaminated food or water, and **environmental hazards including chemical and radio-nuclear events**. DDC uses this exact text in S6.
- **Example event definitions:**
  - a cluster of deaths, or ≥3 cases of unknown aetiology, in a facility, village, construction site, mine, school, or institution within 2 weeks
  - any unusual community event that may affect health
  - any event that raises community concern
- **Minimum intake data:**
  - unique ID
  - geographic area
  - report date and reporter contact
  - event date and time
  - description
  - actions taken
- **Confirmation and assessment data:**
  - report and confirmation dates
  - location
  - onset date
  - cases and deaths, with descriptions
  - actions
  - **status (ongoing / controlled)**
  - who was informed
  - source
  - assistance needed
- **Confirmation** (the event is real) is separate from **assessment** (whether the event is a public health risk). With limited resources, the central level confirms and assesses within 24 h. A report is more likely true when it has multiple independent sources, a trained health worker as reporter, or a clear time/place/person.
- **Assessment checklist:** if any item is yes, a response is triggered. Items include a notifiable disease, high spread potential, excess morbidity or mortality, an unusual disease, a cluster, a contaminated product, trade or travel impact, or nosocomial spread. For non-human events: a known or possible human-health consequence, such as a chemical spill or animal die-off.
- **Community involvement:**
  - **direct:** public reports to a hotline, website, or SMS
  - **indirect:** through community organisations and designated members such as **community health volunteers**, which gives higher specificity
- **Feedback bulletin metrics:** events reported, assessed, confirmed, and not confirmed, by source.

### Closest candidates, if the requester meant something other than WHO QIRA
1. **WHO QIRA** (S8). Best match; Thai MOPH staff contributed to it.
2. **WHO 2012 RRA risk matrix** (S9). This is what DDC SOPs actually prescribe.
3. **"ECDC Algorithm"**, named in DDC SOPs S3 and S4 but not attached in the published PDFs. The specific ECDC document was not identified.
4. **DDC THIRA 2023** (S11). Threat & Hazard Identification and Risk Assessment is a strategic preparedness exercise that rates likelihood × impact per threat. It is **not** an event-level tool, but its similar name could cause confusion.
5. **WHO MS-RRA**, the comprehensive Member State RRA tool that follows QIRA. (S8 §1.4)

---

## Gaps and unverified points
- What "M" stands for in M-EBS.
- Whether M-EBS has a mobile app or LINE intake. Only LINE UUID notifications and the LINE OA helpdesk are documented.
- Whether DDC has formally adopted QIRA. I found no DDC document saying so.
- The exact branch-to-level mapping in QIRA Fig. 2. I read it from the figure image; check it against the official figure or the separate algorithm PDF (https://www.who.int/publications/m/item/quick-and-immediate-risk-assessment-(qira)-algorithm-for-potential-adaptation-for-use-in-member-states-or-other-areas).
- DOED's own online notification system under the 2019 Act.

## Addendum: WHO WPRO "A Guide to Establishing Event-Based Surveillance" (full read)
Source: https://iris.who.int/server/api/core/bitstreams/1e38533c-30b3-419e-89b5-94d63b30df6f/content (© WHO 2008, ISBN 978 92 9061 321 3, 24 pp.)

- EBS scope explicitly includes "contaminated food products or water, and environmental hazards including chemical and radio-nuclear events" (p.3); External Links: environmental events (water discoloration, chemical spills) must be reported/confirmed/assessed/responded to, with links to the agency responsible for environmental hazards (p.18).
- Pipeline: report → triage → **confirmation** (is it a REAL event?) → **assessment** (is it a public-health risk?) → response (p.16). "A confirmed report does not mean the event is a potential risk."
- Confirmation guidance: more likely true if confirmed by **multiple different sources**, reported by trained HCW, and has clear TIME/PLACE/PERSON (p.16).
- Two data stages: Step 1 reporting form (unique ID, area, reporting date + reporter contact, date/time occurred, description, actions taken) (p.13; sample form Fig.4: date, what, when, where, how many affected, deaths, other info, reporter name/phone). Step 2 confirmation/assessment record (Fig.5, 15 fields: report datetime, **confirmation date**, event, location, onset date, cases, case description, deaths, death description, actions taken, **status ongoing/controlled**, who informed, source of info, assistance needed, remarks) (p.15). Step 3 log all response decisions/actions. Step 4 feedback to every reporting source.
- Bulletin metrics: # reported, # assessed, # confirmed, **# not confirmed (false rumours)**, source of reporting (p.15).
- Assessment example is a yes/no checklist; any yes → response; has a "non-human health events" block (chemical spill, possible consequence for human health) (p.17).
- Minimum requirement: assessment team and rapid response capacity must exist BEFORE launch; central-level assessment within 24 h of report (p.8, p.16).
- Community: direct public reporting = high sensitivity / low specificity / heavy workload; indirect via trained designated members (e.g. village health volunteers) = higher specificity (p.11).
- M&E: timeliness/accuracy per source, PPV of initial assessments, time from notification to response; evaluate ≥2 events/year end-to-end (p.19).
