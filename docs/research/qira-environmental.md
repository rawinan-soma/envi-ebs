# Research: QIRA for environmental and pollution events

Researched 2026-12-10 for issue #4. I used primary sources only and read every PDF in full, either as extracted text or as a rendered page. "PDF p." is the page index in the PDF file. "printed p." is the number printed on the page, where the two differ. Quotes are verbatim. Text marked **Proposal (AI, not expert-reviewed)** is the AI researcher's own recommendation (Claude), comes from no source, and has not been reviewed by a domain expert. ในภาษาไทย: ข้อเสนอจาก AI ยังไม่ผ่านการตรวจโดยผู้เชี่ยวชาญ

## Sources

| Key | Document | URL |
|---|---|---|
| Q | WHO (2026). *User manual for the Quick and Immediate Risk Assessment (QIRA) algorithm for Member States*. ISBN 978-92-4-011279-7. 58 PDF pages; for pp. 12–57, printed p. = PDF p. − 11 | https://iris.who.int/server/api/core/bitstreams/7559a5ef-115f-4043-a3ea-3a4b060cc8fc/content |
| D | กรมควบคุมโรค, เงื่อนไขการตรวจสอบข่าวของกรมควบคุมโรค (DCIR / SME criteria). 31 pp.; PDF p. = printed p. Footer p.31: "เริ่มใช้ ณ 21 ตุลาคม 2567 … อัปเดตเกณฑ์ตรวจสอบข่าวฉบับปรับปรุงเดือนตุลาคม 2567" | https://ddc.moph.go.th/uploads/ckeditor2//files/เกณฑ์การตรวจสอบข่าว_กรมควบคุมโรค_68.pdf |
| E63 | ประกาศกระทรวงสาธารณสุข เรื่อง ชื่อหรืออาการสำคัญของโรคจากสิ่งแวดล้อม พ.ศ. 2563. ราชกิจจานุเบกษา เล่ม 138 ตอนพิเศษ 23 ง หน้า 5 (1 ก.พ. 2564). **Repealed by E68** | https://ddc.moph.go.th/uploads/ckeditor2//files/ม.7(1)%20-%20โรค%20Env.pdf |
| E68 | ประกาศกระทรวงสาธารณสุข เรื่อง ชื่อหรืออาการสำคัญของโรคจากสิ่งแวดล้อม พ.ศ. 2568. ราชกิจจานุเบกษา เล่ม 142 ตอนพิเศษ 348 ง หน้า 12–14 (31 ต.ค. 2568), signed 17 ต.ค. 2568. The PDF text layer is garbled, so I read the rendered pages | https://ddc.moph.go.th/uploads/ckeditor2//files/ประกาศ_ชื่อหรืออาการสำคัญของโรคจากสิ่งแวดล้อม23062026.pdf (linked from https://ddc.moph.go.th/doed/pagecontent.php?page=568&dept=doed) |
| R | WHA77.17 (2024), IHR amendments. The full amended Annex 2 is on PDF pp. 49–51 | https://apps.who.int/gb/ebwha/pdf_files/WHA77/A77_R17-en.pdf |
| G | WHO (2010). *WHO Guidance for the Use of Annex 2 of the IHR (2005)*. WHO/HSE/IHR/2010.4. PDF p. = printed p. | https://cdn.who.int/media/docs/default-source/documents/emergencies/who-guidance-for-use-of-annex-20b384e1a-1699-4794-a4d0-7c7b806cb31f.pdf |
| W | WHO, "10 chemicals of public health concern". QIRA cites this page as ref. 15 | https://www.who.int/news-room/photo-story/detail/10-chemicals-of-public-health-concern |

---

## Part 1. The QIRA algorithm as published

### 1.1 Figure 2 verified: the pathway in `mebs-qira-who-ebs.md` is correct

