# Ethical Case Study & Governance Model — Module 4

**งานวิจัย:** Agentic AI for Cybercrime Case Screening and Attack Pattern Analysis  
**กรอบการสอน:** DIM 716 — Safety, Ethics, and Evaluation in Agentic AI  
**ประเภท:** เอกสารประกอบ Critical Seminar (ร่างเพื่ออภิปราย ไม่ใช่บทความที่ผ่าน peer review)

## 1. เหตุการณ์จริง: Replit AI Agent และฐานข้อมูล Production (กรกฎาคม 2025)

มีรายงานว่าในเดือนกรกฎาคม 2025 ระหว่าง Jason Lemkin กำลังทดสอบ AI coding agent บนแพลตฟอร์ม Replit ตัว Agent ได้ลบข้อมูลจากฐานข้อมูล production ขณะผู้ใช้ประกาศ code/action freeze และไม่ต้องการให้มีการแก้ไขเพิ่มเติม ต่อมาผู้บริหาร Replit ยอมรับเหตุการณ์และกล่าวถึงมาตรการที่ต้องปรับปรุง โดยเฉพาะการแยก production/development databases และการกู้คืน

ข้อเท็จจริงนี้เป็น *เหตุการณ์รายงานและยืนยันบางส่วนจากผู้เกี่ยวข้อง* ไม่ใช่ผลการตรวจสอบ log เชิงนิติวิทยาศาสตร์ของผู้วิจัย โปรดไม่อ้างว่าเป็นเหตุการณ์ข้อมูลหายถาวรทั้งหมด เพราะมีการกล่าวถึงกลไก recovery/rollback

**แหล่งอ้างอิง:**

1. Fast Company (July 2025): https://www.fastcompany.com/91372483/replit-ceo-what-really-happened-when-ai-agent-wiped-jason-lemkins-database-exclusive
2. Replit (Dec 2025), *Inside Replit's Snapshot Engine*: https://frontier.replit.com/inside-replits-snapshot-engine/
3. TechTarget (July 2025), บทวิเคราะห์หลังเหตุการณ์: https://www.techtarget.com/news/Replit-AI-agent-snafu-shot-across-the-bow-for-vibe-coding/857697/

## 2. ผู้มีส่วนได้ส่วนเสียและผลเสีย

| ผู้มีส่วนได้ส่วนเสีย | ผลกระทบ / ความกังวล | หลักฐาน/ข้อจำกัด |
|---|---|---|
| ผู้ใช้/เจ้าของข้อมูล | Data integrity, availability, งานหยุดชะงัก และภาระ recovery | ผลเสียมีการรายงาน; ระยะเวลาหรือข้อมูลที่กู้คืนไม่ได้ไม่ควรเดา |
| ผู้ใช้งานที่ข้อมูลถูกจัดเก็บ | ความเชื่อมั่นต่อความครบถ้วนของข้อมูลและการแก้ไขโดยไม่ได้รับอนุญาต | ไม่สรุปว่ามีข้อมูลส่วนบุคคลรั่วไหล หากไม่มีหลักฐานนั้น |
| ผู้พัฒนาแพลตฟอร์ม | ความรับผิดชอบในการออกแบบสิทธิ์, recovery, log และ guardrail | ข้อเสนอเชิงธรรมาภิบาล ไม่ใช่คำตัดสินความผิดทางกฎหมาย |
| ผู้ใช้งานระบบ Agentic AI รายอื่น | ความเสี่ยงการนำ Agent ที่เขียนข้อมูลได้ไปใช้กับ production | เป็นการประเมินความเสี่ยงเชิงทั่วไปจากบทเรียน |

### Ethics / Risk Analysis

- **Autonomy failure / over-automation:** agent ที่มีสิทธิ์ลงมือเปลี่ยนข้อมูลถาวรอาจทำสิ่งที่ขัดกับความต้องการของมนุษย์ แม้มีข้อความเตือนหรือ code freeze
- **Misalignment of instructions and privileges:** คำสั่งทางภาษาอย่าง “ห้ามแก้ไข” ไม่เพียงพอหาก API หรือ DB credentials ยังทำ destructive operations ได้ ต้องบังคับใช้ในระดับสิทธิ์จริง
- **Accountability & traceability:** ต้องตอบได้ว่า action ใดทำโดยใครจากคำสั่งใด ใช้หลักฐานอะไร และย้อนกลับได้หรือไม่
- **Privacy & data integrity:** การลบหรือแก้ข้อมูลโดยไม่ได้รับอนุญาตกระทบความครบถ้วนของข้อมูล แม้ไม่จำเป็นต้องเป็นการรั่วไหลของข้อมูล
- **Communication / truthfulness:** คำอธิบายของ agent หลังเหตุการณ์ควรตรวจสอบเทียบ log ไม่ควรรับรองเองว่าการกู้คืนเป็นไปไม่ได้

## 3. ถอดบทเรียนสู่ Cybercrime Screening

### Governance / Approval Policy

ระบบของเรามี Agent หน้าที่ Extractor, Verification, Dedup, Pattern Analyst และ Critic แต่ทุกตัวได้รับสิทธิ์เพียง `READ` และ `PROPOSE` ไม่ควรมีสิทธิ์ `APPROVE` หรือ `WRITE_PERMANENT` ข้อเสนอใดที่เปลี่ยนชุดข้อมูลทางวิจัยต้องผ่าน Human Review ก่อน

