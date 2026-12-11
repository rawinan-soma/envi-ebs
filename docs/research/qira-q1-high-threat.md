# Research: QIRA ข้อ 1 รายการภัยร้ายแรง และคำถามนำ C สำหรับเหตุการณ์มลพิษ (ทบทวนรอบที่สอง)

ค้นคว้าเมื่อ 2026-12-11

**เอกสารนี้เขียนโดย AI (Claude Fable) ทั้งฉบับ ยังไม่มีผู้เชี่ยวชาญหรือเจ้าของระบบตรวจ**

ป้ายกำกับที่ใช้ทั้งเอกสาร

- **[แหล่ง]** = ยกจากแหล่งพร้อมเลขหน้า
- **[ตีความโดย AI]** = AI ตีความจากแหล่ง ยังไม่ผ่านการตรวจ
- **[ข้อเสนอ AI]** = ข้อเสนอจาก AI ยังไม่ผ่านการตรวจโดยผู้เชี่ยวชาญ

วิธีอ่าน

- เอกสารนี้เป็นการทบทวนอิสระรอบที่สองของ QIRA ข้อ 1 และคำถามนำ C เท่านั้น ข้อ 4.1 และข้อ 5.1 มีผู้ค้นคว้าแยก ไม่อยู่ในเอกสารนี้
- ร่างเดิมที่ถูกทดสอบคือ `docs/research/qira-environmental.md` (branch `research/qira-environmental`) และ `docs/research/qira-pollution-guidance.md` (branch `research/qira-pollution-guidance`) ทั้งสองฉบับเขียนโดย AI และยังไม่ผ่านการตรวจเช่นกัน
- ใช้แหล่งปฐมภูมิ ทุกไฟล์ดาวน์โหลดมาอ่านเอง "PDF p." คือเลขหน้าของไฟล์ PDF ข้อความภาษาอังกฤษในเครื่องหมายคำพูดคัดลอกตรงตัว ข้อความภาษาไทยในเครื่องหมายคำพูดคัดจากภาพหน้าหรือชั้นข้อความของ PDF
- ค้นทั้งภาษาไทยและภาษาอังกฤษ ทางตันบันทึกไว้ท้ายเอกสาร

## แหล่งอ้างอิง

| Key | เอกสาร | URL |
|---|---|---|
| Q | WHO (2026). *User manual for the QIRA algorithm for Member States*. ISBN 978-92-4-011279-7. 58 PDF pp. เลขหน้าพิมพ์ = PDF p. − 11 | https://iris.who.int/server/api/core/bitstreams/7559a5ef-115f-4043-a3ea-3a4b060cc8fc/content |
| D | กรมควบคุมโรค, เงื่อนไขการตรวจสอบข่าวของกรมควบคุมโรค (DCIR/SME) เริ่มใช้ 21 ต.ค. 2567. 31 pp. | https://ddc.moph.go.th/uploads/ckeditor2//files/เกณฑ์การตรวจสอบข่าว_กรมควบคุมโรค_68.pdf |
| D2 | กองโรคจากการประกอบอาชีพและสิ่งแวดล้อม, เงื่อนไขการตรวจสอบข่าวโรคจากการประกอบอาชีพและโรคจากสิ่งแวดล้อม กรมควบคุมโรค (ฉบับวันที่ 7 พฤศจิกายน 2567). 11 pp. **ร่างเดิมไม่ได้ใช้** | https://ddc.moph.go.th/uploads/ckeditor2//files/เงื่อนไขการตรวจสอบข่าวของกรมควบคุมโรค_7%20พ.pdf |
| D3 | กองโรคจากการประกอบอาชีพและสิ่งแวดล้อม, เกณฑ์สำหรับการออกดำเนินงานสอบสวนโรคและภัยสุขภาพ ด้านโรคจากการประกอบอาชีพและโรคจากสิ่งแวดล้อม (ฉบับปรับปรุง 7 พฤศจิกายน 2567). 11 pp. **ร่างเดิมไม่ได้ใช้** | https://ddc.moph.go.th/uploads/ckeditor2//files/เกณฑ์การสอบสวน%20Envocc_7%20พ.ย.67.pdf |
| CS | กองโรคจากการประกอบอาชีพและสิ่งแวดล้อม, รายงานสถานการณ์การเฝ้าระวังภัยด้านสารเคมี ปี 2565 รอบ 6 เดือนแรก. 23 pp. | https://ddc.moph.go.th/uploads/ckeditor2//files/ChemDisasterSituation_2565_1.pdf |
| TH | กรมควบคุมโรค, THIRA 2023. 72 PDF pp. | https://ddc.moph.go.th/uploads/ckeditor2/ddce/files/THIRA%20%202023.pdf |
| R | WHA77.17 (2024), IHR amendments. Annex 2 อยู่ PDF pp. 49–52 | https://apps.who.int/gb/ebwha/pdf_files/WHA77/A77_R17-en.pdf |
| G | WHO (2010). *WHO Guidance for the Use of Annex 2 of the IHR (2005)*. 60 pp. | https://cdn.who.int/media/docs/default-source/documents/emergencies/who-guidance-for-use-of-annex-20b384e1a-1699-4794-a4d0-7c7b806cb31f.pdf |
| W10 | WHO, "10 chemicals of public health concern" (Q อ้างเป็น ref. 15) | https://www.who.int/news-room/photo-story/detail/10-chemicals-of-public-health-concern |
| ST | WHO (2021). *Strategic toolkit for assessing risks (STAR)*. 84 PDF pp. เลขหน้าพิมพ์ = PDF p. − 10 | https://iris.who.int/server/api/core/bitstreams/650a040f-33a4-4ef2-bb57-effd6ce95c91/content |
| C | WHO (2009). *Manual for the public health management of chemical incidents*. 101 PDF pp. | https://iris.who.int/server/api/core/bitstreams/6dfa3c79-55cd-4b57-b938-7903fb028fd3/content |
| I | IAEA (2005). *Categorization of Radioactive Sources*, RS-G-1.9. 70 PDF pp. เลขหน้าพิมพ์ = PDF p. − 14 | https://www-pub.iaea.org/MTCD/publications/PDF/Pub1227_web.pdf |
| N | IAEA/OECD-NEA (2013). *INES User's Manual, 2008 Edition*. 218 PDF pp. เลขหน้าพิมพ์ = PDF p. − 11 | https://www-pub.iaea.org/MTCD/Publications/PDF/INES2013web.pdf |
| G7 | IAEA (2015). *Preparedness and Response for a Nuclear or Radiological Emergency*, GSR Part 7. 136 PDF pp. เลขหน้าพิมพ์ = PDF p. − 30 | https://www-pub.iaea.org/MTCD/Publications/PDF/P_1708_web.pdf |
| SV | Directive 2012/18/EU (Seveso III). OJ L 197, 24.7.2012. 37 pp. PDF p. = เลขหน้า L 197 | https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32012L0018 |
| RMP | US EPA, 40 CFR Part 68 (Chemical Accident Prevention Provisions), CFR ฉบับปี 2024. เป็น XML ไม่มีเลขหน้า อ้างตามมาตรา | https://www.govinfo.gov/content/pkg/CFR-2024-title40-vol17/xml/CFR-2024-title40-vol17-part68.xml |
| AE | US EPA, "About Acute Exposure Guideline Levels (AEGLs)" (หน้าเว็บ) | https://www.epa.gov/aegl/about-acute-exposure-guideline-levels-aegls |
| P | กรมป้องกันและบรรเทาสาธารณภัย, แผนการป้องกันและบรรเทาสาธารณภัยแห่งชาติ พ.ศ. 2564–2570. 259 PDF pp. เลขหน้าพิมพ์ = PDF p. − 11 สำเนาที่ UNDRR เผยแพร่ หาไฟล์ต้นฉบับบน disaster.go.th ไม่พบ | https://www.preventionweb.net/publication/policies-and-plans/thailand-national-disaster-prevention-and-mitigation-plan-2021-2027 |
| O | กฎกระทรวงความมั่นคงปลอดภัยทางรังสี พ.ศ. 2561. ราชกิจจานุเบกษา เล่ม 135 ตอนที่ 79 ก หน้า 17–22 (5 ต.ค. 2561) พร้อมตารางท้าย. 16 PDF pp. | https://www.oap.go.th/wp-content/uploads/2022/12/T_0017.pdf |
| OU | สำนักงานปรมาณูเพื่อสันติ, รายงานสถานการณ์กรณีซีเซียม-137 สูญหาย จ.ปราจีนบุรี Update 6 (20 มี.ค. 2566). 2 pp. | https://oap.go.th/wp-content/uploads/2023/04/Update_6.pdf |
| OL | สำนักงานปรมาณูเพื่อสันติ, สไลด์บรรยาย "แนวทางการจัดทำแผนฉุกเฉินทางรังสี". 17 pp. เป็นสไลด์อบรม ไม่ใช่กฎหรือแผน | https://www.oap.go.th/wp-content/uploads/2023/01/9.4_13-15.pdf |
| DW | กรมโรงงานอุตสาหกรรม (จัดทำโดยผู้รับจ้าง), คู่มือผู้ประกอบการ ระบบรายงานการประเมินความเสี่ยง. 265 PDF pp. ใช้แทนตัวประกาศกระทรวงอุตสาหกรรมซึ่งเปิดไม่ได้ | https://riskreport.diw.go.th/doc/คู่มือผู้ประกอบการ.pdf |
| EC | ECDC (2019). *Operational tool on rapid risk assessment methodology*. 18 pp. | https://www.ecdc.europa.eu/sites/default/files/documents/operational-tool-rapid-risk-assessment-methodolgy-ecdc-2019.pdf |
| SE | WHO SEARO (1 ธ.ค. 2568). "Mitigation of the risk of high threat pathogens (HTPs) in the Region: 2024" (หน้าเว็บ) | https://www.who.int/southeastasia/news/detail/01-12-2025-htps2024 |

---

## สรุปคำตอบ

1. **WHO ไม่ให้ตัวอย่างของ "compelling reasons" สำหรับคำถามนำ C เลย** ตัวอย่างเดียวในคู่มือ (ไข้เลือดออก) ตอบ C ว่า "NA" WHO บอกเพียงว่าการตัดสินใจนี้อิง "expert opinion and the prevailing situation" และต้องบันทึกเหตุผล (ส่วนที่ 1) **[แหล่ง]**
2. **ไม่พบรายการภัยร้ายแรงของ WHO, ECDC หรือประเทศใดที่เผยแพร่และมีภัยเคมีหรือรังสี** รายการตัวอย่างของ WHO มีแต่โรคติดเชื้อ งาน high-threat pathogens ของ WHO SEARO ครอบคลุมเฉพาะเชื้อโรค และ THIRA 2023 ของกรมควบคุมโรคไม่มีภัยเทคโนโลยีใน 8 ภัยอันดับต้น (ส่วนที่ 1.8) **[แหล่ง]**
3. **ร่างเดิมพลาดเอกสารไทย 2 ฉบับ (D2, D3)** ซึ่งกองโรคจากการประกอบอาชีพและสิ่งแวดล้อมกำหนดเกณฑ์ขนาดของเหตุประเภทเดียวกันไว้ 3 ชั้นตามระดับหน่วยงาน และมีชั้น "ไม่เข้า DCIR" สำหรับเหตุขนาดเล็กอยู่แล้ว (ส่วนที่ 3.1) **[แหล่ง]**
4. **ข้อยกเว้น 1.C ทั้งสามข้อของร่างเดิมไม่มีแหล่งรองรับเพียงพอ** ข้อ (ก) ขัดกับเกณฑ์กรมควบคุมโรคและตรวจไม่ได้ขณะที่ต้นกำเนิดรังสียังหายอยู่ ข้อ (ข) ใช้ "ไม่มีหลักฐาน" เป็นหลักฐาน ข้อ (ค) ใช้คำว่า "ปริมาณน้อย" ที่ไม่มีนิยามและผลตรวจครั้งเดียว (ส่วนที่ 2) **[ตีความโดย AI]**
5. **ข้อเสนอใหม่: ย้ายเกณฑ์ขนาดจากข้อ C ไปไว้ในตัวรายการ (ข้อ B)** รายการเป็น "ประเภทเหตุ + เงื่อนไขขนาดอย่างน้อย 1 ข้อ" โดยใช้ตัวเลขของ D2/D3 เหตุขนาดเล็กจึงไม่อยู่ในรายการตั้งแต่ต้น ข้อ C เหลือไว้เป็นทาง**ลดระดับเมื่อประเมินซ้ำ** และต้องมีหลักฐานยืนยันจากหน่วยงานผู้มีอำนาจ (ส่วนที่ 5) **[ข้อเสนอ AI]**
6. **ผล 5 กรณี** (ส่วนที่ 6): โกดังไฟไหม้ไม่มีผู้บาดเจ็บ = ต่ำมากถึงต่ำ, โรงงานระเบิดตาย 5 ราย = สูงมากแล้วลดเป็นสูง, ต้นกำเนิดรังสีถ่ายภาพอุตสาหกรรมสูญหาย = สูงมาก, ดีเซล 300 ลิตรลงแม่น้ำ = ต่ำ (ร่างเดิมได้ "สูง"), แอมโมเนียรั่วมีผู้ป่วย 40 ราย = สูงถึงสูงมาก **[ข้อเสนอ AI]**

