# 🐱🍊 แมวส้ม Router AI Free

> **ใช้ AI ฟรีถาวร — ไม่ต้องจ่ายเงินซักบาท**

ตัวกลางที่รวม AI ฟรีจากหลายๆ ที่มาไว้ที่เดียว สลับอัตโนมัติเมื่อตัวไหนหมดโควต้า ใช้ได้กับ OpenClaw, ChatGPT-like apps, หรือโปรแกรมอะไรก็ได้ที่รองรับ OpenAI API

---

## 📋 สิ่งที่ต้องมีก่อนติดตั้ง

| โปรแกรม | ต้องมีไหม | ดาวน์โหลด |
|---------|-----------|-----------|
| 🐳 **Docker Desktop** | ✅ ต้องมี | [ดาวน์โหลด Docker](https://www.docker.com/products/docker-desktop/) |

> 💡 **ยังไม่มี Docker?** ไม่เป็นไร! setup script จะเช็คให้แล้วบอกวิธีติดตั้งเอง

---

## ✨ ทำอะไรได้บ้าง

- 🔄 **สลับ AI อัตโนมัติ** — Groq หมด → ไป MiMo → ไป Cerebras ไม่ต้องทำเอง
- 🧠 **จำคำถามได้** — เรียนรู้ว่าคำถามแบบไหนใช้ AI ตัวไหนตอบดีที่สุด
- ⚡ **เร็ว** — Groq ตอบ 300ms, MiMo ภาษาไทยดีมาก
- 👁️ **ดูรูปได้** — ส่งรูปมา → ระบบเลือก AI ที่วิเคราะห์รูปได้ให้อัตโนมัติ
- 💰 **ไม่เสียเงิน** — ใช้ Free Tier ของแต่ละที่รวมกัน
- 🇹🇭 **ภาษาไทย** — UI ไทยทั้งหมด เข้าใจง่าย

---

## 🤖 AI ฟรีที่รองรับ

| AI | ทำไมดี | ฟรีแค่ไหน |
|---|---|---|
| **🐱 MiMo (Xiaomi)** | ภาษาไทยดีเยี่ยม! | Free tier |
| **⚡ Groq** | เร็วที่สุด (300ms) | 30 ครั้ง/นาที, 14,400/วัน |
| **🚀 Cerebras** | เร็วมาก | 30 ครั้ง/นาที |
| **♾️ SambaNova** | ไม่จำกัด | แค่ rate limit |
| **🌐 OpenRouter** | โมเดลฟรีเพียบ | ฟรีถาวร |
| **🟢 NVIDIA** | โมเดล Llama | 1,000 ครั้งฟรี |
| **🔵 Together AI** | $5 เครดิตฟรี | $5 ฟรี |
| **🟣 Mistral** | Mistral models | ฟรี |
| **🟠 DeepInfra** | Llama 8B | ฟรี |
| **🟡 Cohere** | Command-R | Trial |

---

## 🚀 วิธีติดตั้ง (ง่ายมาก!)

### ขั้นตอน

```bash
# 1. แตกไฟล์ zip
# 2. เข้าโฟลเดอร์ แมวส้ม-router

# 3. รัน setup script
# macOS / Linux:
chmod +x setup-thai.sh
./setup-thai.sh

# Windows:
setup-thai.bat
```

> 💡 setup script จะเช็คให้เองว่ามี Docker หรือยัง ถ้าไม่มีจะบอกลิ้งก์ดาวน์โหลดให้เลย!

**เสร็จ!** 🎉 เปิด http://127.0.0.1:8899 ได้เลย

---

## 🔑 ใส่ API Key (สมัครฟรี!)

### แนะนำสมัคร 3 ที่นี้ก่อน (ใช้เวลา 2 นาที):

| ที่ | ลิงก์สมัคร | ทำไมต้องสมัคร |
|---|---|---|
| **Groq** | [console.groq.com/keys](https://console.groq.com/keys) | เร็วสุดๆ |
| **OpenRouter** | [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) | มีโมเดลฟรีเยอะ |
| **Cerebras** | [cloud.cerebras.ai](https://cloud.cerebras.ai) | เร็วมากเหมือนกัน |

ใส่ Key ได้ 2 ทาง:
1. **Dashboard** → http://127.0.0.1:8899 → แท็บ "ใส่ API Key"
2. **แก้ไฟล์** → เปิด `api_keys.json` แล้วใส่

---

## 🔌 ใช้กับ OpenClaw

ดูคู่มือฉบับเต็ม: [OPENCLAW-SETUP.md](OPENCLAW-SETUP.md)

### ตั้งค่าสั้นๆ:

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

### เลือก AI ที่ชอบ
- `groq/llama-3.3-70b-versatile` — ⭐ **แนะนำสำหรับ OpenClaw** (เร็ว, tool calling ได้)
- `mimo/mimo-v2-flash` — MiMo (ภาษาไทยดี)
- `groq/llama-3.1-8b-instant` — Groq ตัวเล็ก (เร็วมาก)
- `auto` — สลับอัตโนมัติ (ทดลองใช้ แต่ tool calling ไม่เสถียร)

---

## 📊 หน้าตา Dashboard

เปิด http://127.0.0.1:8899 จะเห็น:

- 🏠 **หน้าแรก** — ดูสถิติ, AI ที่ใช้ได้, บันทึกการใช้งาน
- 🔑 **ใส่ API Key** — ใส่/ลบ/ทดสอบ Key
- 🧪 **ทดสอบ** — ดูว่า Key แต่ละที่ใช้ได้จริงไหม
- 🧠 **AI วิเคราะห์** — ดูว่าระบบเรียนรู้อะไรบ้าง
- ⚙️ **ตั้งค่า** — ปรับแต่ง System Prompt, โหมดการทำงาน

---

## 🏗️ โครงสร้าง

```
🐱🍊 แมวส้ม Router AI Free
│
├── proxy.py           ← ตัวหลัก รับ-ส่ง AI requests
├── providers.json     ← รายชื่อ AI ทั้งหมด
├── api_keys.json      ← API Key ของคุณ (ไม่ส่งให้ใคร)
├── docker-compose.yml ← สั่งรันด้วย Docker
├── Dockerfile         ← สร้าง image สำหรับ proxy
│
├── web/               ← Dashboard (หน้าเว็บ)
├── setup-thai.bat     ← ติดตั้ง Windows
├── setup-thai.sh      ← ติดตั้ง Mac/Linux
└── OPENCLAW-SETUP.md  ← คู่มือตั้งค่า OpenClaw
```

---

## 🛡️ ปลอดภัยไหม?

✅ **ปลอดภัย** — รันบนเครื่องคุณ ไม่ส่งข้อมูลให้ใคร

- ไม่มี tracking / analytics
- API Key เก็บเฉพาะเครื่องคุณ
- โค้ดเปิดทั้งหมด (MIT License)
- สิ่งเดียวที่ออกจากเครื่อง = คำถามที่ส่งให้ AI (ซึ่งต้องทำอยู่แล้ว)

---

## 📝 License

MIT — ใช้ฟรี แก้ไขได้ แจกต่อได้
