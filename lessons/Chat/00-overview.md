---
verified: false
contentType: overview
level: senior
status: polished
tags: [chat-exp, system-design, chat]
---

# Chat System Design: ซีรีส์การออกแบบระบบแชท

---

## ปฐมนิเทศ (Orient)

"ออกแบบระบบ WhatsApp / LINE / Messenger" เป็นโจทย์ System Design ที่ถูกใช้บ่อยมาก เพราะมันรวมหลายเรื่องของ Distributed Systems ไว้ด้วยกัน ได้แก่ **Real-time Connectivity**, **Data Consistency**, **Horizontal Scaling** และ **Efficient Storage** [source: Slack Engineering — Scaling Slack’s Real-time Messaging]

ซีรีส์นี้มี **6 บทเรียน** เขียนจากประสบการณ์สร้าง **ระบบแชทจริง** (19 Microservices บน Google Pub/Sub, MongoDB และ Firebase) ทุกบทใช้ **Learning Loop** ให้คุณลองคิดเองก่อน แล้วค่อยดูทฤษฎีและวิธีใช้จริง บทละประมาณ 5-10 นาที

---

## แผนผังการเรียนรู้ (Roadmap)

```mermaid
graph TD
  C00[Chat Overview] --> C01[WebSocket & Real-time]
  C00 --> C02[Presence Detection]
  C01 --> C03[Message Ordering]
  C02 --> C03
  C03 --> C05[Read Receipts & Typing]
  C00 --> C04[Push Notifications]
  C03 --> C06[Message Storage]
  C04 --> C06
```

### Path A: Connection Layer (การเชื่อมต่อ) → บทเรียนที่ 1, 2, 4

WebSocket/SSE, Presence Detection และ Push Notifications เรียนวิธีทำให้ Server ส่งข้อมูลหา Client ได้ทันที แม้แอปจะปิดอยู่

### Path B: Data Layer (ชั้นข้อมูล) → บทเรียนที่ 3, 5, 6

Message Ordering, Read Receipts และ Storage & Pagination เรียนวิธีให้ข้อความถูกต้อง ครบ และค้นหาได้ แม้ข้อมูลโตถึงระดับพันล้านแถว

---

## รายชื่อบทเรียนทั้งหมด (Lesson List)

| # | หัวข้อบทเรียน | ประเด็นสำคัญในการสัมภาษณ์ (Interview Focus) |
|:---:|---|---|
| 1 | [[01-websocket-realtime\|WebSocket & Real-time]] |"WebSocket vs SSE vs Long Polling: เลือกใช้อย่างไรให้คุ้มค่า?" |
| 2 | [[02-presence-detection\|Presence Detection]] |"การออกแบบสถานะ Online/Offline สำหรับผู้ใช้ 100 ล้านคน" |
| 3 | [[03-message-ordering-delivery\|Message Ordering]] |"At-least-once vs Exactly-once: ระบบแชทควรจบที่ตรงไหน?" |
| 4 | [[04-push-notifications\|Push Notifications]] |"กลยุทธ์การส่ง Push: เมื่อไหร่ควรเตือน และเมื่อไหร่ควรเงียบ?" |
| 5 | [[05-read-receipts-typing\|Read Receipts & Typing]] |"Write Amplification: ปัญหาเบื้องหลังฟีเจอร์ 'อ่านแล้ว'" |
| 6 | [[06-chat-message-storage\|Message Storage]] |"ทำไม OFFSET ถึงใช้ไม่ได้ที่ 1 พันล้านแถว และ Cursor คือคำตอบ" |

---

## อ้างอิงจากสถาปัตยกรรมจริง

ทุกบทอ้างอิงระบบแชทจริง เป็นระบบ Customer Support แบบ Multi-channel ที่รองรับ Facebook, LINE และ Marketplace ต่าง ๆ องค์ประกอบหลักคือ

- **19 Microservices** ทำงานร่วมกันผ่าน Google Cloud Pub/Sub
- **Hybrid Storage:** MongoDB (Messages), PostgreSQL (Analytics), Redis (Cache) และ Firebase (Real-time State)
- **AI Integration:** ระบบจัดการตั๋วอัตโนมัติด้วย Agentic AI Engine

---

## พร้อมแล้วหรือยัง?

เริ่มบทแรกได้ที่นี่: [[01-websocket-realtime|บทที่ 1: WebSocket & Real-time Connections]]