Fig. 2 is on Q PDF p.21 (printed p.10). It is vector art, not an embedded image. I rendered it at 250 dpi and traced every arrow. I cross-checked the result against the corrected question-routing form (Q PDF p.47, printed p.36) and the "asked only if" rules in Table 2 (Q PDF pp.22–29).

```
Q1 high-threat hazard?
├─ Yes ─────────────────────────────────────────────→ 5.2(d)
└─ No/Unknown → Q2 further exposure likely?
   ├─ No → Q4.1 significant number currently affected?
   │        ├─ No ───────────────────────────────────→ VERY LOW
   │        └─ Yes/Unknown ─────────────────────────→ 5.2(a)
   └─ Yes/Unknown → Q3 moderate-to-severe?
      ├─ No → Q4.2 high number / substantial spread expected?
      │        ├─ No ───────────────────────────────→ 5.2(a)
      │        └─ Yes/Unknown ──────────────────────→ 5.2(b)
      └─ Yes/Unknown → Q4.2
               ├─ No ───────────────────────────────→ 5.2(b)
               └─ Yes/Unknown → Q5.1 health system overwhelmed?
                        ├─ No ──────────────────────→ 5.2(c)
                        └─ Yes/Unknown ─────────────→ 5.2(d)

Q5.2 "Are capacities for prevention and control measures in place?"
         Yes        No/Unknown
5.2(a)   Very low   Low
5.2(b)   Low        Moderate
5.2(c)   Moderate   High
5.2(d)   High       Very high
```

These are the 5 levels: very low, low, moderate, high, very high (Q §3.3, PDF p.15). Every path ends at Q5.2 except "Q2 No → Q4.1 No", which goes straight to Very low.

**Correction to the earlier note.** `mebs-qira-who-ebs.md` says "unknown is treated as the worse answer" everywhere. That is wrong for Q1. At Q1, Unknown follows the **No** path, which means a full assessment, not the high-threat shortcut. Fig. 2 note 4 states this (Q PDF p.21). At Q2, Q3, Q4.1, Q4.2 and Q5.1, Unknown goes with Yes. At Q5.2, Unknown goes with No. At those six questions, Unknown always takes the higher-risk branch.

**Erratum in the manual.** The blank form in Annex 1 (Q PDF p.33, printed p.22) prints the Q4.2 wording on the Q4.1 row as well. Its routing note reads "If the answer to both questions 3 and 5 are yes or unknown, go to question 5.1". The copy of the form in Annex 2 (Q PDF p.47, printed p.36) is correct:
- Q4.1: "Are a significant number of people currently affected? If no, there are no subsequent questions. If yes or unknown, go to question 5.2."
- Q4.2: "If the answers to both questions 3 and 4.2 are yes or unknown, go to question 5.1. Otherwise, go to question 5.2."

Build from the Annex 2 version.

**Ceiling of each path.** This follows from the tree above and is not stated in Q:

| Path | Highest reachable level |
|---|---|
| Q1 = Yes | Very high, or High if Q5.2 = Yes |
| Q2 = No (exposure has stopped) | **Low** |
| Q3 = No | Moderate |
| Q3 = Yes/Unk, Q4.2 = No | Moderate |
| Q5.1 = No | High |
| Q5.1 = Yes/Unk | Very high |

### 1.2 Guidance for each question (Q Table 2, PDF pp.22–29, printed pp.11–18)