---

## ส่วนที่ 1 ข้อความของ WHO

### 1.1 คำถามข้อ 1 และการเดินทาง

กล่องคำถามใน Fig. 2 (Q PDF p.21) **[แหล่ง]**

> "1. Does the signal or event involve a hazard predefined as a high threat in your geographical area? (Refer to the predefined list of high threat hazards in your Member State or geographical area. If there is no list, choose unknown.)"

Table 2 (Q PDF p.22) **[แหล่ง]**

> "Question 1. Does the signal or event involve a hazard predefined as a high threat in your geographical area?
>
> This domain assesses whether the event is caused by a high-threat hazard, which may be infectious, chemical or radiological/nuclear. If the signal or event involves a hazard predefined as a high threat by the Member State, then the algorithm bypasses some domains and jumps directly to the assessment of capacities (Domain 5).
>
> Answer yes if:
> • answers to questions A and B are both yes
> and
> • the answer to question C is no.
>
> If the answer to question 1 is yes, the algorithm leads the team directly to the Capacity domain, skipping the domains Exposure, Severity and Potential spread and scale.
>
> Answer no/unknown if
> • the answer to question A or B is no
> or
> • the answers to questions A and B are both yes AND the answer to question C is yes.
>
> If the answer to question 1 is no, the team must work through all domains to assess the risk of the event."

### 1.2 คำถามนำ A (Q PDF p.23) **[แหล่ง]**

> "A. Is there a predefined list of high-threat hazards in your geographical area?
>
> Member States should develop a list of hazards considered to be high threats in their context. The list can be similar to or different from those defined at the national or subnational level. Guidance on how to develop the list has been included in section 4.1 of this manual, Defining high-threat hazards.
>
> In devising a list of high-threat hazards for the Member State or subnational level, some of the infectious agents listed below can be considered, although the list should be adapted to the local context. Note that the diseases in bold require notification to WHO in all circumstances under IHR (2005) (2), taking into account Resolution WHA77.17.
> • Smallpox;
> • Poliomyelitis;
> • Human influenza caused by a new influenza virus subtype;
> • Severe acute respiratory syndrome (known as SARS);
> • Severe acute pneumonia from an unknown cause;
> • A high-threat viral haemorrhagic fever, such as Ebola virus disease, Marburg virus disease or Lassa fever;
> • Middle East respiratory syndrome (known as MERS)."

### 1.3 คำถามนำ B (Q PDF p.23) **[แหล่ง]**

> "B. Does the signal or event involve a hazard that is on the predefined list?
>
> Answer yes if the event involves a hazard (i.e. infectious, chemical or radiological/nuclear) predefined as a high threat in your geographical area.
>
> Answer no if the hazard is not included in the predefined list of high-threat hazards for the geographical area or if the hazard is unknown."

### 1.4 คำถามนำ C (Q PDF pp.23–24) **[แหล่ง]**

> "C. If the implicated hazard is on the predefined list of high-threat hazards, does the risk assessment team still prefer to assess the event in all subsequent domains (i.e. by answering all subsequent questions)?
>
> This guiding question allows the risk assessment team to define the most appropriate pathway for the assessment, based on expert opinion and the prevailing situation.
>
> In certain situations, the team may decide to carry out a detailed assessment of an event caused by a hazard that is already on the predefined list of high-threat hazards. In such situations, they can elect to answer yes to question C and continue with the assessment through all domains (i.e. through Exposure, Severity, Potential spread and scale, and Capacity).
>
> Caution: This decision is critical to the assessment and should be justified with compelling reasons. These reasons should also be clearly stipulated in the Results Recording Form for awareness.
>
> Answer yes if the team would like to assess the event in subsequent domains.
>
> Answer no if the team would like to skip to the last domain (Capacity)."

### 1.5 เชิงอรรถ 4 และ 5 (Fig. 2 notes, Q PDF p.21; ข้อความเดียวกันใน §3.5, Q PDF p.16) **[แหล่ง]**

> "4. If the hazard has not been predefined as a high threat in the geographical area assessed in the High-threat hazard domain or if there is no list of high-threat hazards for the area, consider other domains in the logical flow of the algorithm by following the pathway associated with answering no or unknown.
>
> 5. If the hazard is novel or unknown, the risk assessment team should decide whether to follow the pathway associated with answering yes or no for the High-threat hazard domain."

### 1.6 §4.1 Defining high-threat hazards (Q PDF p.17) **[แหล่ง]**

ยัติภังค์ที่หายจากการตัดบรรทัดใน PDF ถูกเติมคืน

> "Based on local experience, teams using the QIRA algorithm at the national or subnational level should develop a list of hazards considered to be high threats within their context. This list, developed for routine use with QIRA, can include hazards that commonly lead to activation of the predefined immediate actions listed by the Member State or subnational entity under the high or very high-risk level.
>
> This list of high-threat hazards will guide how the first domain of the algorithm (i.e. the high-threat domain) is addressed. If the hazard is considered a high threat, the high or very high risk level will be designated after answering a question about capacities for prevention and control. If the hazard is not considered a high threat or if there is no list of high-threat hazards affecting the Member State or locality, the algorithm prompts users to assess all other domains to evaluate risks.
>
> The list of high-threat hazards may differ between a Member State and its subnational areas. The list may include infectious and noninfectious agents (e.g. radiological incidents, or industrial and chemical-related accidents). To formulate their list, teams might refer to Annex 2 of the IHR (2005) (2), including its amendments, such as the amendment adopted by the Seventy-seventh World Health Assembly in resolution WHA77.17 (2024) (14), and other resources, such as WHO's list of chemicals of public health concern (15), among others. Hazards identified by applying of [sic] the STAR (9) process could also potentially contribute to defining high-threat hazards within Member States."

### 1.7 สิ่งที่ WHO ให้และไม่ให้เกี่ยวกับข้อ C

- **ไม่มีตัวอย่างของ compelling reason** ทั้งในตารางคำถามนำ ในเชิงอรรถ และในภาคผนวก **[แหล่ง]** (ค้นคำว่า "compelling" ทั้งเล่ม พบครั้งเดียวที่ Q PDF p.23)
- ตัวอย่างเดียวของคู่มือคือไข้เลือดออก ซึ่งตอบ A ใช่, B ไม่ใช่, C "NA" พร้อมเหตุผล "The hazard is not on the predefined list and hence question 1.C is not applicable for this event." (Q PDF p.38) **[แหล่ง]**
- ตัวอย่างเดียวกันกล่าวถึงรายการภัยร้ายแรงว่ามี "more than 10 high-threat hazards" แต่ไม่แสดงรายการ (Q PDF p.38) **[แหล่ง]**
- สิ่งเดียวที่ WHO บอกเกี่ยวกับฐานของข้อ C คือ "based on expert opinion and the prevailing situation" (Q PDF p.23) **[แหล่ง]** จึงอ่านได้ว่าเหตุผลของข้อ C ควรมีสองส่วน คือความเห็นของผู้เชี่ยวชาญ และข้อเท็จจริงของสถานการณ์ขณะนั้น **[ตีความโดย AI]**
- WHO ใช้คำว่า "In certain situations" และ "Caution" ข้อ C จึงเป็นทางยกเว้น ไม่ใช่ทางปกติ **[ตีความโดย AI]**
- แบบบันทึกผลมีช่อง "Version" และ "Rationale" (Q PDF p.32) และ §4.5 ให้ประเมินซ้ำเมื่อสถานการณ์เปลี่ยน (Q PDF p.19) **[แหล่ง]**
- เมื่อข้อ 1 เป็น "ใช่" ผลต่ำสุดที่ได้คือ "สูง" ทุกครั้งที่ประเมินซ้ำ เพราะทางเดินไปข้อ 5.2 กลุ่มบนสุดเสมอ (Fig. 2, Q PDF p.21) ทางเดียวที่เหตุในรายการจะได้ผลต่ำกว่า "สูง" คือตอบ C ว่า "ใช่" **[ตีความโดย AI]** ข้อนี้ร่างเดิมไม่ได้กล่าวถึง และเป็นเหตุผลหลักที่ข้อ C ควรออกแบบเป็นทางลดระดับเมื่อประเมินซ้ำ (ส่วนที่ 5.2)

### 1.8 รายการภัยร้ายแรงอื่นที่มีภัยเคมีหรือรังสี

- **ไม่พบ**รายการภัยร้ายแรงสำหรับ QIRA ที่ประเทศใดเผยแพร่ ค้นด้วยคำว่า QIRA, "Quick and Immediate Risk Assessment", "high-threat hazards" คู่กับ chemical, radiological, country adaptation **[แหล่ง: ทางตัน ดูท้ายเอกสาร]**
- EC ซึ่ง Q อ้างอิงไว้ ไม่มีรายการภัยร้ายแรง คำว่า toxicological และ radiological ปรากฏครั้งเดียวในนิยามคำศัพท์ และไม่มีคำว่า chemical ทั้งเล่ม (EC PDF p.5) **[แหล่ง]**
- SE นิยาม high-threat pathogens ว่าเป็น "infectious agents" เท่านั้น ไม่มีภัยเคมีหรือรังสี **[แหล่ง]**
- ST ซึ่ง Q §4.1 ชี้ให้ใช้ มีตารางจำแนกภัยของ WHO กลุ่ม Technological ระบุเป็น**ประเภทของเหตุ** ได้แก่ Industrial hazard (มีรายการย่อย เช่น chemical spill, gas leak, radiation [radiological, nuclear]), Transportation, Explosions, Fire, Air pollution (haze), Hazardous materials in air, soil, water (biological, chemical, radiological) และ Food contamination (ST Annex 2 "WHO classification of hazards", PDF p.58; สรุปจากตาราง ไม่ใช่คำพูดตรงตัว) **[แหล่ง]** ตารางนี้เป็นอนุกรมวิธาน ไม่ได้บอกว่าภัยใดเป็น high threat **[ตีความโดย AI]**
- TH คือการประเมินแบบ STAR ของกรมควบคุมโรค ตารางภัยอันดับต้นมี 8 รายการ: Disease X, อีโบลา, เมอร์ส, SARS, แอนแทรกซ์, น้ำท่วม วาตภัย ดินโคลนถล่ม, สึนามิ และ PM2.5 แถว "3. Technological" เป็น "-" (TH PDF pp.5–6) **[แหล่ง]** ถ้าใช้ TH เป็นฐานของรายการตามที่ Q §4.1 แนะ ผลจะกลับกับร่างเดิม คือ PM2.5 เข้ารายการและอุบัติภัยสารเคมีไม่เข้า **[ตีความโดย AI]** เหตุที่ไม่เสนอให้ทำเช่นนั้นอยู่ในส่วนที่ 3.4

