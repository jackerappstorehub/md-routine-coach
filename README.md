# MD Routine Coach 🧑‍🏫

**โค้ชสอนเขียนไฟล์ Markdown, รูทีน และโหลดสกิลจาก GitHub ผ่านช่องแชท AI (ไทย / English)**

An interactive skill that coaches you, step by step inside any AI chat, to write Markdown files for AI, set up routines, and find skills on GitHub.

---

## ทำอะไรได้บ้าง / What it does

| เมนู / Menu | ไทย | English |
|---|---|---|
| 1 | เขียนไฟล์ Markdown 6 ประเภท: SKILL.md, CLAUDE.md/AGENTS.md, MEMORY.md, README.md, PROMPT.md/SPEC.md, agents | Write 6 kinds of Markdown files for AI |
| 2 | เขียนรูทีน ให้ AI ทำงานซ้ำตามเวลา และผูกกับสกิลได้ | Write routines (scheduled tasks), optionally linked to a skill |
| 3 | ค้นหาสกิลยอดนิยมบน GitHub หรือใส่ชื่อหรือลิงก์เอง แล้วตรวจความปลอดภัยก่อนติดตั้ง | Find popular skills on GitHub, safety-check them, then install |

ย้อนกลับได้ทุกจุด / Go back at any step: `เมนู` / `menu` / `0` · `ย้อน` / `back` · `เริ่มใหม่` / `restart` · `จบ` / `end`

---

## วิธีใช้ / How to use

### แบบที่ 1: วางในแชท (ง่ายที่สุด) / Option 1: Paste into chat (easiest)
1. เปิดไฟล์ [`SKILL.md`](./SKILL.md) แล้วกด **Raw** / Open `SKILL.md` and click **Raw**
2. คัดลอกทั้งหมด / Copy everything
3. วางในแชท AI ของคุณ (Claude, ChatGPT, Gemini ฯลฯ) แล้วกดส่ง / Paste into your AI chat and send
4. เลือกเมนูได้เลย / Pick a menu option

### แบบที่ 2: ติดตั้งเป็นสกิลใน Claude / Option 2: Install as a Claude skill
- **Claude Code:**
  ```bash
  npx skills add jackerappstorehub/md-routine-coach
  ```
  หรือคัดลอกโฟลเดอร์ไปไว้ที่ / or copy the folder to `~/.claude/skills/md-routine-coach/`
- **แอป Claude / Claude app:** กดปุ่มเขียว **Code** แล้วเลือก **Download ZIP** จากนั้นอัปโหลดในหน้าตั้งค่าสกิล / Click **Code** → **Download ZIP**, then upload it in the skills settings

---

## ตัวอย่าง / Example

```
คุณ: (วาง SKILL.md)
AI:  สวัสดีครับ 👋 วันนี้อยากทำอะไรครับ?
     1. เขียนไฟล์ Markdown  2. เขียนรูทีน  3. หาหรือโหลดสกิลจาก GitHub
คุณ: 1
AI:  เลือกประเภทไฟล์ครับ ... 1. SKILL.md ...
```

## License

MIT