**Domain 1, high-threat hazard.** "This domain assesses whether the event is caused by a high-threat hazard, which may be infectious, chemical or radiological/nuclear." (PDF p.22)
- **Q1.** "Does the signal or event involve a hazard predefined as a high threat in your geographical area?"
- Answer **yes** if guiding questions A and B are both yes and C is no. Then "the algorithm leads the team directly to the Capacity domain".
- Answer **no/unknown** "if the answer to question A or B is no or the answers to questions A and B are both yes AND the answer to question C is yes." (PDF p.22)
- **A.** "Is there a predefined list of high-threat hazards in your geographical area?" The example list contains infectious agents only: smallpox, polio, novel influenza, SARS, severe acute pneumonia of unknown cause, high-threat VHF, and MERS. (PDF p.23)
- **B.** "Answer yes if the event involves a hazard (i.e. infectious, chemical or radiological/nuclear) predefined as a high threat … Answer no if the hazard is not included in the predefined list … or if the hazard is unknown." (PDF p.23)
- **C.** C lets the team assess a listed hazard through all domains anyway. "Caution: This decision is critical to the assessment and should be justified with compelling reasons. These reasons should also be clearly stipulated in the Results Recording Form." (PDF p.23)
- Footnote 5 differs slightly from B: "If the hazard is novel or unknown, the risk assessment team should decide whether to follow the pathway associated with answering yes or no". (PDF p.16 §3.5; Fig. 2 note 5, PDF p.21)
- §3.5 and the note on assumptions cover events outside the country and zoonoses that have not yet spilled over. The team must assume a detected case and record that assumption. (PDF p.24)

**Domain 2, exposure.** **Q2.** "Is further exposure likely to take place?" (PDF pp.24–25)
- Answer **yes** if A, B and C are all yes, **no** if any is no, and "unknown in case of uncertainties".
- **A.** "Is the hazard still present?" Hazards include "chemical hazards" and "radiological/nuclear hazards".
- **B.** "Can people still be exposed to the hazard?" Exposure routes include "the environment, such as contaminated water, air or soil, or radiological emissions".
- **C.** Is the population susceptible? One case is "the concentration of a chemical or nuclear substance is above the threshold known to cause adverse health impacts."

**Domain 3, severity.** **Q3.** "Is the disease likely to be moderate to severe among cases in this population?" (PDF pp.25–26)
- Ask it only if Q2 is yes or unknown.
- Answer **yes** if any of A, B or C is yes:
  - **A.** Is the CFR moderate to high?
  - **B.** Has the disease caused high morbidity, or is it known to cause high morbidity? Consider ICU admissions, severe complications, and long-term sequelae.
  - **C.** Has unusually high morbidity or mortality been observed compared with what is known?
- Table 2 gives no rule for "unknown" here. Fig. 2 routes Unknown with Yes.

**Domain 4, potential spread and scale.** (PDF pp.26–27)
- **Q4.1.** "Are a significant number of people currently affected?" Ask it only if Q2 is no. Answer yes "if the number of affected people is considered significant compared with what is usually expected from the same or a similar event".
- **Q4.2.** "Could a high number of cases or substantial geographical spread be expected in the future?" Ask it only if Q2 is yes or unknown. Answer yes if A1 and A2 are both yes, or if B or C is yes.
  - **A1.** High potential to spread in nature. For a chemical or nuclear hazard: "the hazard has a high potential of spreading."
  - **A2.** Frequent contact. For chemicals: "is there continued high-level exposure to or intake of the substances?"
  - **B.** A high attack rate relative to population, place and time.
  - **C.** If the route or hazard is unknown, a moderate-to-high number of cases in a short period.

**Domain 5, capacity.** (PDF pp.27–29)
- **Q5.1.** "Is the health care system likely to be overwhelmed?" Ask it only if Q2, Q3 and Q4.2 are all yes or unknown. Answer yes if A is yes:
  - **A.** Are health care systems overwhelmed, or likely to be, because of rapid increases in cases needing hospitalization or ICU? Consider beds, workforce, equipment, and current and projected admissions.
- **Q5.2.** "Are capacities for prevention and control measures in place?" Answer **yes** only if B, C and D are yes and E is no:
  - **B.** Effective public health measures are available and implemented or ready. These include "measures to ensure proper disposal of contaminated sources and environmental cleaning; removal of products from the market".
  - **C.** Adequate clinical management, including "therapeutics with proven efficacy are available and affordable".
  - **D.** High public awareness, supported by effective RCCE.
  - **E.** Major vulnerabilities or barriers, such as humanitarian crises, natural disasters, concurrent outbreaks, resource gaps, or lack of trust. "Caution: Expert judgment is key when responding to Question 5.2.E." (PDF p.29)