---

## ส่วนที่ 2 การทดสอบร่างเดิม

| # | ข้ออ้างของร่างเดิม | ผลการทดสอบ |
|---|---|---|
| 1 | เมื่อข้อ 1 เป็น "ไม่ใช่" และการสัมผัสหยุดแล้ว (ข้อ 2 "ไม่ใช่") ผลสูงสุดคือ "ต่ำ" | **ถูก** และเป็นการออกแบบของ WHO ไม่ใช่ข้อบกพร่อง: "If exposure is no longer likely, the size of the already affected population is assessed." (Q PDF p.26) และ QIRA วัด "the likelihood of the signal or event worsening and the impact" (Q PDF p.15) **[แหล่ง]** QIRA จึงมองไปข้างหน้า รายการข้อ 1 คือกลไกที่ WHO ให้ไว้สำหรับภัยที่แค่เกิดขึ้นก็ต้องใช้ action ระดับสูง **[ตีความโดย AI]** |
| 2 | เกณฑ์ตัวเลข DCIR ใช้เป็นเงื่อนไขเข้ารายการไม่ได้ เพราะ ADR 0001 | **ไม่ถูก** ADR 0001 เขียนว่า "ไม่ใช้เกณฑ์ตัวเลขแบบ M-EBS เป็นเงื่อนไขรับเรื่อง แต่ใช้การคัดกรองและ QIRA ตัดสินแทน" ข้อห้ามอยู่ที่ขั้นรับเรื่อง การใช้ตัวเลขภายในคำถาม QIRA ไม่ขัด ADR **[ตีความโดย AI]** |
| 3 | รายการควรเป็นประเภทเหตุล้วน เหตุขนาดเล็กให้ออกทางข้อ C | **ไม่สอดคล้องกับ WHO สองจุด** (ก) §4.1 ให้ใส่ภัยที่ "commonly lead to activation" ของ action ระดับสูง (Q PDF p.17) แต่ CS รายงานเหตุสารเคมี 43 ครั้งใน 6 เดือน มีผู้ได้รับผลกระทบรวม 57 ราย เสียชีวิต 1 ราย (CS PDF p.3) **[แหล่ง]** เหตุส่วนใหญ่จึงมีผู้ได้รับผลกระทบน้อยหรือไม่มี และ D จัดเป็น DCIR เฉพาะเมื่อเข้า 2 ใน 3 เงื่อนไข (D p.27) ประเภทเหตุล้วนจึงไม่ผ่านเกณฑ์ "commonly" (ข) ข้อ C จะกลายเป็นทางปกติของเหตุส่วนใหญ่ ทั้งที่ WHO เขียนไว้เป็นข้อยกเว้นพร้อมคำเตือน **[ตีความโดย AI]** |
| 4 | ข้อยกเว้น (ก): หน่วยงานกำกับยืนยันว่าต้นกำเนิดรังสีเป็นประเภท 4–5 และยังไม่แตกรั่ว | **รองรับบางส่วน และมีจุดขัดกัน 4 จุด** (1) D, D2, D3 จัดวัสดุกัมมันตรังสีสูญหายหรือรั่วไหลเป็นเหตุสำคัญสูงทุกกรณี "อาจมีหรือไม่มี ผลกระทบ" ทั้งสามระดับหน่วยงาน (D p.27; D2 p.1; D3 p.1) **[แหล่ง]** (2) หน่วยงานกำกับยืนยันประเภทได้จากทะเบียนใบอนุญาต แต่ขณะที่ต้นกำเนิดยังหายอยู่ ไม่มีใครยืนยันได้ว่า "ยังไม่แตกรั่ว" กรณีซีเซียม-137 ปราจีนบุรี ขณะที่ต้นกำเนิด "ยังค้นหาไม่พบ" ปส. ตรวจพบซีเซียม-137 ปนเปื้อนในฝุ่นโลหะของโรงหลอมแห่งหนึ่ง และอธิบายว่าเกิดจากวัสดุกัมมันตรังสีซีเซียม-137 ปะปนในเศษโลหะแล้วเข้ากระบวนการหลอม (OU pp.1–2) **[แหล่ง]** OU ไม่ได้ระบุว่าเป็นชิ้นเดียวกับที่หาย แต่กรณีนี้แสดงว่าต้นกำเนิดที่หลุดจากการควบคุมถูกทำลายสภาพได้ก่อนมีใครรู้ **[ตีความโดย AI]** (3) I เองเตือนว่าประเภท 4–5 "could give rise to detrimental consequences if misused" (I PDF p.24 ซึ่งร่างเดิมยกไว้เองแล้ว) และคำบรรยายความเสี่ยงระบุว่า "Possible delayed health effects are not taken into account in this statement" (I PDF p.47) **[แหล่ง]** (4) เหตุแบบนี้เกิดน้อย จึงไม่มีปัญหาภาระงานที่ต้องแก้ด้วยข้อยกเว้น **[ตีความโดย AI]** |
| 5 | ข้อยกเว้น (ข): ไม่มีผู้เสียชีวิต ไม่มีการอพยพ และ**ไม่มีหลักฐาน**ว่ามลพิษออกนอกสถานประกอบกิจการ | **ไม่มีแหล่งรองรับ** ขณะคัดกรองมักยังไม่มีการตรวจวัด เงื่อนไข "ไม่มีหลักฐาน" จึงเป็นจริงเกือบทุกครั้ง และขัดกับกติกาของร่างเดิมเองที่ว่าไม่มีข้อมูลให้ตอบ "ไม่ทราบ" C เตือนว่า "Often the initial assessment of the chemical released and the quantity released prove to be wrong" (C PDF p.70) **[แหล่ง]** กรอบอุบัติภัยร้ายแรงทุกฉบับนิยามผลกระทบนอกสถานที่ด้วย**สิ่งที่พบ** ไม่ใช่สิ่งที่ไม่พบ (ส่วนที่ 3.3) **[ตีความโดย AI]** |
| 6 | ข้อยกเว้น (ค): รั่วลงน้ำ "ปริมาณน้อย" และผลตรวจที่จุดสูบน้ำดิบไม่เกินเกณฑ์น้ำดื่ม | **ไม่มีแหล่งรองรับ** คำว่า "ปริมาณน้อย" ไม่มีนิยาม ผลตรวจครั้งเดียวก่อนมวลน้ำปนเปื้อนมาถึงจุดสูบไม่ได้บอกอะไร และผลตรวจไม่มีขณะคัดกรอง ขณะที่ D และ D2 แบ่งขนาดการรั่วไหลไว้แล้วด้วยปริมาณและการมีผู้ได้รับผลกระทบ (D p.28; D2 p.2) **[ตีความโดย AI]** |
| 7 | A2 เพิ่ม "ระหว่างการขนส่ง" | **มีข้อมูลสนับสนุน** อุบัติเหตุขนส่งเป็นสาเหตุอันดับสองของเหตุสารเคมี 8 จาก 43 ครั้ง (CS PDF p.3) **[แหล่ง]** D ครอบคลุมเฉพาะสถานประกอบกิจการ การเพิ่มนี้ยังเป็น **[ข้อเสนอ AI]** |
| 8 | A3 สารเคมีหรือน้ำมันรั่วลงแหล่งน้ำ อยู่ในรายการทุกขนาด | **ให้ผลสูงเกิน** สำหรับการรั่วขนาดเล็ก (ส่วนที่ 6 กรณีที่ 4) และไม่จำเป็นต่อการแก้ปัญหาโครงสร้าง เพราะสารยังอยู่ในน้ำ ข้อ 2 จึงไม่เป็น "ไม่ใช่" และทางเดินเต็มทำงานได้ **[ตีความโดย AI]** |
| 9 | A5 เหตุที่เข้าข่ายแจ้งตาม IHR Annex 2 | **ใช้ได้แต่แทบไม่มีผลขณะคัดกรอง** การประเมิน Annex 2 เป็นการประเมินอีกชุดหนึ่งที่มักยังไม่มีผลตอนประเมิน QIRA ครั้งแรก และ Q ระบุว่าการแจ้ง IHR "not conditional on the results of the QIRA algorithm" (Q PDF p.16) **[ตีความโดย AI]** |
| 10 | Tier B (ตะกั่ว, PM2.5, โลหะหนัก, ไฟบ่อขยะ, ความร้อน, สารเคมีในอาหาร) ไปทางเดินเต็ม | **คงเดิม** ดูส่วนที่ 3.4 |

---

## ส่วนที่ 3 กรอบที่ใช้กำหนดรายการได้

คอลัมน์ "ข้อสรุป" ในตารางสรุป 3.6 เป็น **[ตีความโดย AI]** ทั้งคอลัมน์

### 3.1 เกณฑ์ของกรมควบคุมโรค (D, D2, D3)

**วัสดุกัมมันตรังสี** ทั้งสามเอกสารและทั้งสามระดับหน่วยงานใช้ข้อความเดียวกัน: "เหตุการณ์วัสดุกัมมันตรังสีสูญหายหรือมีการรั่วไหล อาจมีหรือไม่มี ผลกระทบต่อผู้ปฏิบัติงาน/ประชาชน/ สิ่งแวดล้อม" (D p.27; D2 p.1; D3 p.1) **[แหล่ง]** ไม่มีชั้นขนาดเล็ก

**ระเบิด ไฟไหม้ หรือสารเคมีรั่วไหลในสถานประกอบกิจการ** D2 กำหนดเกณฑ์ชั้น DCIR ต่างกันตามระดับหน่วยงาน (D2 p.1 อ่านจากภาพหน้า) **[แหล่ง]**

| ระดับ | วิธีนับ | รัศมี | เสียชีวิต หรือ ผู้ได้รับผลกระทบ/บาดเจ็บ | อพยพ |
|---|---|---|---|---|
| สสจ. / สถานพยาบาล | "โดยเข้าได้กับเกณฑ์ดังนี้" (ไม่มีคำว่า 2 ใน 3) | มากกว่า 500 เมตร | ตั้งแต่ 1 ราย หรือ ตั้งแต่ 5 ราย | ไม่มีข้อนี้ |
| สคร. / สปคม. | "โดยเข้าได้ 2 ใน 3 ข้อดังนี้" | มากกว่า 500 เมตร | ตั้งแต่ 2 ราย หรือ ตั้งแต่ 10 ราย | ประกาศอพยพ/ตั้งศูนย์อพยพ |
| กรมควบคุมโรค (ส่วนกลาง) | "โดยเข้าได้ 2 ใน 3 ข้อดังนี้" | มากกว่า 500 เมตร | ตั้งแต่ 3 ราย หรือ ตั้งแต่ 15 ราย | ประกาศอพยพ/ตั้งศูนย์อพยพ |

