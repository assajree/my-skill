# Universal AI Skill Hub (Master Repository)

คลังรวม Master Skills สำหรับจัดเก็บและแปลงนำไปติดตั้งใช้งานกับ AI Coding Assistants ต่างๆ ได้แก่ **Antigravity**, **Claude Code**, และ **ChatGPT (Codex / OpenAI)** 

โปรเจกต์นี้ใช้แนวคิด **Single Source of Truth** โดยเก็บ Master Definition ไว้ที่นี่เพียงที่เดียว และให้ AI แต่ละตัวทำหน้าที่อ่านข้อกำหนดใน [AGENTS.md](AGENTS.md) เพื่อแปลงและติดตั้ง (Install / Deploy) ลงใน Environment ของตัวเองได้ทันทีผ่าน Native File Operations

---

## 📁 โครงสร้างโปรเจกต์ (Project Structure)

```text
D:\me\skill/
├── AGENTS.md                 # คู่มือและคำสั่งสำหรับ AI ในการติดตั้ง/แปลง Skill และ Rule ไปยังแต่ละ Platform
├── README.md                 # เอกสารภาพรวมและวิธีใช้งาน
├── rules/                    # โฟลเดอร์เก็บ Master Rules / Global Preferences
│   ├── thai-communication.md # กฎการสื่อสารเป็นภาษาไทย (แผน, สรุป, Artifact)
│   ├── skill-hub-sync.md     # กฎ Auto-Sync Global Skills/Rules เข้า my-skill + commit & push อัตโนมัติ
│   ├── r36h-screenshots.md   # กฎระบุ path ภาพแคปหน้าจอบน R36H (/roms/00_screenshots/) สำหรับทุก session
│   └── ask-question-tool.md  # กฎบังคับเรียก ask_question tool จริงทุกครั้งใน /grill-me และคำถามแบบมีตัวเลือก
└── skills/                   # โฟลเดอร์เก็บ Master Skills
    ├── learn/
    │   └── SKILL.md          # Master Skill: สกัดบทเรียน/กฎเกณฑ์ อัปเดตลง AGENTS.md
    ├── grill-me/
    │   └── SKILL.md          # Master Skill: สัมภาษณ์และตีกรอบงานทีละข้อ พร้อมแนะนำคำตอบ
    ├── bedtime-poweroff/
    │   └── SKILL.md          # Master Skill: ปิดเครื่องนอนอย่างปลอดภัย (หน่วง 60 วิ หลังสรุป, ติดอะไรค่อยถามตอนเช้า)
    ├── phased-subagent-goal/
    │   └── SKILL.md          # Master Skill: Coordinator + 1 sequential subagent ต่อ Phase สำหรับ /goal ระยะยาว + Auto-Learn
    └── r36h-dialog-tui/
        └── SKILL.md          # Master Skill: มาตรฐานกลาง Native Linux dialog + gptokeyb TUI สำหรับทุกโปรเจกต์ R36H/R36S
```

---

## 🎯 Master Skills ในคลัง

| Skill Name | คำสั่งเรียกใช้ | คำอธิบาย |
| :--- | :--- | :--- |
| **`learn`** | `/learn` | วิเคราะห์บทสนทนา สกัดข้อผิดพลาดและบทเรียน นำเสนอและบันทึกลง `./AGENTS.md` ให้โดยอัตโนมัติ |
| **`grill-me`** | `/grill-me` | สัมภาษณ์เจาะลึกความต้องการทีละ 1 คำถาม พร้อมตัวเลือก `(Recommended)` และสรุป Action Plan |
| **`bedtime-poweroff`** | เรียกใช้เมื่อสั่งปิดเครื่องนอน | จบ/พักงานก่อนนอนโดยไม่แตะ Git อัตโนมัติ ถ้าติดอะไรให้สรุปคำถามไว้รอตอนเช้า แล้วตั้งปิดเครื่องหน่วง 60 วินาที (รองรับ Linux `systemd-run --user` และ Windows `shutdown /s /t 60`) |
| **`phased-subagent-goal`** | เรียกใช้กับ `/goal` หลาย Phase | แยก Main Agent เป็น Coordinator และสปอว์น `self` subagent ทีละ Phase แบบ sequential (fresh context ทุก Phase) พร้อม Fix-First regression, Direct Auto-Learn, Metric Stop Conditions และ Graceful Stop |
| **`r36h-dialog-tui`** | โหลดอัตโนมัติในงาน R36H TUI | มาตรฐานกลาง (Single Source of Truth) สำหรับ TUI บน R36H/R36S (`dialog` + `gptokeyb`, `A/B=OK`, `X/Y=BACK`, `ESCDELAY=10`, 2 ปุ่มล่าง `<OK>`/`<Exit>`, `--no-tags`, แถว `"Back"` ในเมนูย่อย) ใช้ร่วมกันทุกโปรเจกต์ |

