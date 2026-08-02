# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## สถานะของ repository

ปัจจุบัน repository นี้เป็น **Obsidian documentation vault เท่านั้น** — ยังไม่มีโค้ดแอปพลิเคชัน ไม่มี package manifest และยังไม่มีเครื่องมือ build/lint/test ใดๆ โฟลเดอร์ `docs/` เก็บเอกสารวางแผนและกระบวนการทำงานของโปรเจกต์ชื่อ "my-coffee-store" ห้ามสมมติคำสั่ง build/test ขึ้นมาเอง เมื่อมีการเพิ่มโค้ดจริงในอนาคต ให้อัปเดตไฟล์นี้ด้วยคำสั่งที่ใช้งานได้จริง

เนื้อหาเอกสารทั้งหมดเขียนเป็น**ภาษาไทย**

## โครงสร้างและ workflow ของ vault

โฟลเดอร์ `docs/` ถูกจัดเป็น pipeline ที่ผลลัพธ์ของแต่ละ stage จะถูกส่งต่อไปยัง stage ถัดไป แต่ละโฟลเดอร์ย่อยมีไฟล์ `index.md` อธิบายจุดประสงค์ของตัวเอง และเชื่อมโยง (ผ่าน Obsidian `[[wikilinks]]`) ไปยัง stage ที่อยู่ติดกัน:

```
01-requirements   → 02-design        → 03-testing          → 04-retrospectives
  01-spec              01-prototypes     01-test-plan
  02-plan               02-technical      02-test-result
  03-task
                                                    05-log (บันทึกตามลำดับเวลา อ้างอิงได้จากทุก stage)
                    00-archived (เอกสารที่เลิกใช้แล้วจาก stage ใดก็ได้)
```

- **01-requirements**: ต้นทาง (source of truth) ของความต้องการโปรเจกต์ แบ่งเป็น `01-spec` (ข้อกำหนด/ขอบเขต), `02-plan` (roadmap/milestone), `03-task` (งานย่อยที่ลงมือทำได้จริง)
- **02-design**: `01-prototypes` (wireframe/UI-UX, user flow) ป้อนเข้าสู่ `02-technical` (architecture, database schema, API design) — พิมพ์เขียวที่ใช้เมื่อเริ่มพัฒนาจริง
- **03-testing**: `01-test-plan` (test case ที่เตรียมไว้ล่วงหน้า) และ `02-test-result` (ผล pass/fail จริงและบั๊กที่พบ)
- **04-retrospectives**: บทเรียนที่ได้หลังจบแต่ละ phase/sprint/milestone โดยอ้างอิงจาก `03-testing/02-test-result` และ `05-log`
- **05-log**: changelog และ decision log เรียงตามลำดับเวลา ใช้อ้างอิงโดย retrospectives หรือเมื่อต้องย้อนดูว่าทำไมถึงตัดสินใจแบบนั้น
- **00-archived**: เอกสารที่เลิกใช้แล้ว/ถูกแทนที่จาก stage ใดก็ได้ **ห้ามลบเอกสารออกจาก vault โดยตรง** — ให้ย้ายมาไว้ที่ `00-archived` แทน เพื่อรักษาประวัติการตัดสินใจ

เมื่อได้รับคำขอให้เพิ่มหรือแก้ไขเอกสาร ให้วางไว้ใน stage ที่ตรงกับจุดประสงค์ (spec vs. plan vs. task, prototype vs. technical design, test plan vs. test result) และควรเชื่อมโยง (link) ไปยังเอกสารที่เกี่ยวข้องใน stage ข้างเคียง แทนการคัดลอกเนื้อหาซ้ำ

## เครื่องมือช่วยงาน requirement

- Skill `/create-requirement` (`.claude/skills/create-requirement/SKILL.md`): แปลง requirement ดิบจากผู้ใช้เป็นเอกสาร spec ที่ `docs/01-requirements/01-spec/`, อัปเดต `docs/01-requirements/backlog.md`, และบันทึก log ที่ `docs/05-log/`
- Subagent `requirement-analyst` (`.claude/agents/requirement-analyst.md`): วิเคราะห์ว่า requirement ดิบควรสร้างเอกสารใหม่หรือควรปรับปรุงเอกสารเดิม ถูกเรียกใช้โดย skill ด้านบนเมื่อมีการอ้างอิงเอกสารที่มีอยู่แล้ว