- แถวส่วนกลางตรงกับ D p.27 **[แหล่ง]**
- D3 ใช้ตัวเลขชุดเดียวกันเป็น "เกณฑ์สอบสวนโรคเหตุการณ์ที่มีความสำคัญสูง" และเพิ่มหมายเหตุว่าถ้าไม่เข้าเกณฑ์ สคร. แต่เป็นสารเคมีอันตรายตามประกาศกรมสวัสดิการและคุ้มครองแรงงาน และเข้าเกณฑ์ สสจ. ให้ สคร. ร่วมสอบสวน (D3 p.1) **[แหล่ง]**
- D2 มีชั้น "ไม่เข้า DCIR" สำหรับเหตุประเภทเดียวกัน (ลำดับ 27): รัศมี**น้อยกว่า** 500 เมตร และผู้ได้รับผลกระทบตั้งแต่ 3 ราย (สสจ.), 5 ราย (สคร.) หรือ 10 ราย (ส่วนกลาง) โดยสองระดับหลังนับ 2 ใน 3 ร่วมกับการอพยพ (D2 p.10) **[แหล่ง]**
- อ่านทั้งสามเอกสารแล้วไม่พบนิยามของ "พื้นที่ได้รับผลกระทบ" และไม่พบการอ้างที่มาของตัวเลข 500 เมตรหรือจำนวนราย **[ตีความโดย AI]**
- แถว สสจ. อ่านได้สองแบบ คือเข้าข้อใดข้อหนึ่ง หรือต้องเข้าทั้งสองข้อ เอกสารไม่ระบุ **[ตีความโดย AI]**

**สารเคมีหรือน้ำมันรั่วไหล** สองเอกสารไม่ตรงกัน **[แหล่ง]**

| เอกสาร | ข้อความ |
|---|---|
| D p.28 (21 ต.ค. 2567) | "สารเคมีหรือน้ำมันรั่วไหลลงสู่แหล่งน้ำ ซึ่งมีการรั่วไหล มากกว่า 1,000 ตัน และมีผู้ได้รับผลกระทบอย่างกว้างขวาง" |
| D2 p.2 (7 พ.ย. 2567) สสจ. | "รั่วไหลลงสู่สิ่งแวดล้อม ซึ่งมีการรั่วไหล ไม่เกิน 10 ตัน (ไม่เกิน 9,072 ลิตร) และไม่มีผู้ได้รับผลกระทบ" |
| D2 p.2 สคร. | "ตั้งแต่ 10 - 500 ตัน (ประมาณ 9,072-453,600 ลิตร) และมีผู้ได้รับผลกระทบ" |
| D2 p.2 ส่วนกลาง | "มากกว่า 500 ตัน (มากกว่า 453,600 ลิตร) และมีผู้ได้รับผลกระทบ" |

- D2 ใหม่กว่า D 17 วัน แต่เป็นเอกสารของกอง D เป็นเอกสารของกรม ต้องให้เจ้าของเกณฑ์ชี้ว่าใช้ฉบับใด **[ตีความโดย AI]**
- ชั้นของ D2 ดูเป็นการแบ่งว่าระดับใดรับผิดชอบเหตุขนาดใด มากกว่าเป็นเกณฑ์ความสำคัญ และมีช่องว่าง เช่น รั่วไม่เกิน 10 ตันแต่มีผู้ได้รับผลกระทบ **[ตีความโดย AI]**

**ความเชื่อมโยงกับ WHO** §4.1 ให้ใส่ภัยที่มักนำไปสู่ action ระดับสูง และตัวอย่าง action ของ WHO คือ "informing top management in the health structure" และ "deploying rapid response teams to the affected area" (Q PDF p.15) **[แหล่ง]** DCIR คือเกณฑ์แจ้งผู้บริหารภายใน 30 นาที (D p.1) และ D3 คือเกณฑ์ออกสอบสวนโรค **[แหล่ง]** D, D2 และ D3 จึงเป็นเอกสารไทยที่ใกล้กับนิยามรายการของ WHO ที่สุด **[ตีความโดย AI]**

**ข้อมูลขณะคัดกรอง** จำนวนผู้เสียชีวิต ผู้บาดเจ็บ และการประกาศอพยพ มักรู้ภายในไม่กี่ชั่วโมงจากข่าว โรงพยาบาล หรือ ปภ. รัศมีรู้ยากที่สุดเพราะไม่มีนิยาม **[ตีความโดย AI]**

### 3.2 รังสี (I, N, G7, O, OL)

- **I ประเภทต้นกำเนิดรังสี** แบ่ง 5 ประเภทตามอัตราส่วน A/D ประเภท 1–3 คือ dangerous source คำบรรยาย: ประเภท 3 "Dangerous to the person", ประเภท 4 "Unlikely to be dangerous to the person", ประเภท 5 "Most unlikely to be dangerous to the person" (I PDF pp.46–47, Table 3) **[แหล่ง]** เป็นการจัดตาม**ศักยภาพของต้นกำเนิด** ไม่ใช่ตามผลของเหตุ **[ตีความโดย AI]**
- I จัด "Industrial gamma radiography sources" เป็น**ประเภท 2** และอธิบายว่าต้นกำเนิดบางชนิดที่กัมมันตภาพเข้าประเภท 3 ถูกยกเป็นประเภท 2 "in recognition of the relatively large number of accidental radiation exposures that have occurred with industrial radiography sources" (I PDF p.20 Table 1; p.54 para I-13) **[แหล่ง]**
- **O กฎหมายไทย** ใช้ 5 ประเภทเดียวกัน ตารางที่ 1 จัด "อุปกรณ์ถ่ายภาพด้วยรังสีแกมมาทางอุตสาหกรรม" เป็นประเภทที่ 2 และ "อุปกรณ์วัดระดับ (level gauges)" เป็นประเภทที่ 3 (O PDF p.6) ข้อ 7 กำหนดระดับการรักษาความมั่นคงปลอดภัยตามประเภท โดยประเภท 4 และ 5 ใช้ขั้นต่ำ (O PDF p.4) ข้อ 12 ให้ผู้รับใบอนุญาตรายงานเหตุความมั่นคงปลอดภัยต่อเลขาธิการโดยไม่ชักช้า (O PDF p.5) **[แหล่ง]** สำนักงานปรมาณูเพื่อสันติ (ปส.) จึงรู้ประเภทของต้นกำเนิดที่มีใบอนุญาตทุกชิ้น **[ตีความโดย AI]**
- **N ระดับ INES** Table 6 ให้คะแนนต้นกำเนิดที่ "Lost or stolen ... not yet recovered" เป็นระดับ 1 (ประเภท 4), ระดับ 2 (ประเภท 3 หรือ 2), ระดับ 3 (ประเภท 1) และให้ระดับ 1 ทุกประเภทเมื่อ "subsequently recovered intact within an area under control" (N PDF p.60) ประเภท 5 "generally rated at Below Scale/Level 0" (N PDF p.57) **[แหล่ง]**
- **INES ห้ามใช้เป็นฐานของการตอบโต้** "The INES is not to be used as a basis for emergency response actions." และการให้คะแนน INES ต้องไม่ทำให้การจัดชั้นหรือการตอบโต้ช้าลง (G7 PDF p.53, para 5.16 และเชิงอรรถ 19) **[แหล่ง]** เกณฑ์ "INES ไม่เกิน 1" จึงใช้กำหนดข้อ C ไม่ได้ **[ตีความโดย AI]**
- **G7 หมวดการเตรียมพร้อม** หมวด IV ครอบคลุม "transport of nuclear or radioactive material and other authorized activities involving mobile dangerous sources such as industrial radiography sources" และ "theft of a dangerous source" และ "applies for all States and jurisdictions" (G7 PDF p.43, Table 1) **[แหล่ง]** หมวด IV มีชั้นฉุกเฉินชั้นเดียวคือ "Other nuclear or radiological emergency" เชิงอรรถ 18 ระบุว่า "A graded approach may need to be taken when postulating emergencies and expected consequences within this class in order to determine the level of emergency response warranted." และ para 5.15 ให้ทบทวนชั้นที่ประกาศเมื่อมีข้อมูลใหม่ (G7 PDF p.53) **[แหล่ง]** G7 จึงยอมให้ระดับการตอบโต้ต่างกันภายในชั้นนี้ แต่ไม่ได้กำหนดชั้นย่อยหรือเกณฑ์ของ "เหตุเล็ก" ให้ **[ตีความโดย AI]**
- G7 นิยามชั้น "Facility emergency" ของสถานประกอบการหมวด I–III ว่า "Emergencies in this class do not present an off-site hazard." (G7 PDF pp.52–53) **[แหล่ง]** เป็นนิยาม "กระทบเฉพาะในสถานที่" ที่ผู้ประกอบการเป็นผู้ประกาศ ใช้ได้กับสถานประกอบการทางนิวเคลียร์และรังสีขนาดใหญ่เท่านั้น **[ตีความโดย AI]**
- **OL** สไลด์อบรมของ ปส. ยกตัวอย่างระดับของภาวะฉุกเฉินทางรังสี 4 ระดับตามขอบเขตพื้นที่: ระดับ 1 อยู่ในห้องทดลองหรือห้องปฏิบัติการ, ระดับ 2 ขยายไปทั่วบริเวณ, ระดับ 3 มีผลกระทบต่อสถานที่ข้างเคียง, ระดับ 4 มีผลกระทบต่อประเทศข้างเคียง (OL PDF p.3) **[แหล่ง]** เป็นตัวอย่างในสไลด์ ไม่ใช่กฎ หาแผนฉุกเฉินทางนิวเคลียร์และรังสีระดับชาติไม่พบ จึงไม่ใช้
- **G กรณีที่ 16** โรงงานเภสัชรังสีปล่อยไอโอดีนกัมมันตรังสี WHO ตอบว่าผลกระทบทางสาธารณสุข "No" เพราะ "Level of radioactive iodine release is below the level deemed hazardous to human health" ตามที่หน่วยงานรังสีของประเทศยืนยัน แต่ยังต้องแจ้ง IHR เพราะ "An accidental release of radioactive iodine is always unusual and unexpected." (G p.49) **[แหล่ง]** เป็นตัวอย่างของ WHO เองที่ใช้**การยืนยันจากหน่วยงานผู้มีอำนาจว่าการสัมผัสต่ำกว่าระดับอ้างอิง**เป็นฐานของการตัดสินว่าผลกระทบไม่ร้ายแรง **[ตีความโดย AI]**

### 3.3 กรอบอุบัติภัยสารเคมีร้ายแรง (SV, RMP, AE, C)