---

## 📜 Master Rules / Global Preferences ในคลัง

| Rule Name | ไฟล์ต้นฉบับ | คำอธิบาย |
| :--- | :--- | :--- |
| **`thai-communication`** | [rules/thai-communication.md](rules/thai-communication.md) | กำหนดให้ AI ตอบโต้, เขียนแผน (`/plan`), สรุปผล (`/learn`), และ Artifacts เป็นภาษาไทย โดยคงโค้ด คำสั่ง CLI, comments และ git commits เป็นภาษาอังกฤษ |
| **`skill-hub-sync`** | [rules/skill-hub-sync.md](rules/skill-hub-sync.md) | Auto-sync ทุก Global Skill/Rule ที่สร้างหรืออัปเดตเข้า `/mnt/d/Project/my-skill` พร้อมอัปเดต `README.md` และ `git commit` + `git push origin master` อัตโนมัติ (เฉพาะ repo นี้เท่านั้น) |
| **`r36h-screenshots`** | [rules/r36h-screenshots.md](rules/r36h-screenshots.md) | ระบุ path ภาพแคปหน้าจอบนเครื่อง R36H (`/roms/00_screenshots/screenshot_YYYYMMDD_HHMMSS.png`) และวิธีดึงผ่าน SSH/SCP เพื่อให้ทุก session รู้ทันทีเมื่อผู้ใช้พูดถึง screenshot |
| **`ask-question-tool`** | [rules/ask-question-tool.md](rules/ask-question-tool.md) | บังคับเรียก `ask_question` tool จริงในเทิร์นเดียวกันทุกครั้งเมื่อใช้ `/grill-me` หรือถามคำถามแบบมีตัวเลือก |

---

## 🚀 วิธีการสั่งให้ AI ติดตั้ง Skill (How to Install)

เปิด Session กับ AI ตัวใดก็ได้ในโฟลเดอร์นี้ แล้วสั่งงานด้วยภาษาธรรมชาติ เช่น:

### 1. สั่งติดตั้งใน **Claude Code**
> *"ติดตั้ง skill `learn` และ `grill-me` ให้กับ Claude Code ในระดับ Global"*
- AI จะอ่าน `skills/<skill>/SKILL.md` และนำไปติดตั้งที่ `~/.claude/skills/<skill>/SKILL.md`

### 2. สั่งติดตั้งใน **Antigravity**
> *"ติดตั้ง skill `grill-me` ให้กับ Antigravity ในโปรเจกต์นี้ (Workspace level)"*
- AI จะนำไปวางที่ `.agents/skills/<skill>/SKILL.md` หรือ Global ที่ `~/.gemini/config/skills/<skill>/SKILL.md`

### 3. สั่งติดตั้งใน **ChatGPT / Codex / OpenAI**
> *"แปลงและติดตั้ง skill `learn` สำหรับ OpenAI Codex / ChatGPT"*
- AI จะแปลงเป็น System Instructions หรือ Custom Instructions / `.codex/instructions.md` ตามที่ระบุไว้ใน [AGENTS.md](AGENTS.md)