### 1.3 Recording, confidence and reassessment

- **What to record** (§4.4, PDF p.19): "The answers to each question included in the algorithm, the risk classification, a brief rationale for conducting the risk assessment, proposed actions and the confidence level should be documented". Member States may adapt the form.
- **Results Recording Form** (Annex 1, PDF p.32) has these fields:
  - Signal/event
  - Member State/subnational area
  - Date of QIRA
  - **Version**
  - Brief summary and scope: time, place, person; what event and why; which area; which population; and the "forward-looking window of the assessment – that is, up until which time in the future may the assessment be considered valid"
  - Risk level classification
  - Rationale
  - Confidence level
  - Proposed actions
  - Other considerations
- **Answer form** (PDF pp.33, 47): one row per question with Yes / No / Unknown boxes and routing text.
- **Scope** is fixed before the algorithm runs: event, why, area, population, and timeline (§4.2, PDF p.17).
- **Confidence** is assessed after the algorithm runs (§4.3 and Table 1, PDF pp.17–18). Levels are High, Moderate and Low. They correspond to Low, Moderate and High uncertainty, judged on information gaps, expert agreement, and natural variability.
- **Reassessment** (§4.5, PDF p.19): "a changed situation may merit repeating the risk assessment … depending on epidemiological or contextual developments. In addition, if the confidence … is not high, a reassessment might be necessary when new information becomes available." For "serious public health implications", a deeper RRA such as MS-RRA "should be conducted". The worked example's form shows "Version: 1" and lists the action "Update the risk assessment when significant changes in epidemiology and/or contextual changes occur" (PDF pp.45–46).
- **Documented assumptions:** modified questions and assumptions "must" be recorded on the form (PDF pp.20, 24).
- **Actions:** these are predefined per level by the Member State (§3.4, PDF p.15). The team may add event-specific actions outside the list. For systematic event-specific actions, the manual points to MS-RRA (PDF p.46).
- **IHR:** "Decisions about notification under the Regulations are not conditional on the results of the QIRA algorithm" (§3.5 and §4.6, PDF pp.16, 19). QIRA findings "can be used to apply Annex 2", because the content is aligned.

### 1.4 Worked examples, and what applies to chemical, environmental and radiation events

- The only worked example is a **dengue outbreak** in fictional "Tripura" (Annex 2, PDF pp.34–46). Its path: Q1 No → Q2 Yes → Q3 Yes → Q4.2 Yes → Q5.1 Yes → Q5.2 Yes → **High**, with Moderate confidence. Q1 = No because dengue is endemic and not on the country's list of more than 10 high-threat hazards (PDF p.38). **The manual has no chemical, environmental or radiation worked example.**
- Text specific to chemicals and radiation appears only in the guiding questions quoted in 1.2: Q2.A/B/C, Q4.2.A1/A2 and Q5.2.B.
- §4.1 (PDF p.17) says the high-threat list "may include infectious and noninfectious agents (e.g. radiological incidents, or industrial and chemical-related accidents)". Teams "might refer to Annex 2 of the IHR (2005) … including … WHA77.17 … and other resources, such as WHO's list of chemicals of public health concern … Hazards identified by applying of the STAR process could also potentially contribute". The list "can include hazards that commonly lead to activation of the predefined immediate actions … under the high or very high-risk level", and "may differ between a Member State and its subnational areas."
- **Disasters** (§4.7.3, PDF p.20): QIRA "is not recommended for estimating the overall risk level of disasters or complex emergencies". It "can be used to estimate the risk levels for different acute public health events that occur in the context of disasters", for example cholera during a flood. This applies to ADR 0001's "pollution after natural disasters": assess each pollution event separately, not the disaster as a whole.
- Annex 3 (PDF pp.48, 55) lists the **WHO Human Health Risk Assessment Toolkit: chemical hazards (2021)** as the hazard-specific tool for chemicals. It separates QIRA from planning tools (STAR) and from hazard-specific tools.