- **SV ชั้นของสถานประกอบการ** lower-tier และ upper-tier กำหนดจาก**ปริมาณสารที่มีอยู่** เช่น แอมโมเนีย 50 และ 200 ตัน, คลอรีน 10 และ 25 ตัน, ผลิตภัณฑ์ปิโตรเลียม 2,500 และ 25,000 ตัน (SV Annex I, pp.21–22) ไม่ครอบคลุมการขนส่งและรังสี (SV Art. 2(2), p.5) **[แหล่ง]** เป็นเครื่องมือวางแผนรายสถานประกอบการ ไม่ใช่เกณฑ์จัดระดับเหตุ **[ตีความโดย AI]**
- **SV นิยาม major accident** "an occurrence such as a major emission, fire, or explosion resulting from uncontrolled developments in the course of the operation of any establishment covered by this Directive, and leading to serious danger to human health or the environment, immediate or delayed, inside or outside the establishment, and involving one or more dangerous substances" (SV Art. 3(13), p.6) **[แหล่ง]**
- **SV Annex VI เกณฑ์แจ้งอุบัติภัยร้ายแรง** ใช้แบบ**เข้าข้อใดข้อหนึ่ง**: "Any major accident covered by paragraph 1 or having at least one of the consequences described in paragraphs 2, 3, 4 and 5 must be notified" โดยข้อ 1 คือสารเกี่ยวข้องอย่างน้อย 5% ของปริมาณชั้น upper-tier และข้อ 2 ได้แก่ "(a) a death; (b) six persons injured within the establishment and hospitalised for at least 24 hours; (c) one person outside the establishment hospitalised for at least 24 hours; ... (e) the evacuation or confinement of persons for more than 2 hours (persons × hours): the value is at least 500" (SV p.32) **[แหล่ง]**
- จาก SV Annex VI ได้ข้อสังเกตสามข้อ: เกณฑ์สากลนับแบบ 1 ใน n, ผู้ป่วยนอกสถานประกอบการ 1 รายมีน้ำหนักเท่าผู้ป่วยในสถานประกอบการ 6 ราย และผู้เสียชีวิต 1 รายก็ถือว่าร้ายแรง เกณฑ์ DCIR ส่วนกลาง (2 ใน 3, เสียชีวิต 3 ราย) จึงสูงกว่าเกณฑ์สากลมาก **[ตีความโดย AI]**
- **RMP** นิยาม "Offsite" ว่า "areas beyond the property boundary of the stationary source, and areas within the property boundary to which the public has routine and unrestricted access" (§68.3) และให้บันทึกในประวัติอุบัติเหตุทุกเหตุที่มี "known offsite deaths, injuries, evacuations, sheltering in place, property damage, or environmental damage" (§68.42(a)) กระบวนการจะอยู่ Program 1 ซึ่งเป็นชั้นเบาที่สุดได้เมื่อ 5 ปีที่ผ่านมาไม่มีเหตุที่ทำให้เกิด "Death; Injury; or Response or restoration activities for an exposure of an environmental receptor" นอกสถานที่ (§68.10) **[แหล่ง]** RMP จึงนิยามผลกระทบนอกสถานที่ด้วยสิ่งที่**พบ** และถือว่าผู้บาดเจ็บนอกสถานที่แม้รายเดียวมีนัยสำคัญ **[ตีความโดย AI]**
- **AE ค่า AEGL** ระดับ 1 คือ "Notable discomfort, irritation, or certain asymptomatic non-sensory effects. However, the effects are not disabling and are transient and reversible upon cessation of exposure." ระดับ 2 คือ "Irreversible or other serious, long-lasting adverse health effects or an impaired ability to escape." ระดับ 3 คือ "Life-threatening health effects or death." ค่าเหล่านี้ "designed to protect the elderly and children, and other individuals who may be susceptible" **[แหล่ง]** C ยกนิยาม ERPG สามชั้นไว้ในความหมายเดียวกัน และให้ตรวจก่อนว่ามี "legally enforceable standards that apply to the situation" หรือไม่ (C PDF p.69) **[แหล่ง]** ค่าเหล่านี้ต้องรู้ชนิดสารและมีผลตรวจวัด จึงไม่มีขณะคัดกรอง **[ตีความโดย AI]**
- **OECD Guiding Principles** เปิดไม่ได้ (ดูทางตัน) ไม่ได้ใช้

### 3.4 รายการของ WHO และ IHR (R, G, W10, TH)

- **R IHR Annex 2** กล่องซ้ายที่ต้องแจ้งทุกกรณีมี 4 โรคติดเชื้อ เหตุอื่นทั้งหมดรวมเคมีและรังสีต้องผ่านเกณฑ์ 2 ใน 4 ข้อ (R PDF pp.50, 52) ตัวอย่างที่เกี่ยวกับมลพิษคือ "Spread of toxic, infectious or otherwise hazardous materials ... that has contaminated or has the potential to contaminate a population and/or a large geographical area" (R PDF p.51) และ "Event caused by an environmental contamination that has the potential to spread across international borders" (R PDF p.52) **[แหล่ง]** โครงสร้างของ IHR สำหรับเหตุเคมีและรังสีจึงเป็น "ประเภท + เกณฑ์" ไม่ใช่ประเภทล้วน **[ตีความโดย AI]**
- **G กรณีที่ 3** เบนซีน 100 ตันรั่วลงแม่น้ำที่เป็นแหล่งน้ำดื่มของเมืองที่เกิดเหตุและอีก 3 เมืองในประเทศเพื่อนบ้าน ต้องแจ้ง (G pp.24–25) **[แหล่ง]**
- **W10** เป็นรายชื่อสาร 10 กลุ่ม: มลพิษอากาศ, สารหนู, แร่ใยหิน, เบนซีน, แคดเมียม, ไดออกซิน, ฟลูออไรด์, สารกำจัดศัตรูพืชอันตรายสูง, ตะกั่ว, ปรอท **[แหล่ง]** รายการนี้ว่าด้วยภาระโรคจากการสัมผัสเรื้อรัง ไม่ได้บอกประเภทหรือขนาดของเหตุ และขณะคัดกรองมักยังไม่รู้ชนิดสาร จึงไม่เหมาะเป็นรายการข้อ 1 โดยตรง **[ตีความโดย AI]**
- **TH** ให้ PM2.5 เป็นภัย Human-Caused รายการเดียว (TH PDF p.6) **[แหล่ง]** ไม่เสนอให้ PM2.5 เข้ารายการข้อ 1 เพราะเหตุ PM2.5 แต่ละครั้งไม่ได้นำไปสู่ action ระดับสูงเป็นปกติ และการสัมผัสยังดำเนินอยู่ ทางเดินเต็มจึงใช้ได้ ตรงกับร่างเดิม **[ตีความโดย AI]**

### 3.5 กรอบไทยอื่น (P, DW, พ.ร.บ.วัตถุอันตราย)

- **P ระดับการจัดการสาธารณภัย 1–4** "ระดับการจัดการสาธารณภัยแบ่งเป็น 4 ระดับ ทั้งนี้ ขึ้นกับพื้นที่ ประชากร ความซับซ้อนหรือความสามารถในการจัดการสาธารณภัย ตลอดจนศักยภาพด้านทรัพยากรที่ผู้มีอำนาจตามกฎหมายใช้ดุลยพินิจในการตัดสินใจเกี่ยวกับความสามารถในการเข้าควบคุมสถานการณ์เป็นหลัก" ระดับ 1 สาธารณภัยขนาดเล็ก ผู้อำนวยการอำเภอหรือท้องถิ่นสั่งการ, ระดับ 2 ขนาดกลาง ผู้อำนวยการจังหวัด, ระดับ 3 ขนาดใหญ่ ผู้บัญชาการป้องกันและบรรเทาสาธารณภัยแห่งชาติ, ระดับ 4 ร้ายแรงอย่างยิ่ง นายกรัฐมนตรี (P PDF pp.74–75) **[แหล่ง]**
- เกณฑ์ยกระดับมี 5 กลุ่ม: พื้นที่, ประชากร (ผู้ได้รับผลกระทบ ผู้อพยพ ผู้บาดเจ็บ ผู้เสียชีวิต), ความซับซ้อน, ศักยภาพด้านทรัพยากร และดุลยพินิจของผู้บัญชาการ ไม่มีตัวเลข (P PDF pp.120–121) **[แหล่ง]**
- ระดับของ P บอกว่า**ใครสั่งการ** ไม่ได้บอกว่าเหตุเล็ก ระดับ 1 เป็นค่าตั้งต้นของทุกเหตุ รวมเหตุที่มีผู้เสียชีวิต และไม่มีการ "ประกาศ" ระดับ 1 ให้ตรวจสอบได้ ส่วนการยกเป็นระดับ 2 ขึ้นไปเป็นประกาศที่เห็นได้จากภายนอก **[ตีความโดย AI]**
- **DW โรงงานความเสี่ยงสูง 12 ประเภท** ที่ต้องทำรายงานวิเคราะห์ความเสี่ยง ได้แก่ โรงงานเคมีภัณฑ์ ปุ๋ยและสารกำจัดศัตรูพืช โรงกลั่นน้ำมัน โรงงานผลิตและบรรจุก๊าซ และ "โรงงานห้องเย็น เฉพาะที่ใช้แอมโมเนียเป็นสารทำความเย็น" เป็นต้น (DW PDF pp.4–7) **[แหล่ง]** รายการนี้จัดตาม**ประเภทโรงงาน** ไม่มีโรงงานผลิตน้ำแข็งในตาราง ทั้งที่เป็นแหล่งแอมโมเนียรั่ว **[ตีความโดย AI]** ตัวประกาศกระทรวงอุตสาหกรรมเปิดไม่ได้ จึงยืนยันจากต้นฉบับไม่ได้
- **วัตถุอันตรายชนิดที่ 1–4 และโรงงานจำพวกที่ 1–3** เปิดตัวบทไม่ได้ (ดูทางตัน) ตามความเข้าใจทั่วไปทั้งสองเป็นชั้นของ**การกำกับดูแล** (แจ้ง ขึ้นทะเบียน ขออนุญาต ห้าม) ไม่ใช่ชั้นความรุนแรงของเหตุ **[ตีความโดย AI — ไม่ได้ตรวจกับตัวบท]**

### 3.6 ตารางสรุป

| กรอบ | แหล่ง | ดูจากประเภทหรือขนาด | ข้อมูลขณะคัดกรอง | ข้อสรุป |
|---|---|---|---|---|
| เกณฑ์ DCIR กรมควบคุมโรค | D pp.27–28 | ประเภทเหตุ + ขนาด (2 ใน 3) รังสีไม่มีขนาด | มี ยกเว้นรัศมี | ใช้เป็นฐาน แต่ชั้นส่วนกลางสูงไป |
| เกณฑ์ 3 ระดับของกอง | D2 pp.1–2, 10; D3 p.1 | ประเภทเหตุ + ขนาดตามระดับหน่วยงาน | มี ยกเว้นรัศมี | **ใช้เป็นตัวเลขของรายการ** |
| IHR Annex 2 | R pp.50–52; G | 4 โรคตายตัว + เกณฑ์เชิงคุณภาพ | บางส่วน | ใช้เป็นแบบของ "ประเภท + เกณฑ์" |
| WHO 10 chemicals | W10 | ชื่อสาร | มักไม่รู้ชนิดสาร | ไม่ใช้เป็นรายการ |
| STAR / THIRA | ST p.58; TH pp.5–6 | ประเภทเหตุ (ST), ภัยเชิงยุทธศาสตร์ (TH) | มี | ST สนับสนุนการเขียนรายการเป็นประเภทเหตุ TH ไม่มีภัยเทคโนโลยี |
| IAEA ประเภทต้นกำเนิด 1–5 | I Table 1, 3; O | ศักยภาพของต้นกำเนิด | มีถ้ามีใบอนุญาต (ถาม ปส.) ไม่มีถ้าเป็นต้นกำเนิดกำพร้า | ใช้เป็นหลักฐานของข้อ C ไม่ใช้กั้นการเข้ารายการ |
| INES | N Table 6 | ผลของเหตุ | ไม่มี ต้องรอ ปส. จัดระดับ | ไม่ใช้ G7 ห้าม |
| IAEA GSR Part 7 | G7 Table 1, para 5.14 | ประเภทสถานประกอบการ + ชั้นที่ผู้ประกอบการประกาศ | ไม่มีสำหรับหมวด IV | ใช้ยืนยันว่าต้นกำเนิดเคลื่อนที่สูญหายเป็นเหตุฉุกเฉิน ไม่กำหนดเกณฑ์ของเหตุเล็ก |
| Seveso III ชั้นสถานประกอบการ | SV Annex I | ปริมาณสารที่มีอยู่ | ไม่มี | ไม่ใช้ |
| Seveso III Annex VI | SV p.32 | ผลของเหตุ แบบ 1 ใน n | มีบางข้อ (ตาย อพยพ) | **ใช้เป็นเหตุผลของการนับแบบ 1 ใน n** |
| US EPA RMP | RMP §68.3, 68.10, 68.42 | ผลนอกสถานที่ที่พบ | มี | **ใช้เป็นนิยามของผลกระทบต่อชุมชน** |
| AEGL / ERPG | AE; C p.69 | ระดับการสัมผัสที่วัดได้ | ไม่มี | ใช้กับข้อ C ตอนประเมินซ้ำ |
| ปภ. ระดับ 1–4 | P pp.74–75, 120–121 | ผู้สั่งการและขีดความสามารถ | ระดับ 2 ขึ้นไปเห็นได้ ระดับ 1 ไม่มีประกาศ | ไม่ใช้พิสูจน์ว่าเหตุเล็ก |
| โรงงานความเสี่ยงสูง 12 ประเภท | DW pp.4–7 | ประเภทโรงงาน | ต้องค้นทะเบียนโรงงาน | ไม่ใช้กั้น พลาดโรงน้ำแข็ง |
| วัตถุอันตรายชนิด 1–4, โรงงานจำพวก 1–3 | ไม่ได้อ่านตัวบท | ชั้นการกำกับดูแล | มักไม่รู้ชนิดสาร | ไม่ใช้ |
| OAP ระดับฉุกเฉินทางรังสี | OL p.3 | ขอบเขตพื้นที่ | ไม่ทราบ | ไม่ใช้ เป็นสไลด์อบรม |

