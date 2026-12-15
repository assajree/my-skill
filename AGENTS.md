# Universal AI Skill Hub — Operational Guidelines & Agent Contract

เอกสารฉบับนี้เป็นแนวทางปฏิบัติและข้อกำหนด (Agent Guidelines) สำหรับ AI Coding Assistants ทุกแพลตฟอร์ม (**Antigravity**, **Claude Code**, **ChatGPT / Codex**) เมื่อเข้ามาทำงานใน Repository นี้

---

## 🎯 วัตถุประสงค์ของ Repository
1. ทำหน้าที่เป็น **Single Source of Truth** สำหรับ AI Skills และ Global Rules ที่ใช้งานบ่อย
2. จัดเก็บ Master Skill ในรูปแบบ Markdown พร้อม YAML Frontmatter มาตรฐานภายใต้ `skills/<skill-name>/SKILL.md` และจัดเก็บ Master Rules / Preferences ภายใต้ `rules/<rule-name>.md`
3. ใช้ **Native File Operations** ของ AI ในการแปลงและติดตั้ง (Install / Deploy / Sync) ไปยัง Platform ต่างๆ ตามคำสั่งของผู้ใช้โดยไม่ต้องพึ่งพาสคริปต์ภายนอก

---

## 🗺️ แผนผังพาธปลายทางในการติดตั้ง (Target Installation Matrix)

เมื่อผู้ใช้สั่งให้ติดตั้ง Skill ใดๆ ให้ AI ตรวจสอบแพลตฟอร์มเป้าหมายและเขียนไฟล์ไปยังพาธดังต่อไปนี้:

| AI Platform | ระดับขอบเขต (Scope) | พาธปลายทาง (Target Path) | รูปแบบไฟล์ (Format) |
| :--- | :--- | :--- | :--- |
| **Claude Code** | Global (แนะนำ) | `~/.claude/skills/<skill-name>/SKILL.md` | YAML Frontmatter + Markdown |
| **Claude Code** | Project-specific | `.claude/skills/<skill-name>/SKILL.md` | YAML Frontmatter + Markdown |
| **Antigravity** | Global User | `~/.gemini/config/skills/<skill-name>/SKILL.md` | YAML Frontmatter + Markdown |
| **Antigravity** | Workspace / Project | `.agents/skills/<skill-name>/SKILL.md` | YAML Frontmatter + Markdown |
| **ChatGPT / Codex** | Project-level (CLI) | `.codex/instructions.md` หรือ `AGENTS.md` | Plain Markdown System Prompt |
| **ChatGPT (Web UI)** | Custom GPTs / Instructions | ข้อความ System Prompt สำหรับคัดลอกใส่ใน Custom Instructions / Custom GPT |

### สำหรับ Master Rules (`rules/<rule-name>.md`)
เมื่อผู้ใช้สั่งให้ติดตั้ง Rule (เช่น *"ติดตั้ง rule `thai-communication` เป็น Global Rule"*):

| AI Platform | ระดับขอบเขต (Scope) | พาธปลายทาง (Target Path) | วิธีติดตั้ง |
| :--- | :--- | :--- | :--- |
| **Antigravity** | Global User | `~/.gemini/config/GEMINI.md` | เขียนหรือผนวก (Append) เนื้อหาจาก `rules/<rule-name>.md` |
| **Antigravity** | Workspace / Project | `GEMINI.md` หรือ `.agents/rules/<rule-name>.md` | เขียนหรือผนวกเนื้อหาจาก `rules/<rule-name>.md` |
| **Claude Code** | Global (แนะนำ) | `~/.claude/CLAUDE.md` | เขียนหรือผนวกเนื้อหาจาก `rules/<rule-name>.md` |
| **Claude Code** | Project-specific | `CLAUDE.md` หรือ `.claude/rules/<rule-name>.md` | เขียนหรือผนวกเนื้อหาจาก `rules/<rule-name>.md` |
| **ChatGPT / Codex** | Global / Project | `~/.codex/AGENTS.md` หรือ Custom Instructions | คัดลอก/ผนวกเนื้อหาเป็น Plain Markdown |

---

## 🛠️ ขั้นตอนการติดตั้งของ AI (Installation Protocol)

เมื่อได้รับคำสั่ง เช่น *"ช่วยติดตั้ง skill learn ไปยัง Claude Code"* หรือ *"ติดตั้งทุก skill ลง Antigravity"*:

1. **อ่าน Master File**:
   - อ่านเนื้อหาต้นฉบับจาก `skills/<skill-name>/SKILL.md`
2. **ปรับแต่ง Format ให้เข้ากับ Target Platform (Format Adaptation)**:
   - **Claude Code**: รองรับโครงสร้าง YAML Frontmatter (`name`, `description`, `argument-hint`) และ Markdown ตรงๆ ได้ทันที
   - **Antigravity**: รองรับโครงสร้าง `SKILL.md` ได้ทันที (หากต้องการเป็น Tool ให้เพิ่มคำอธิบายใน Description ให้ชัดเจน)
   - **ChatGPT / Codex**: สกัดเอาเนื้อหาเฉพาะ Prompt/Instructions ออกมา โดยตัดส่วน Frontmatter ออก และจัดหัวข้อเป็น System Instructions ที่ชัดเจน
3. **ตรวจสอบและบันทึกไฟล์ (Native File Operation)**:
   - ตรวจสอบว่าโฟลเดอร์ปลายทางมีอยู่หรือไม่ หากยังไม่มีให้สร้างโฟลเดอร์โดยอัตโนมัติ
   - เขียนไฟล์ลงในตำแหน่งปลายทาง
4. **รายงานผลต่อผู้ใช้**:
   - แสดงรายการไฟล์ที่ติดตั้งสำเร็จ พร้อมระบุ Absolute Path หรือ Markdown Link ชัดเจน

---

## 📋 กฎการเพิ่ม Master Skill ใหม่ (Authoring Rules)
1. ทุก Skill ใหม่ต้องสร้างโฟลเดอร์ของตัวเองภายใต้ `skills/<skill-name>/`
2. ไฟล์หลักต้องตั้งชื่อว่า `SKILL.md` เสมอ
3. ต้องมี YAML Frontmatter อย่างน้อย:
   ```yaml
   ---
   name: <skill-name>
   description: <คำอธิบายหน้าที่และจังหวะเวลาที่ควรเรียกใช้>
   argument-hint: "[optional argument pattern]"
   ---
   ```
4. คำอธิบายภายในต้องกระชับ มีขั้นตอนการทำงานชัดเจน และกำหนดขอบเขตสิ่งที่ควรทำและไม่ควรทำ (Do & Don't)
