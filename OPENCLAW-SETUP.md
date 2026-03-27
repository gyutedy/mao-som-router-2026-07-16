# 🔌 ตั้งค่า OpenClaw ใช้ แมวส้ม Router AI Free

## ✅ สิ่งที่ต้องมีก่อน

| โปรแกรม | ต้องมีไหม | ลิ้งก์ดาวน์โหลด |
|---------|-----------|----------------|
| **Docker Desktop** | ✅ ต้องมี | [ดาวน์โหลด](https://www.docker.com/products/docker-desktop/) |
| **OpenClaw** | ✅ ต้องมี | [คู่มือติดตั้ง](https://docs.openclaw.ai) |

### ตรวจสอบว่า Docker พร้อมใช้
```bash
docker --version          # ควรแสดงเวอร์ชั่น
docker info               # ควรไม่ error
```

---

## 🚀 วิธีติดตั้ง (Step by Step)

### Step 1: รัน แมวส้ม Router

```bash
# เข้าโฟลเดอร์ที่แตกไฟล์มา
cd แมวส้ม-router

# รัน setup script (เช็คทุกอย่างให้อัตโนมัติ)
# macOS / Linux:
chmod +x setup-thai.sh
./setup-thai.sh

# Windows:
setup-thai.bat
```

### Step 2: สมัคร API Key ฟรี (อย่างน้อย 1 ที่)

| ที่ | ลิ้งก์สมัคร | ทำไมแนะนำ | เวลาสมัคร |
|---|---|---|---|
| **⚡ Groq** | [console.groq.com/keys](https://console.groq.com/keys) | เร็วสุด 300ms | ~1 นาที |
| **🌐 OpenRouter** | [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) | มีโมเดลฟรีเพียบ | ~1 นาที |
| **🚀 Cerebras** | [cloud.cerebras.ai](https://cloud.cerebras.ai) | เร็วมากเหมือนกัน | ~2 นาที |

**วิธีใส่ Key:**
- เปิด Dashboard → http://127.0.0.1:8899
- ไปแท็บ "ใส่ API Key"
- วาง Key แล้วกด "บันทึก + ทดสอบ"

### Step 3: ตั้งค่า OpenClaw

เปิดไฟล์ config ของ OpenClaw:

```bash
# macOS / Linux:
nano ~/.openclaw/openclaw.json

# Windows:
notepad %USERPROFILE%\.openclaw\openclaw.json
```

เพิ่ม/แก้ไขส่วน `llm`:

```json
{
  "llm": {
    "provider": "openai",
    "baseUrl": "http://127.0.0.1:8900/v1",
    "apiKey": "any",
    "model": "groq/llama-3.3-70b-versatile"
  }
}
```

### Step 4: รีสตาร์ท OpenClaw

```bash
openclaw gateway restart
```

---

## 🎯 เลือก Model ตามต้องการ

| Model | ข้อดี | ข้อเสีย | เหมาะกับ |
|-------|--------|---------|----------|
| `groq/llama-3.3-70b-versatile` | เร็วสุด, tool calling ได้ | context 128K | **แนะนำสำหรับ OpenClaw** |
| `groq/llama-3.1-8b-instant` | เร็วกว่า | ฉลาดน้อยกว่า | chat สั้นๆ |
| `mimo/mimo-v2-flash` | ภาษาไทยดีมาก | ต้องสมัคร MiMo | คุยภาษาไทย |
| `openrouter/xiaomi/mimo-v2-flash:free` | ฟรี, ภาษาไทยดี | ช้ากว่า Groq | ภาษาไทย + ฟรี |
| `auto` | สลับอัตโนมัติ | tool calling ไม่เสถียร | ทดลองใช้ |

---

## 🛠️ คำสั่งที่มีประโยชน์

```bash
# ดู log สด
docker compose logs -f proxy

# หยุดระบบ
docker compose down

# เริ่มใหม่
docker compose up -d

# รีเซ็ตข้อมูลที่เรียนรู้
rm -rf data/skill_db.json data/routing_patterns.json

# ทดสอบ API ตรงๆ
curl http://127.0.0.1:8900/v1/models
```

---

## 🔧 แก้ปัญหาเบื้องต้น

### "Connection refused" เมื่อ OpenClaw เชื่อมต่อ
```bash
# ตรวจสอบว่า proxy ทำงานอยู่
docker compose ps
# ถ้าไม่เจอ container → รัน docker compose up -d
```

### "No API key" error
```bash
# ตรวจสอบ key
curl http://127.0.0.1:8900/v1/keys
# ถ้าว่าง → ใส่ key ผ่าน Dashboard http://127.0.0.1:8899
```

### OpenClaw ไม่ตอบ / tool calling ไม่ทำงาน
- ตรวจสอบว่าใช้ `groq/llama-3.3-70b-versatile` ไม่ใช่ `auto`
- `auto` mode จะลบ tools ออก → OpenClaw ทำงานไม่ครบ

### พอร์ต 8899 หรือ 8900 ชนกับโปรแกรมอื่น
```bash
# ดูว่าใครใช้พอร์ตอยู่
lsof -i :8899    # macOS/Linux
netstat -ano | findstr :8899   # Windows

# ถ้าต้องการเปลี่ยนพอร์ต แก้ docker-compose.yml
```

---

## 📊 Dashboard

เปิด http://127.0.0.1:8899 จะเห็น:

- 🏠 **หน้าแรก** — สถิติ, AI ที่ใช้ได้, บันทึกการใช้งาน
- 🔑 **ใส่ API Key** — จัดการ API key ทุกที่
- 🧪 **ทดสอบ** — ดูว่า key แต่ละที่ใช้ได้จริงไหม
- 🧠 **AI วิเคราะห์** — ดูว่าระบบเรียนรู้อะไรบ้าง (Skill Engine)
- ⚙️ **ตั้งค่า** — ปรับ System Prompt, โหมดการทำงาน

---

## 🛡️ ความปลอดภัย

- ✅ รันบนเครื่องคุณ 100% — ไม่ส่งข้อมูลให้ใคร
- ✅ API Key เก็บเฉพาะใน `api_keys.json` บนเครื่องคุณ
- ✅ โค้ดเปิดทั้งหมด (MIT License)
- ✅ `.gitignore` กันไม่ให้เผลอ commit key