---

## ส่วนที่ 4 ทางเลือกสำหรับข้อ 1.C

ทั้งตารางเป็น **[ตีความโดย AI]** เว้นแต่ข้อความที่มีเลขหน้ากำกับ

| ทางเลือก | แหล่งรองรับ | มีข้อมูลขณะคัดกรองหรือไม่ | ปัญหา | ข้อสรุป |
|---|---|---|---|---|
| ต้นกำเนิดรังสีประเภท 4–5 | I pp.46–47; O ข้อ 7 | มีถ้า ปส. ยืนยัน | ขัดกับ D/D2/D3 ที่ไม่มีชั้นเล็ก; I PDF p.24 เตือนเรื่องการใช้ผิด; ยืนยัน "ไม่แตกรั่ว" ไม่ได้ขณะยังหาย | รับเมื่อ ปส. ยืนยันประเภท **และ**พบต้นกำเนิดแล้วในสภาพสมบูรณ์ |
| INES ไม่เกินระดับ 1 | N Table 6 | ไม่มี | G7 PDF p.53 ห้ามใช้เป็นฐานของการตอบโต้ | ไม่รับ |
| ปริมาณสารต่ำกว่าเกณฑ์ Seveso | SV Annex I, Annex VI ข้อ 1 | ไม่มี | ต้องรู้ชนิดและปริมาณสาร; ไม่ครอบคลุมขนส่ง | ไม่รับ |
| ขนาด DCIR แบบ 2 ใน 3 (ส่วนกลาง) | D p.27 | มี | เหตุที่เข้าข้อเดียวแต่รุนแรงยังได้ "ต่ำ" เช่น ตาย 5 รายโดยไม่อพยพ (ส่วนที่ 6 กรณีที่ 2) | ไม่รับ |
| ขนาดแบบ 1 ใน n ที่ตัวเลขตามระดับหน่วยงาน | D2 p.1; D3 p.1; SV p.32 | มี | รัศมีไม่มีนิยาม | รับ แต่ย้ายไปเป็น**เงื่อนไขเข้ารายการ (ข้อ B)** ไม่ใช่เหตุผลของข้อ C |
| ปภ. ระดับ 1 | P pp.74–75 | ไม่มี (ระดับ 1 ไม่ประกาศ) | ระดับบอกผู้สั่งการ ไม่บอกขนาด | ไม่รับ |
| กระทบเฉพาะในสถานที่ | RMP §68.42(a); G7 pp.52–53; SV p.32 ข้อ 2(c) | รูปบวก (พบผู้ป่วยนอกสถานที่ มีการอพยพ) มี; รูปลบ (ไม่มีผลกระทบนอกสถานที่) ไม่มี | "ไม่มีหลักฐาน" ไม่ใช่หลักฐาน | ใช้รูปบวกในเงื่อนไขเข้ารายการ; รูปลบรับเมื่อมีหน่วยงานยืนยัน |
| ผลตรวจวัดต่ำกว่า AEGL-1 / ERPG-1 | AE; C p.69; G p.49 | ไม่มี | ต้องรู้ชนิดสาร; ตรวจหลังกลุ่มควันผ่านไปไม่ได้บอกค่าสูงสุด; มีค่าเฉพาะบางสาร | รับตอนประเมินซ้ำ เมื่อมีผลตรวจจากหน่วยงานที่รับผิดชอบ |
| ผลตรวจน้ำไม่เกินมาตรฐานน้ำดื่ม | ร่างเดิม | ไม่มี | ผลครั้งเดียว; ไม่ทราบว่ามาตรฐานครอบคลุมสารที่รั่วหรือไม่ | รับตอนประเมินซ้ำสำหรับการรั่วขนาดใหญ่เท่านั้น |
| ไม่มีเหตุผลที่รับล่วงหน้า (เขียนเหตุผลเองทุกครั้ง) | Q PDF p.23 ตามตัวอักษร | ไม่ต้องใช้ | ผู้ประเมินแต่ละคนตัดสินต่างกัน; ถ้ารายการกว้าง ข้อ C จะถูกใช้บ่อยหรือเหตุเล็กจะได้ "สูง"; ไม่มีแนวทางลดระดับ | ใช้ได้เมื่อรายการมีเงื่อนไขขนาดอยู่แล้ว เสนอให้ใช้กับการประเมินครั้งแรก |

ข้อสังเกตรวม **[ตีความโดย AI]**

- เกณฑ์ที่มีข้อมูลขณะคัดกรอง (ตาย บาดเจ็บ อพยพ) เหมาะเป็น**เงื่อนไขเข้ารายการ**
- เกณฑ์ที่ต้องรอผลตรวจวัดหรือการยืนยันจากหน่วยงาน (ประเภทต้นกำเนิด, AEGL, ผลตรวจน้ำ) เหมาะเป็น**เหตุผลของข้อ C ตอนประเมินซ้ำ**
- เกณฑ์ที่ดูจากชั้นของสถานประกอบการหรือชั้นการกำกับดูแล ไม่เหมาะกับทั้งสองจุด

---

## ส่วนที่ 5 ข้อเสนอ

ทั้งส่วนนี้เป็น **[ข้อเสนอ AI]** ยังไม่ผ่านการตรวจโดยผู้เชี่ยวชาญ

### 5.1 รายการภัยร้ายแรง

หลักคัดเลือก: ใส่เฉพาะ "ประเภทเหตุ + เงื่อนไข" ที่กรมควบคุมโรคถือเป็นเหตุสำคัญสูงอยู่แล้ว (ตรงกับ §4.1 ของ WHO) และเป็นเหตุที่การสัมผัสมักจบก่อนประเมิน

| # | ประเภทเหตุ | เงื่อนไข | แหล่งรองรับ |
|---|---|---|---|
| H1 | วัสดุกัมมันตรังสีหรือต้นกำเนิดรังสีสูญหาย ถูกโจรกรรม พบโดยไม่มีผู้ครอบครอง หรือรั่วไหลแพร่กระจาย | ไม่มีเงื่อนไขขนาด เข้ารายการทุกกรณี | D p.27; D2 p.1; D3 p.1; G7 PDF p.43 |
| H2 | ระเบิด ไฟไหม้ หรือสารเคมี/ก๊าซพิษรั่วไหล ที่สถานประกอบกิจการ โกดัง หรือระหว่างการขนส่ง ที่ชุมชนได้รับหรืออาจได้รับมลพิษ | เข้า**อย่างน้อย 1 ข้อ**: (ก) มีผู้เสียชีวิตตั้งแต่ 1 ราย (ข) มีผู้ได้รับผลกระทบทางสุขภาพหรือบาดเจ็บตั้งแต่ 5 ราย (ค) มีการประกาศอพยพประชาชนหรือตั้งศูนย์อพยพ (ง) พื้นที่ได้รับผลกระทบรัศมีมากกว่า 500 เมตร | ประเภทเหตุและตัวเลข: D2 p.1 คอลัมน์ สสจ., D3 p.1; ข้อ (ค): D p.27; การนับแบบ 1 ใน n: SV p.32; การขนส่ง: CS p.3 |
| H3 | สารเคมีหรือน้ำมันรั่วไหลลงแหล่งน้ำหรือสิ่งแวดล้อม | มากกว่า 500 ตัน **และ**มีผู้ได้รับผลกระทบ | D2 p.2 คอลัมน์ส่วนกลาง (D p.28 ใช้ 1,000 ตัน) |
| H4 | เหตุที่จุดประสานงาน IHR ประเมินแล้วว่าเข้าข่ายต้องแจ้งตาม Annex 2 | ตามผลการประเมินของจุดประสานงาน | D pp.30–31; Q PDF p.16 |

รายละเอียดของข้อเสนอ

- **H2 รวม A2 และ A4 ของร่างเดิม** เพราะ "ประชาชนจำนวนมากได้รับก๊าซพิษ" ไม่มีนิยามของคำว่าจำนวนมาก และเหตุแบบนั้นเข้า H2 ข้อ (ข) อยู่แล้ว
- **ตัวเลขของ H2 ใช้ชั้น สสจ.** (1 ราย, 5 ราย) เป็นค่าตั้งต้น ถ้าระบบใช้ที่ สคร. หรือส่วนกลาง เปลี่ยนเป็น 2 และ 10 ราย หรือ 3 และ 15 รายได้ ตามที่ WHO ให้รายการต่างกันตามระดับ (Q PDF p.17)
- **นับแบบ 1 ใน n แทน 2 ใน 3** ข้อนี้ต่างจากเกณฑ์ DCIR ของ สคร. และส่วนกลาง เหตุผลคือรายการข้อ 1 มีไว้กันเหตุที่จบแล้วไม่ให้ติดเพดาน "ต่ำ" และการนับ 2 ใน 3 ปล่อยให้เหตุที่มีผู้เสียชีวิตหลายรายแต่ไม่มีการอพยพติดเพดานนั้น
- **นิยามรัศมี** ให้นับจากเขตอพยพหรือเขตกั้นที่ผู้บัญชาการเหตุการณ์ประกาศ หรือระยะถึงผู้มีอาการที่อยู่ไกลที่สุด ควันที่มองเห็นไกลเกิน 500 เมตรอย่างเดียวไม่นับ
- **จำนวนผู้ได้รับผลกระทบ** นับทุกคนตามถ้อยคำของ D (รวมลูกจ้าง) เพราะเหตุผ่านเงื่อนไขขอบเขตของ ADR 0001 มาแล้วตอนคัดกรอง
- **เมื่อยังไม่รู้ข้อมูลขนาด** ถ้ามีข้อใดข้อหนึ่งเป็น "ใช่" ให้ตอบ B ว่า "ใช่" ถ้ารู้ครบทุกข้อว่าไม่เข้า ให้ตอบ "ไม่ใช่" ถ้ายังไม่รู้จำนวนผู้เสียชีวิตและผู้ได้รับผลกระทบเลย ให้ตอบ B ว่า "ใช่" ไว้ก่อนแล้วประเมินซ้ำเมื่อรู้ เพราะถ้าตอบ "ไม่ทราบ" แล้วข้อ 2 เป็น "ไม่ใช่" ผลจะไม่เกิน "ต่ำ" ทั้งที่ยังไม่รู้ความเสียหาย ข้อนี้ขยายเชิงอรรถ 5 ของ WHO ซึ่งเขียนไว้สำหรับภัยใหม่หรือไม่ทราบชนิด จึงต้องให้คนตัดสิน (ส่วนที่ 7 ข้อ 4)
- **ข้อมูลที่แบบฟอร์มต้องเก็บเพื่อข้อ B**: ประเภทเหตุ, จำนวนผู้เสียชีวิต, จำนวนผู้ได้รับผลกระทบหรือผู้เข้ารับการรักษา, มีประกาศอพยพหรือไม่, เขตหรือรัศมี, ปริมาณที่รั่ว (H3), ประเภทต้นกำเนิดรังสีตามที่ ปส. แจ้ง (H1) ทุกช่องมีค่า "ไม่ทราบ"