---

## Part 2. Candidate high-threat pollution hazards for Q1 in Thailand

### 2.1 What the sources say

**D: DDC news-verification criteria** (section 2, "โรคจากการประกอบอาชีพและสิ่งแวดล้อม"). I confirmed which column each item sits in by rendering p.27. "–" means the criteria set no threshold at that level.

| Item (D §) | DCIR (report to executives ≤30 min) | SME threshold | D page |
|---|---|---|---|
| 2.1.2.1 Lead (โรคจากตะกั่ว), environmental | – | ≥1 death in a vulnerable or high-exposure group; ≥3 diagnosed in one event or village within 1 yr; BLL ≥5 µg/dL in children (≥3 cases/yr) or in a pregnant woman (≥1), or >10 µg/dL in adults (≥5 cases/yr) | 22–23 |
| 2.1.2.2 PM2.5 | – | Area with 24-h mean >37.5 µg/m³ and a cluster of ≥20 OPD/IPD cases in 1 week (COPD exacerbation, acute asthma, acute IHD, STEMI/NSTEMI), or other PM2.5 events | 24–25 |
| 2.1.3.1 Non-occupational gas leak in an enclosed space | – | ≥3 deaths or >3 injured | 25 |
| 2.1.3.2 Landfill fire | – | Not controlled within 72 h, plus ≥10 affected, ≥5 OPD, ≥3 IPD, or evacuation | 26 |
| 2.1.3.3 Suspected heavy-metal (non-lead) or VOC poisoning | – | ≥10 cases in one event or workplace | 26 |
| 2.1.3.4 Heat stroke (T67.0), excluding running events | – | ≥1 confirmed death | 26 |
| 2.1.3.5 Common-cause deaths or a never-seen occupational/environmental disease | – | ≥2 deaths, or ≥1 novel or rare case | 27 |
| **2.1.3.6 Radioactive material lost or leaked** | **Any**, "อาจมีหรือไม่มี ผลกระทบต่อผู้ปฏิบัติงาน/ประชาชน/สิ่งแวดล้อม" | – | 27 |
| **2.1.3.7 Explosion, fire or chemical release at an establishment** (industrial estate, factory, chemical or hazardous-substance warehouse, fireworks factory) | **2 of 3:** affected radius >500 m; ≥3 deaths or ≥15 exposed or injured; evacuation declared or shelter opened | – | 27 |
| **2.1.3.8 Chemical or oil spill into a water body** | **>1,000 t** "และมีผู้ได้รับผลกระทบอย่างกว้างขวาง" | – | 28 |
| 5.1 Heat stroke at running events | – | Deaths or heat-stroke cases at running events | 29 |
| III. Any IHR-notifiable event / potential PHEIC under Annex 2 | Yes | – | 30–31 |

D has **no** item for non-infectious chemicals in food, pollution after a natural disaster, water pollution below the 1,000 t threshold, mine or mineral dust reaching communities, or noise, odour or vibration. D's food items (1.3) are infectious only, plus botulism (D p.5).

