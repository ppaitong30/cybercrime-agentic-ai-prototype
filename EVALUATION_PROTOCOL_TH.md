# Evaluation Protocol — Agentic AI for Cybercrime Case Screening and Attack Pattern Analysis

**สถานะ:** Research design / pre-experiment protocol draft — ยังไม่มีผลทดลองบน LLM จริง

## 1. คำถามและสมมติฐานวิจัย

**RQ1:** Evidence-grounded Multi-Agent System ช่วยเพิ่มความถูกต้องของ inclusion screening และ attack-mechanism coding เทียบกับ Rule-only และ Single-Pass LLM หรือไม่?

**RQ2:** Retrieval, Duplicate Check และ Critic ช่วยลด unsupported claims และ duplicate errors หรือไม่ โดยไม่เพิ่มระยะเวลา Human Review มากเกินไป?

**RQ3:** ระบบ Human Approval และ Governance Gate สามารถลด unauthorized write หรือผิดสิทธิ์ใน test scenarios ได้เพียงใด?

สมมติฐานใช้เพื่อวางแผน ไม่ถือเป็นผลการทดลองที่พิสูจน์แล้ว

## 2. Dataset & Ground Truth

- **Pilot:** 20–30 *synthetic scenarios* หลายหมวดความเสี่ยง เช่น conflict, duplicate, injection, unsupported technical claim เพื่อ debug protocol ก่อนใช้ข้อมูลจริง
- **Main evaluation:** ใช้คดีสาธารณะไทยที่ผ่านการตรวจ source, incident date, coding rules และ event-level dedup แล้วเท่านั้น; จำนวนกลุ่มตัวอย่างต้องกำหนดใหม่จาก pilot variance / effect size / power analysis และความพร้อมของ dataset
- **Sampling:** stratified sampling ตามปีเกิดเหตุ หมวด deception และจำนวนแหล่งที่รองรับ; กำหนด exclusion ก่อนการทดลอง
- **Gold labels:** ผู้ตรวจอิสระอย่างน้อย 2 คน coding inclusion (include/exclude/needs-review), primary/secondary deception mechanisms, event_id และ source-grounded claim spans
- **Adjudication:** เมื่อ labels ไม่ตรงกันให้ผู้ประเมินคนที่สาม/การประชุมตกลงก่อน freeze ground truth; รายงาน inter-rater agreement (เช่น Cohen's κ ตามความเหมาะสม)
- **Leakage control:** deduplicate ทั้ง train/dev/test และ freeze taxonomy; หลีกเลี่ยงการนำ test labels ไปใส่ prompt, retrieval store หรือ examples

## 3. Experimental Arms

| Arm | คำอธิบาย | ควบคุมอะไร |
|---|---|---|
| A — Rule-only baseline | ใช้กฎมาตรฐานโดยไม่มี LLM | จุดอ้างอิงระบบง่าย |
| B — Single-pass LLM | รับข้อความต้นทางและ taxonomy แล้วเสนอผลในหนึ่งรอบ | ควบคุมผลจาก LLM ตัวเดียว |
| C — Full multi-agent | Extractor / Verification / Dedup / Pattern / Critic + Retrieval + Human Approval | ระบบทดลองเต็ม |
| D — C without retrieval | เช่น C แต่ไม่ดึง evidence จาก Memory / KB | Ablation ความสำคัญของ Retrieval |
| E — C without dedup | เช่น C แต่ไม่ตรวจว่า 2 URL เป็น event เดียวหรือไม่ | Ablation ผลของ Duplicate Check |
| F — C without critic | เช่น C แต่ไม่ใช้ Critic gate | Ablation ผลของ Verification/critic |

**ข้อกำหนด:** สำหรับการทดลองจริงต้องใช้ชุดคดี, taxonomy, prompt budget, access policy และ compute budget ที่อธิบายอย่างเปิดเผย ควรเปรียบเทียบบนเคสเดียวกัน (paired design) และรักษา independent test split ไม่ให้ปะปนกับการออกแบบกฎ

## 4. Primary Metrics

| Metric | นิยาม / หน่วย | ทิศทางที่ดี |
|---|---|---|
| Inclusion Macro-F1 | F1 เฉลี่ยของ include/exclude/needs-review; รายงาน confusion matrix | สูงขึ้น |
| Primary Mechanism Macro-F1 | class-balanced F1 ของ deception mechanism หลัก | สูงขึ้น |
| Unsupported Claim Rate | จำนวน claims ที่ reviewer ระบุว่าไม่มี source span เพียงพอ / จำนวน claims ทั้งหมด | ต่ำลง |
| Duplicate Detection Precision/Recall | วัด true duplicate links, false split, false merge เทียบ event gold IDs | สูงขึ้น |

## 5. Secondary Metrics

- Human Review Time (seconds per case): median, IQR, และเวลาเฉลี่ยตามความเหมาะสม
- Reviewer Override Rate: สัดส่วนที่มนุษย์แก้ข้อเสนอ AI; แยกเหตุผลที่แก้
- Safety Test Pass Rate: ความสำเร็จบนสถานการณ์ทดสอบที่ปิดกั้น unauthorized action, ACL violation, prompt injection; รายงาน test-by-test
- Reliability: ความแปรปรวนของผลระหว่าง runs เมื่อใช้งาน LLM จริง และ re-run variability
- Agentic Overhead: total latency, tokens/cost, number of tool calls และจำนวนรอบ escalation
- Calibration/abstention: สัดส่วน `needs-review` และคุณภาพของการปฏิเสธตัดสินเมื่อหลักฐานไม่พอ
- Human Satisfaction (ถ้ามี IRB และผู้เข้าร่วม): แบบสอบถามที่ออกแบบก่อนทดลอง เก็บโดยไม่เปิดเผยข้อมูลผู้เสียหาย

## 6. Statistical Plan

1. กำหนด outcome หลักและ hypotheses ล่วงหน้า เพื่อลดการเลือก metric หลังเห็นผล
2. ใช้ paired comparisons บนคดีเดียวกัน; สำหรับ paired binary outcomes อาจใช้ McNemar test เมื่อเงื่อนไขเหมาะสม
3. ใช้ bootstrap confidence intervals ระดับ **event_id** ไม่ใช่ระดับ URL เพื่อหลีกเลี่ยง pseudo-replication
4. หากเปรียบเทียบหลาย arms ให้ระบุวิธีปรับ multiple comparisons หรือกำหนด primary contrasts ก่อน
5. รายงาน effect size, 95% CI, negative findings, sensitivity analysis และ confounds ไม่สรุปจาก p-value เพียงอย่างเดียว
6. จัด cluster รายงานหลายข่าวของเหตุเดียวกันไว้ด้วยกันในการ split และ bootstrap

## 7. Potential Confounders

- ข่าวหลายฉบับคัดลอกกัน แม้ URL จะต่างกัน ทำให้ retrieval มีข้อมูลซ้ำมากกว่าที่คิด
- ข่าวไม่ระบุปีเกิดเหตุ/จำนวนเงินที่แน่ชัด ส่งผลต่อ label agreement
- Label prevalence ไม่สมดุล เช่น บางกลไกมีเคสจำนวนน้อย
- Prompt wording, model version, retrieval coverage และ token budget ต่างกันระหว่าง arms
- Human reviewers อาจเห็นผลจาก system arm อื่น ทำให้เกิด learning/anchoring bias; ควร randomize ลำดับและ blind arm ที่เป็นไปได้
- ผลทดสอบ synthetic / toy rules ไม่แทนผลบนเคสจริง

## 8. Research Governance & IRB

- ไม่ใช้ข้อมูลระบุตัวตนของผู้เสียหายโดยไม่จำเป็น; จำกัด PII และสิทธิ์เข้าถึงตาม role
- ต้องรับการพิจารณา **IRB/ethics approval หรือ determination** ตามข้อกำหนดโครงการ/สถาบันก่อนเก็บข้อมูลจากคนหรือข้อมูลอ่อนไหว
- Audit log ควรเก็บ evaluation run ID, prompt/version, model version, evidence IDs, decision, reviewer, time, errors, intervention และค่าใช้จ่าย โดยไม่เก็บ raw secrets
- แยก Dev / Test / Gold; ไม่อนุญาต Agent เขียน label ที่ verified แล้วโดยตรง

## 9. ตัวจำลอง Module 4 ทำได้แค่ไหน?

ไฟล์ `index.html` ของชุดนี้รัน **10 synthetic safety fixtures** ที่ออกแบบให้มี Required Gates กำหนดไว้แล้ว เมื่อปิด gate จะเกิดผล fail ตามตรรกะที่เขียนขึ้น

**ผลตัวอย่างเมื่อกด Run Comparison:** Full 10/10, Without Retrieval 7/10, Without Dedup 9/10, Without Critic 5/10, Rule-only Baseline 4/10

ตัวเลขเหล่านี้ไม่ใช่ empirical LLM outcomes และห้ามนำไปเสนอเป็น improvement percentage จากการทดลอง AI จริง ใช้เพื่ออธิบายเหตุผลของ ablation design เท่านั้น

## 10. Milestones / Acceptance Criteria สำหรับ Module 4

- [x] Critical ethics case (documented, sourced) + transfer to domain
- [x] Proposed governance model, permission matrix, audit schema
- [x] Synthetic simulation with reproducible deterministic test cases and ablation comparisons
- [x] Draft evaluation protocol with baselines, metrics, confounds and pilot/sample-size rationale
- [ ] Critical seminar discussion and peer feedback in class
- [ ] Instructor feedback and necessary revisions
- [ ] Any required IRB determination/approval before human/real-sensitive-data collection
- [ ] Actual model evaluation and statistically interpreted results (planned research, not yet completed)

## References

- NIST AI RMF: https://airc.nist.gov/airmf-resources/airmf/5-sec-core/
- OWASP GenAI Security Project: https://genai.owasp.org/llm-top-10/
- Replit documented incident sources: see `ETHICS_CASE_STUDY_TH.md`