ไม่อยู่ในรายการ ให้ไปทางเดินเต็ม

- เหตุประเภท H2 ที่ไม่เข้าเงื่อนไขขนาดข้อใดเลย และการรั่วไหลที่ต่ำกว่าเงื่อนไข H3
- ตะกั่ว, PM2.5, โลหะหนักอื่น, ไฟบ่อขยะ, ความร้อน, สารเคมีในอาหาร, มลพิษหลังภัยธรรมชาติ ตามร่างเดิม

### 5.2 กติกาของข้อ 1.C

1. **ค่าตั้งต้นคือ "ไม่ใช่"** ตามที่ WHO เขียนข้อ C เป็นข้อยกเว้น (Q PDF p.23)
2. **ไม่มีเหตุผลที่รับล่วงหน้าจากลักษณะภายนอกของเหตุ** เช่น "ดูเล็ก", "ยังไม่มีหลักฐานว่ามลพิษออกนอกสถานที่", ระดับ INES, ระดับของ ปภ. หรือประเภทโรงงาน เหตุเล็กถูกคัดออกที่ข้อ B แล้ว
3. **ตอบ "ใช่" ได้เมื่อมีหลักฐานยืนยันจากหน่วยงานผู้มีอำนาจ** ตามสองส่วนที่ WHO ระบุ คือ expert opinion และ prevailing situation ในทางปฏิบัติหลักฐานแบบนี้มักมาตอนประเมินซ้ำ ข้อ C จึงทำหน้าที่เป็นทางลดระดับของเหตุในรายการ หลักฐานที่เสนอให้รับ

   | รหัส | ใช้กับ | หลักฐาน | ฐาน |
   |---|---|---|---|
   | R1 | H1 | ปส. ยืนยันว่าต้นกำเนิดเป็นประเภทที่ 4 หรือ 5 **และ**พบต้นกำเนิดแล้วในสภาพสมบูรณ์โดยไม่มีผู้ได้รับรังสีโดยไม่ตั้งใจ | I pp.46–47; O ตารางที่ 1; N Table 6 แถวที่ 1 |
   | R2 | H2 | การรั่วไหลหรือไฟยุติแล้ว **และ**หน่วยงานที่รับผิดชอบตรวจวัดในชุมชนได้ต่ำกว่า AEGL-1, ERPG-1 หรือค่ามาตรฐานตามกฎหมายไทย **และ**ไม่มีผู้ป่วยรายใหม่ | AE; C p.69; G p.49 |
   | R3 | H3 | หน่วยงานที่รับผิดชอบยืนยันว่าแหล่งน้ำดิบและน้ำประปาไม่เกินมาตรฐานตลอดช่วงที่มวลน้ำปนเปื้อนผ่าน | ข้อเสนอของร่างเดิม รอบนี้ไม่ได้หาแหล่งรองรับเพิ่ม |

4. **ทุกครั้งที่ตอบ "ใช่" ต้องบันทึก** รหัสหลักฐาน, ชื่อหน่วยงานที่ยืนยัน, วันเวลา และข้อความเหตุผล ตามที่ WHO ให้ระบุเหตุผลในแบบบันทึกผล (Q PDF p.23)
5. **เหตุผลอื่นนอก R1–R3 ยังใช้ได้** แต่ต้องเขียนเหตุผลเองและระบุผู้เชี่ยวชาญที่ให้ความเห็น ระบบไม่ควรปิดทางนี้เพราะ WHO ให้เป็นดุลยพินิจของทีม

เทียบกับทางเลือก "ไม่มีเหตุผลที่รับล่วงหน้าเลย": ข้อเสนอนี้ตรงกับทางเลือกนั้นในการประเมินครั้งแรก และเพิ่มเพียงรายการหลักฐานสามแบบสำหรับการลดระดับ เพื่อให้ผู้ประเมินต่างคนตัดสินตรงกัน

---

## ส่วนที่ 6 กรณีทดสอบ 5 กรณี

ทุกกรณีไล่ตามต้นไม้ที่ `qira-environmental.md` §1.1 ตรวจไว้ (ข้อ 1 ใช่ → ข้อ 5.2 → สูงหรือสูงมาก; ข้อ 2 ไม่ใช่ → ข้อ 4.1 → ต่ำมากหรือต่ำ) รายละเอียดที่โจทย์ไม่ให้เป็นสมมติฐานของ AI ผลทั้งหมดเป็น **[ข้อเสนอ AI]** และเป็นการไล่บนกระดาษ ยังไม่ได้ทดสอบกับเหตุจริง ใช้ตัวเลขชั้น สสจ.

### กรณีที่ 1 โกดังขนาดเล็กไฟไหม้ ไม่มีผู้บาดเจ็บ

สมมติฐาน: โกดังสินค้าทั่วไปติดชุมชน ดับได้ใน 2 ชั่วโมง ไม่มีการอพยพ ไม่มีเขตกั้นเกิน 500 เมตร

| | ทางเดิน | ผล |
|---|---|---|
| ร่างเดิม | เข้า A2 → ข้อ 1 ใช่ → **สูง/สูงมาก** เว้นแต่ใช้ข้อยกเว้น (ข) → C ใช่ → ข้อ 2 ไม่ใช่ → ข้อ 4.1 ไม่ใช่ | ต่ำมาก โดยต้องใช้ข้อ C ทุกครั้ง |
| ข้อเสนอนี้ | H2 ไม่เข้าเงื่อนไขข้อใด → B ไม่ใช่ → ข้อ 2 ไม่ใช่ (ไฟดับ ควันจาง) → ข้อ 4.1 ไม่ใช่ | **ต่ำมาก** ไม่ใช้ข้อ C ถ้าข้อ 2 ไม่ทราบ (ยังไม่รู้เรื่องน้ำดับเพลิงหรือเขม่า): ข้อ 3 ไม่ใช่ → ข้อ 4.2 ไม่ใช่ → ข้อ 5.2 → **ต่ำมาก/ต่ำ** |

D ไม่จัดเหตุนี้เป็นเหตุที่ต้องตรวจสอบข่าวในชั้นใดเลย (D p.27; D2 pp.1, 10) **[แหล่ง]**

### กรณีที่ 2 โรงงานสารเคมีระเบิด เสียชีวิต 5 ราย ดับไฟแล้ว

สมมติฐาน: ชุมชนอยู่ติดโรงงานและได้รับควัน ยังไม่รู้ชนิดสาร ยังไม่มีผลตรวจวัด

| | ทางเดิน | ผล |
|---|---|---|
| ร่างเดิม | A2 → ข้อ 1 ใช่ → ข้อ 5.2 ไม่ทราบ | สูงมาก แล้วเป็นสูง |
| ข้อเสนอนี้ | H2 ข้อ (ก) → B ใช่, C ไม่ใช่ → ข้อ 5.2 ไม่ทราบ | **สูงมาก** ในครั้งแรก, **สูง** เมื่อควบคุมแหล่งกำเนิด ตรวจวัด รักษา และสื่อสารครบ |
| ถ้าใช้ 2 ใน 3 ชั้นส่วนกลาง และไม่มีการอพยพ รัศมีไม่เกิน 500 เมตร | เข้าข้อเดียว → B ไม่ใช่ → ข้อ 2 ไม่ใช่ → ข้อ 4.1 ใช่ → ข้อ 5.2 | ต่ำมาก/ต่ำ ซึ่งเป็นเหตุที่ไม่เสนอการนับ 2 ใน 3 |
| ประเมินซ้ำเมื่อมีหลักฐาน R2 | C ใช่ → ข้อ 2 ไม่ใช่ → ข้อ 4.1 ใช่ → ข้อ 5.2 | ต่ำมาก/ต่ำ เป็นการประเมินปิดเหตุ ต้องให้คนตัดสินว่ายอมให้ลดระดับแบบนี้หรือไม่ (ส่วนที่ 7 ข้อ 5) |

ถ้าผู้เสียชีวิตทั้ง 5 รายเป็นลูกจ้างและชุมชนไม่ได้รับมลพิษ เหตุนี้อยู่นอกขอบเขตตาม ADR 0001 ซึ่งตัดสินที่ขั้นคัดกรอง ไม่ใช่ที่ข้อ C

### กรณีที่ 3 ต้นกำเนิดรังสีสำหรับถ่ายภาพทางอุตสาหกรรม ประเภท 3 สูญหาย

ข้อสังเกต: I และกฎหมายไทยจัดต้นกำเนิดถ่ายภาพด้วยรังสีแกมมาทางอุตสาหกรรมเป็น**ประเภท 2** ไม่ใช่ 3 (I PDF p.20; O PDF p.6) **[แหล่ง]** ทั้งประเภท 2 และ 3 เป็น dangerous source ผลจึงเท่ากัน

| | ทางเดิน | ผล |
|---|---|---|
| ร่างเดิม | A1 → ข้อ 1 ใช่ (ข้อยกเว้น (ก) ใช้ไม่ได้) → ข้อ 5.2 | สูง/สูงมาก |
| ข้อเสนอนี้ | H1 → B ใช่, C ไม่ใช่ (R1 ไม่เข้า) → ข้อ 5.2: ยังหาไม่พบ มาตรการกันการสัมผัสยังไม่ได้ผล → ไม่ใช่ | **สูงมาก** จนกว่าจะพบ, **สูง** เมื่อพบและควบคุมได้ |
| ประเมินซ้ำเมื่อพบต้นกำเนิดสมบูรณ์ ไม่มีผู้ได้รับรังสี | ต้นกำเนิดเป็นประเภท 2–3 จึงไม่เข้า R1 ถ้าจะตอบ C ใช่ ต้องเขียนเหตุผลเองพร้อมหนังสือยืนยันของ ปส. → ข้อ 2 ไม่ใช่ → ข้อ 4.1 ไม่ใช่ | ต่ำมาก |

G7 ระบุต้นกำเนิดถ่ายภาพอุตสาหกรรมและการโจรกรรม dangerous source ไว้ในหมวด IV โดยตรง (G7 PDF p.43) และ N ให้ระดับ 2 สำหรับประเภท 2–3 ที่ยังไม่พบ (N PDF p.60) **[แหล่ง]**

### กรณีที่ 4 น้ำมันดีเซล 300 ลิตรรั่วลงแม่น้ำ เหนือจุดสูบน้ำดิบ 20 กิโลเมตร

สมมติฐาน: ยังไม่มีผู้ป่วย แจ้งการประปาแล้ว 300 ลิตรหนักราว 0.25 ตัน (คิดที่ความหนาแน่นประมาณ 0.85 กก./ลิตร) **[ตีความโดย AI]**

| | ทางเดิน | ผล |
|---|---|---|
| ร่างเดิม | A3 → ข้อ 1 ใช่ → ข้อ 5.2 ข้อยกเว้น (ค) ยังใช้ไม่ได้เพราะยังไม่มีผลตรวจ | **สูง/สูงมาก** ในครั้งแรก |
| ข้อเสนอนี้ | H3 ไม่เข้า (ต่ำกว่า 500 ตันมาก ไม่มีผู้ได้รับผลกระทบ) → B ไม่ใช่ → ข้อ 2: สารยังอยู่ในน้ำ คนยังสัมผัสได้ ความเข้มข้นยังไม่รู้ → ไม่ทราบ → ข้อ 3 ไม่ใช่ (คาดว่าอาการไม่รุนแรงที่ความเข้มข้นหลังเจือจาง) → ข้อ 4.2 ไม่ใช่ (การประปาปิดจุดสูบได้ ไม่มีการรับสัมผัสระดับสูงต่อเนื่อง) → ข้อ 5.2 | **ต่ำมาก** เมื่อมีทุ่นกัก แจ้งการประปา และตรวจวัดแล้ว, **ต่ำ** เมื่อยังไม่ครบ ถ้าข้อ 4.2 ไม่ทราบ ผลเป็น **ต่ำ/ปานกลาง** |