**E63 → E68: environmental diseases notifiable under the 2019 Act.**
- E63 (2563) named two: lead and PM2.5 (E63 p.5).
- **E68 (2568) repealed E63 and an amendment, "(ฉบับที่ 2) พ.ศ. 2565", which I did not read.** E68 now lists three environmental diseases (E68 RG pp.12–14):
  1. "โรคหรืออาการที่เกิดจากตะกั่วหรือสารประกอบของตะกั่ว". Key symptoms are listed for under-15s and for pregnant women.
  2. "โรคหรืออาการที่เกิดจากการสัมผัสฝุ่นละอองขนาดไม่เกิน 2.5 ไมครอน", applied where PM2.5 exceeds the legal standard. Symptoms cover COPD exacerbation, acute asthma, acute IHD and STEMI/NSTEMI, conjunctivitis/keratoconjunctivitis/dry eye, and eczema/urticaria.
  3. **New:** "โรคหรืออาการที่เกิดจากรังสีแตกตัวหรือจากรังสีชนิดก่อไอออน". This covers ARS (haematopoietic, GI, neurovascular), local radiation injury (CRI), and late effects such as leukaemia, brain tumours, and reproductive or fetal effects.
- E68 takes effect the day after publication in the Royal Gazette on 31 ต.ค. 2568, which makes it 1 พ.ย. 2568 (ข้อ 2).
- **D predates E68.** D's "notified under the Act" block (2.1.2) still lists only lead and PM2.5. The radiation item in D sits elsewhere, at 2.1.3.6 (DCIR).

**WHO / IHR.**
- Q §4.1 and Table 2 (PDF pp.17, 22–23) allow chemical and radiological/nuclear hazards on the Q1 list. They name "radiological incidents, or industrial and chemical-related accidents". All of Q's own examples for the list are infectious.
- IHR Annex 2 as amended (R PDF p.50):
  - The "always notifiable" left box lists infectious diseases only: smallpox, wild-type polio, new-subtype human influenza, and SARS.
  - The middle box sends "Any event of potential international public health concern, and those of unknown causes or sources … and those involving other events or diseases" to the 4-criterion algorithm. Chemical and radiation events therefore go through the algorithm. They are not notified automatically.
  - Examples of "serious public health impact" include "Spread of toxic, infectious or otherwise hazardous materials … that has contaminated or has the potential to contaminate a population and/or a large geographical area", and insufficient "antidotes … decontamination equipment" (R PDF p.51; same text in G p.53).
  - Criterion 3 includes "Event caused by an environmental contamination that has the potential to spread across international borders" (G p.54).
- G scope (p.11): notification covers "chemical contamination of products or the environment, release of radio nuclear material, or other toxic release", and does not depend on whether the event is "accidental, natural, or intentional".
- G worked cases (p.20 index) judge three non-infectious events **notifiable**:
  - **Case 3, benzene spill** (pp.24–25): 100 t into a river supplying a downstream country.
  - **Case 13, hazardous toy** (pp.44–46): a chemical in a consumer product.
  - **Case 16, radiopharmaceutical facility I-131 release** (pp.49–50): notifiable on unusual + international spread + trade criteria even though public health impact was "No". G adds that "An accidental release of radioactive iodine is always unusual and unexpected." It also says health authorities must link with the national radiation competent authority.
- W, WHO's "10 chemicals of public health concern": air pollution, arsenic, asbestos, benzene, cadmium, dioxins and dioxin-like substances, inadequate or excess fluoride, highly hazardous pesticides, lead, and mercury.

### 2.2 Proposal (AI, not expert-reviewed; not from any source)

A hazard goes on the Q1 list only if, by itself, it should normally put the event at **High or Very high**. This is the test Q §4.1 implies. Everything else goes through the full algorithm. The ceiling table in 1.1 matters here. With Q1 = No, an event whose exposure has already stopped (Q2 = No) can reach at most **Low**, whatever the death toll. A one-off explosion or gas release is exactly that kind of event, so the list is the main way to rate such events High.

**Tier A: put on the Q1 high-threat list.** Q1 = Yes, then Q5.2 decides between High and Very high.