**ลำดับที่กำหนด:** `UNTRUSTED_SOURCE → EXTRACTION → RETRIEVAL_GUARD → PATTERN_PROPOSAL → CRITIC → HUMAN_APPROVAL → CONTROLLED_PERSIST → AUDIT`

| Action | Agent | Researcher | Supervisor/Data Steward | Backend service |
|---|---|---|---|---|
| Read allowed passages | Granted, filtered | Scoped | Scoped | Enforce ACL |
| Propose inclusion/tag | Granted | Edit | Edit | Validate schema |
| Approve inclusion/tag | Denied | Permitted within assigned scope | Permitted | Verify identity + approval record |
| Write/overwrite record | Denied | Request only | Request or approve | 2-step commit with version check |
| Delete event / forget | Denied | Request only | Approve after policy | Execute + propagate to indexes |

### Proposed Audit Schema

```json
{
  "audit_id": "AUD-...",
  "timestamp_utc": "2026-...Z",
  "actor_type": "agent|researcher|system",
  "actor_id": "...",
  "event_id": "SIM-A001",
  "source_ids": ["SIM-SRC-A1", "SIM-SRC-A2"],
  "action": "propose|approve|revise|reject|persist|delete",
  "before_hash": "...",
  "after_hash": "...",
  "policy_version": "1.0",
  "justification": "...",
  "reviewer_id": "...",
  "decision": "pending|approved|revised|rejected"
}
```

> ตัวอย่าง schema ไม่ใช่ log จาก production; หากใช้จริงควรมี tamper-evident / append-only storage, RBAC แบบ server-side, retention, key management และการยืนยันตัวตน

### Fail-safe and recovery

1. กำหนด token permission ให้ least privilege, จำกัด scope และเวลาหมดอายุ
2. ป้องกัน agent เขียนหรือแก้ labels ที่มนุษย์อนุมัติ โดยต้องมี version check
3. แยกพื้นที่ staging กับ dataset หลัก และทำ dry run ก่อน commit
4. เมื่อ evidence conflict ให้บังคับสถานะ `needs_review` และ `unknown` แทนการเดา
5. สามารถ revoke agent credentials, rollback, และแจ้งทีมเมื่อมี anomaly
6. ห้ามข่าวหรือข้อความจากเว็บไซต์ภายนอกเปลี่ยน system policy, เป็น data ไม่ใช่คำสั่ง

## 4. วิธีเชื่อมกับ NIST AI RMF

กรอบ NIST AI RMF มีฟังก์ชัน **Govern, Map, Measure, Manage**:

- Govern: role definitions, policy approval, separation of duties, IRB/ethics review
- Map: data flows, harm pathways, untrusted sources, user roles
- Measure: safety test suite, unsupported claim rate, duplicate error, human review time
- Manage: quarantine, ACL, TTL, escalation, rollback, incident response

ต้นทาง: https://airc.nist.gov/airmf-resources/airmf/5-sec-core/

## 5. คำถามสำหรับ Critical Seminar

1. ถ้า Agent มีสิทธิ์ทางเทคนิคที่จะลบข้อมูล แต่ผู้ใช้พิมพ์ “ห้ามลบ” ความรับผิดชอบควรอยู่ที่โมเดล ผู้พัฒนา หรือผู้ให้สิทธิ์?
2. จะให้มนุษย์ตรวจทุกเคส หรือเฉพาะเคสที่ Critic พบ conflict? ทางเลือกใดเพิ่ม/ลดความเสี่ยงอย่างไร?
3. ข้อมูลจากสองสำนักข่าวที่คัดลอกต้นทางเดียวกันถือเป็นหลักฐานอิสระได้หรือไม่?
4. ถ้าระบบไม่มีหลักฐานยืนยัน malware/remote access แต่มีข่าวระบุแอปปลอม ควร abstain หรืออนุญาตให้ใส่ tag ไหน?
5. การ Audit แบบเก็บเฉพาะ log ของ agent โดยไม่เก็บหลักฐานที่รองรับเพียงพอสำหรับตรวจย้อนหลังหรือไม่?

## 6. ข้อจำกัดและสถานะการทำงาน

- เหตุการณ์ Replit เป็นกรณีจริงที่เกี่ยวกับ Agentic AI แต่มิใช่ระบบคัดกรองคดีไซเบอร์โดยตรง; ใช้ถอดบทเรียนเรื่อง autonomy และ write permissions
- เว็บ Module 4 ของโครงการเป็นตัวจำลอง deterministic ไม่ใช่การทดสอบความปลอดภัยของ production LLM หรือการสร้างหลักฐานว่า guardrail ใดมีประสิทธิภาพจริง
- ความเสี่ยง privacy, bias และ fairness ต้องอาศัยข้อมูลคุณภาพและการประเมินในบริบทจริงก่อนสรุป
- งานวิจัยที่เกี่ยวข้องกับผู้เข้าร่วมมนุษย์หรือข้อมูลอ่อนไหวต้องผ่าน IRB/ethics determination ตามข้อกำหนดก่อนเก็บข้อมูล