D2 จัดการรั่วไหลไม่เกิน 10 ตัน (9,072 ลิตร) ที่ไม่มีผู้ได้รับผลกระทบไว้ที่ระดับ สสจ. (D2 p.2) และ Seveso ตั้งเกณฑ์ผลิตภัณฑ์ปิโตรเลียมไว้ที่ 2,500 ตัน (SV p.22) **[แหล่ง]** ผล "ต่ำ" จึงสอดคล้องกับทั้งสองกรอบ ส่วนผล "สูง" ของร่างเดิมไม่สอดคล้อง **[ตีความโดย AI]** คำตอบข้อ 3 และข้อ 4.2 ในกรณีนี้ควรให้นักพิษวิทยาตรวจ

### กรณีที่ 5 แอมโมเนียรั่วที่โรงน้ำแข็ง ประชาชนในชุมชนไปห้องฉุกเฉิน 40 ราย

| | ทางเดิน | ผล |
|---|---|---|
| ร่างเดิม | A2/A4 → ข้อ 1 ใช่ → ข้อ 5.2 | สูง/สูงมาก |
| ข้อเสนอนี้ | H2 ข้อ (ข) (40 ราย เกินเกณฑ์ทุกระดับ) → B ใช่, C ไม่ใช่ → ข้อ 5.2 | **สูง** เมื่อหยุดการรั่วได้ โรงพยาบาลรับไหว และสื่อสารกับชุมชนแล้ว, **สูงมาก** เมื่อยังไม่ครบหรือไม่ทราบ |
| ถ้าใช้ 2 ใน 3 และไม่มีประกาศอพยพ รัศมีไม่เกิน 500 เมตร | เข้าข้อเดียว → B ไม่ใช่ → รั่วหยุดแล้ว ข้อ 2 ไม่ใช่ → ข้อ 4.1 ใช่ → ข้อ 5.2 | ต่ำมาก/ต่ำ |
| ถ้ากั้นรายการด้วยประเภทโรงงานความเสี่ยงสูง | โรงน้ำแข็งไม่อยู่ในตาราง 12 ประเภทของ DW | ไม่เข้ารายการ จึงไม่เสนอให้ใช้ประเภทโรงงาน |

### สรุปผล

| กรณี | ร่างเดิม | ข้อเสนอนี้ | ต่างกันที่ |
|---|---|---|---|
| 1 โกดังไฟไหม้ ไม่มีผู้บาดเจ็บ | สูง หรือต่ำมากเมื่อใช้ข้อ C | ต่ำมาก/ต่ำ | ไม่ต้องใช้ข้อ C |
| 2 โรงงานระเบิด ตาย 5 ราย | สูงมาก → สูง | สูงมาก → สูง | ผลเท่ากัน มีกติกาลดระดับ |
| 3 ต้นกำเนิดรังสีสูญหาย | สูง/สูงมาก | สูงมาก → สูง | ผลเท่ากัน |
| 4 ดีเซล 300 ลิตร | สูง/สูงมาก | ต่ำมาก/ต่ำ | รายการไม่รวมการรั่วขนาดเล็ก |
| 5 แอมโมเนีย ผู้ป่วย 40 ราย | สูง/สูงมาก | สูง/สูงมาก | ผลเท่ากัน |

---

## ส่วนที่ 7 ประเด็นที่ต้องให้คนตัดสิน

1. **ระบบนี้ใช้ที่ระดับใด** (สสจ., สคร. หรือส่วนกลาง) เพราะตัวเลขของ H2 ขึ้นกับระดับ และควรเก็บตัวเลขแยกตามระดับหรือใช้ชุดเดียว
2. **นับ 1 ใน n หรือ 2 ใน 3** ข้อเสนอใช้ 1 ใน n ซึ่งต่างจาก DCIR ของ สคร. และส่วนกลาง ถ้าต้องการให้ตรงกับ DCIR ทุกตัวอักษร เหตุที่เข้าข้อเดียวจะติดเพดาน "ต่ำ" และต้องมีกติกา action ที่ไม่ขึ้นกับระดับ เช่น มีผู้เสียชีวิตให้ส่งต่อเสมอ
3. **เกณฑ์การรั่วไหลใช้ฉบับใด** D (1,000 ตัน ลงแหล่งน้ำ ผลกระทบกว้างขวาง) หรือ D2 (500 ตัน ลงสิ่งแวดล้อม มีผู้ได้รับผลกระทบ) และจะคง H3 ไว้หรือให้การรั่วไหลทุกขนาดไปทางเดินเต็ม
4. **เมื่อยังไม่รู้จำนวนผู้เสียชีวิตและผู้ได้รับผลกระทบ** ให้ตอบ B ว่า "ใช่" ไว้ก่อนตามข้อเสนอ หรือ "ไม่ทราบ" ตามตัวอักษรของ WHO
5. **ยอมให้เหตุในรายการลดระดับผ่านข้อ C ตอนประเมินซ้ำหรือไม่** และถ้ายอม รับหลักฐาน R1–R3 หรือไม่ ทางเลือกคือคงระดับ "สูง" ไว้จนปิดเหตุ
6. **H1 ไม่มีข้อยกเว้นขณะต้นกำเนิดยังหาย** ตามเกณฑ์กรมควบคุมโรค หรือจะรับต้นกำเนิดประเภท 4–5 ที่ ปส. ยืนยันเป็นข้อยกเว้นตั้งแต่ครั้งแรกตามร่างเดิม
7. **นิยามของ "รัศมีมากกว่า 500 เมตร"** และ "ผู้ได้รับผลกระทบ" (นับลูกจ้างด้วยหรือไม่) ซึ่ง D ไม่ได้นิยาม
8. **แถว สสจ. ของ D2** หมายถึงเข้าข้อใดข้อหนึ่งหรือทั้งสองข้อ ควรถามกองโรคจากการประกอบอาชีพและสิ่งแวดล้อม
9. **ช่องทางรับข้อมูลจาก ปส.** (ประเภทต้นกำเนิด, การยืนยันการพบ) และจากหน่วยตรวจวัด เพื่อให้ R1–R3 ใช้ได้จริง
10. **กลุ่มผู้เสียชีวิตจากพิษเฉียบพลันที่การสัมผัสจบแล้ว** เช่น สารเคมีในอาหารที่บริโภคหมดแล้ว ยังไม่อยู่ในรายการ (ร่างเดิมยกไว้เป็นประเด็นค้าง) D จัดการเสียชีวิตที่สงสัยสาเหตุเดียวกันตั้งแต่ 2 รายไว้ที่ชั้น SME (D p.27)
11. **ผู้ทบทวน** รายการและกติกานี้ควรให้กองโรคจากการประกอบอาชีพและสิ่งแวดล้อมและ ปส. ทบทวนก่อนใช้

---

## ทางตันและช่องว่าง

ทางตันของการค้น

- **รายการภัยร้ายแรง QIRA ของประเทศอื่นที่มีเคมีหรือรังสี**: ค้นภาษาอังกฤษ 2 ชุดคำ ไม่พบ หน้าเครื่องมือของ WHO (https://www.who.int/tools/risk-assessment-tools-for-member-states) ไม่มีรายการ
- **OECD Guiding Principles for Chemical Accident Prevention, Preparedness and Response (3rd ed., 2023)**: oecd.org และ one.oecd.org ตอบ 403 ทุก URL ไม่ได้อ่าน
- **eCFR API**: ตอบ 406 จึงใช้ CFR ฉบับรายปี 2024 จาก govinfo แทน เลขวรรคของ §68.10 ในฉบับนี้เลื่อนจากการแก้ไขปี 2024 จึงอ้างเฉพาะเลขมาตรา
- **แผนป้องกันและขจัดมลพิษทางน้ำเนื่องจากน้ำมันแห่งชาติ**: หาตัวแผนไม่พบ พบเพียงข่าวที่ สผ. นำมาลง ซึ่งให้ตัวเลขชั้นที่อ่านไม่ได้ความ ("20 ตันลิตร") ที่มาของเกณฑ์ 1,000 ตัน, 500 ตัน และ 10 ตันใน D และ D2 จึงยืนยันไม่ได้
- **พ.ร.บ.วัตถุอันตราย พ.ศ. 2535 มาตรา 18 และ พ.ร.บ.โรงงาน พ.ศ. 2535**: สำเนาที่มหาวิทยาลัยมหิดลตอบ 403 เว็บ diw.go.th กั้นการดาวน์โหลดอัตโนมัติ ไม่ได้อ่านตัวบท
- **ประกาศกระทรวงอุตสาหกรรมเรื่องโรงงานความเสี่ยงสูง 12 ประเภท**: เปิดจาก diw.go.th ไม่ได้ ใช้ DW แทน และไม่ได้ตรวจว่าโรงงานผลิตน้ำแข็งอยู่ลำดับใดในบัญชีประเภทโรงงาน
- **แผนฉุกเฉินทางนิวเคลียร์และรังสีระดับชาติของ ปส.**: หาไม่พบ สำเนาที่มหาวิทยาลัยนเรศวรเชื่อมต่อไม่ได้ พบเพียงสไลด์อบรม (OL)
- **แผน ปภ. ฉบับบน disaster.go.th**: หาไม่พบ ใช้สำเนาที่ UNDRR เผยแพร่ (P)
- **pcd.go.th**: ใบรับรอง TLS มีปัญหา ไฟล์ที่ได้ไม่เกี่ยวกับเรื่องที่ค้น

ช่องว่าง

- ไม่ได้ตรวจว่าเกณฑ์คุณภาพน้ำประปาของไทยมีพารามิเตอร์สำหรับน้ำมันปิโตรเลียมหรือไม่ R3 จึงยังไม่มีฐานตัวเลข
- ไม่ได้ค้นค่า AEGL หรือ ERPG รายสาร และไม่ได้ตรวจว่าหน่วยงานใดของไทยตรวจวัดอากาศในเหตุฉุกเฉินได้ทันเวลา
- CS เป็นข้อมูล 6 เดือนของปี 2565 ที่รวบรวมจากสื่อ และตัวเลขภายในรายงานไม่ตรงกันหนึ่งจุด (ไฟไหม้ 27 ครั้งที่ p.3 และ 28 ครั้งที่ p.11) ใช้เป็นภาพคร่าว ๆ ของความถี่เท่านั้น ไม่ได้วิเคราะห์ข้อมูลรายเหตุ
- ไม่ได้อ่านประกาศกรมสวัสดิการและคุ้มครองแรงงานเรื่องบัญชีรายชื่อสารเคมีอันตราย ซึ่ง D3 ใช้เป็นเงื่อนไขให้ สคร. ร่วมสอบสวน
- คู่มือ MS-RRA ของ WHO ไม่ได้ตรวจว่าเผยแพร่แล้วหรือไม่ และไม่ได้อ่าน
- G ออกปี 2553 ไม่ได้ตรวจข้อสรุปของกรณีตัวอย่างกับ IHR ฉบับแก้ไขปี 2567
- I ออกปี 2548 ไม่ได้ตรวจว่ามีฉบับแทนที่หรือไม่ กฎหมายไทย (O) ยังใช้ 5 ประเภทเดียวกัน
- กรณีทดสอบทั้ง 5 เป็นการไล่ต้นไม้บนกระดาษด้วยสมมติฐานของ AI คำตอบข้อ 2–5.2 ในแต่ละกรณีใช้เพียงเพื่อแสดงผลของรายการ ไม่ใช่แนวการตอบของข้อเหล่านั้น