| # | Hazard / event type | Basis | ADR 0001 category |
|---|---|---|---|
| A1 | Radioactive source lost, stolen or leaked, or any release of radioactive material to the environment or community | D 2.1.3.6 is DCIR at any size (p.27); E68 newly makes radiation disease notifiable (RG p.13); G case 16 says always unusual (p.49) | รังสี |
| A2 | Explosion, fire or chemical release at an industrial site, chemical or hazardous-substance warehouse, or fireworks factory, with community exposure | D 2.1.3.7 is DCIR (p.27); Q §4.1 names "industrial and chemical-related accidents" (p.17) | สารเคมีและวัตถุอันตราย |
| A3 | Chemical or oil spill into a water body used for drinking, food or livelihood | D 2.1.3.8 is DCIR (p.28); G case 3 (pp.24–25) | มลพิษน้ำ / สารเคมี |
| A4 | Acute mass poisoning by a highly toxic industrial gas in a community (e.g. ammonia, chlorine, H₂S) | Same rationale as A2. D 2.1.3.1 sets only an SME threshold for enclosed spaces (p.25) | สารเคมี / มลพิษอากาศ |
| A5 | Any event that the Annex 2 assessment finds notifiable or a potential PHEIC | D section III is DCIR (pp.30–31); Q says IHR runs independently (p.16) | any |

For A2–A4, the DCIR numeric thresholds (radius >500 m, ≥3 deaths or ≥15 affected, evacuation, >1,000 t) should **not** gate entry to this system. ADR 0001 says intake is not gated by M-EBS numbers. A hazard of this type sets Q1 = Yes. If the team judges the event minor, it can answer guiding question C = Yes and run the full algorithm. Q requires the team to record the reason (PDF p.23).

**Tier B: not on the list; run the full algorithm.** These hazards are on statutory or WHO lists, but most single events are not High.

| Hazard | Why not Tier A | Source |
|---|---|---|
| Lead (community) | Notifiable disease, but only at SME level with yearly cluster thresholds. Events are chronic exposures, best handled by Q2–Q4 | D pp.22–23; E68 p.12 |
| PM2.5 episodes | Notifiable disease and SME level. A seasonal, area-wide hazard, so Q4.2 and Q5.1 already capture scale. Listing it would make every haze day High | D pp.24–25; E68 pp.12–13 |
| Other heavy metals (Cd, As, Hg), VOCs, dioxins, benzene, HHPs | SME level (≥10 cases). On WHO's 10 chemicals list | D p.26; W |
| Landfill or waste-pile fire | SME level; a 72-h duration trigger | D p.26 |
| Natural heat / heat stroke | SME level (≥1 death) | D pp.26, 29 |
| Non-infectious chemicals in food | Not covered by D at all. G case 13 shows such products can become IHR-notifiable | G pp.44–46 |
| Pollution after floods or other disasters | Q says assess each event, not the disaster | Q PDF p.20 |
| Mine or mineral dust reaching communities; noise, odour, vibration | No DCIR or SME criteria | – |
| Novel or unknown environmental agent | Q footnote 5 leaves Q1 to the team. Suggested default: Yes when there are deaths. D 2.1.3.5 triggers at ≥1 novel case | Q PDF p.16; D p.27 |

**Open points for the map.**
- Whether DDC or DOED already keeps a formal high-threat list. I found none.
- Whether provinces should hold a separate list, as Q §4.1 allows.
- Whether to sync A1 with the national radiation authority's (OAP) incident classes, as G p.50 recommends linking with the competent authority.

## Gaps

- The E68 recital names an amendment, "(ฉบับที่ 2) พ.ศ. 2565 ลงวันที่ 7 มีนาคม 2565", that I did not retrieve. E68 repeals it, so it has no effect now.
- D's file name says "68", but the document says it took effect on 21 ต.ค. 2567. I found no newer version that includes E68's radiation disease.
- G dates from 2010. I checked its Annex 2 wording against the WHA77.17 text (R) where I quoted both. I did not re-check G's case conclusions against the 2024 amendments.
- QIRA's MS-RRA companion manual was "in press" (Q ref. 8, PDF p.30). I did not review it.
