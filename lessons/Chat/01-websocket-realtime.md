---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, real-time, websocket, networking]
prerequisites: [Chat/00-overview]
---

# WebSocket & Real-time Connections (กลยุทธ์การเชื่อมต่อแบบ Real-time)

---

## ปฐมนิเทศ (Orient)

โจทย์ "ออกแบบระบบ Chat" มักเริ่มจากคำถามว่า "จะส่งข้อความแบบ Real-time ได้อย่างไร" ตัวเลือกมีตั้งแต่ WebSocket ไปจนถึง gRPC ให้เลือก Protocol จาก **Trade-offs** ของเครือข่ายและต้นทุนทรัพยากร ไม่ใช่จากกระแสเทคโนโลยี

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณต้องออกแบบแอปแชทที่มีผู้ใช้พร้อมกัน (Concurrent Users) 1 ล้านคน โดยมีเงื่อนไขดังนี้
> 1. ผู้ใช้กระจายอยู่ทั่วโลก รวมถึงพื้นที่ที่อินเทอร์เน็ตไม่เสถียร (High packet loss)
> 2. ต้องประหยัดแบตเตอรี่โทรศัพท์ให้มากที่สุด (Strict battery optimization)
>
> **ข้อจำกัด:**
> - Server มีทรัพยากรจำกัด (RAM 16GB ต่อโหนด)
> - ต้องทำงานได้ตอนที่แอปถูกย้ายไปอยู่ใน Background
>
> **คำถาม:** คุณจะเลือกโปรโตคอลอะไร และมีกลยุทธ์ Reconnection อย่างไรให้ระบบนิ่งโดยไม่ผลาญแบตเตอรี่

**หยุดตรงนี้ก่อน** ลองคิดสัก 30 วินาทีว่าการถือสายค้างไว้ (Keep-alive) ตอนเน็ตไม่ดีส่งผลอะไรบ้าง

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
| :--- | :--- |
| "ใช้ WebSocket อย่างเดียวทุกกรณี" | [partial] **เสี่ยง** ในพื้นที่เน็ตไม่ดี WebSocket จะหลุดบ่อย ถ้า Reconnect ทันทีถี่ ๆ จะผลาญแบตเตอรี่ และสร้าง Thundering Herd ใส่ Server จนล่มซ้ำ |
| "ใช้ HTTP Polling" | [incorrect] **ไม่ไหว** ผู้ใช้ 1 ล้านคนเรียก API ทุก 2-3 วินาที Server จะล้มจาก Overhead ของ HTTP Headers และ TCP Handshakes |
| "WebSocket + Push Notification Fallback" | [correct] **ถูก** แยกการส่งแบบ Real-time (ตอน Active) ออกจากการประหยัดพลังงาน (ตอน Background) และเข้าใจว่า Protocol เดียวตอบทุกสภาวะไม่ได้ |

**ทำไมเหตุผลข้อนี้สำคัญ** เพราะ Connectivity เป็นทรัพยากรที่มีราคา การ Reconnect แต่ละครั้งกิน CPU, Memory และ Battery

---

## คำอธิบาย (Explain)

### 4 โปรโตคอลหลักสำหรับการสื่อสาร Real-time

| โปรโตคอล | Latency | ภาระ Server | ภาระแบตเตอรี่ | ข้อดี | สิ่งที่ต้องแลก (Trade-off) |
|:---|:---:|:---:|:---:|---|---|
| **WebSocket** | ต่ำที่สุด | สูง | ปานกลาง | Full-duplex, real-time | Stateful, Scale ยาก (Sticky Session) |
| **SSE** | ต่ำ | ปานกลาง | ต่ำ | ทำงานบน HTTP ปกติ, Auto-reconnect | รับข้อมูลได้ทางเดียว (Uni-directional) |
| **Long Polling** | สูง | สูงมาก | สูง | รองรับ Browser เก่า | สร้าง Connection ใหม่บ่อยมาก |
| **Push** | ปานกลาง | ต่ำ | ต่ำที่สุด | ทำงานได้แม้แอปปิด | คุม Latency ไม่ได้ (Best-effort) |

### WebSocket: ราคาที่ต้องจ่ายในระดับ OS

เมื่อ Scale ถึงระดับล้านสาย จะเจอปัญหาที่ Tutorial ส่วนใหญ่ไม่พูดถึง

1. **File Descriptors:** 1 Connection ใช้ 1 File Descriptor (ต้องปรับ `ulimit` ใน Linux)
2. **Memory Per Connection:** ต่อให้ไม่ได้ส่งข้อมูล Buffer ของ TCP stack ก็กิน RAM (ประมาณ 4KB-16KB ต่อสาย)
3. **Sticky Sessions:** เมื่อมี Server หลายตัว ต้องใช้ Redis Pub/Sub บอก Server ตัวอื่นว่า User ที่ต่ออยู่กับคุณได้รับข้อความแล้ว

การจัดการการเชื่อมต่อระดับล้านคนต้องใช้ Distributed Gateway ที่แยกส่วน Connection termination ออกจาก Business logic [source: Discord Engineering — How Discord Scaled Elixir to 5,000,000 Concurrent Users]

---

## ขยายความ (Extend)

### Connection Strategy: เมื่อไหร่ควรใช้อะไร

**1. Client กำลัง Active (Foreground):**
- ใช้ **WebSocket** เป็นหลัก
- ใช้ **Exponential Backoff** ตอน Reconnect (เช่น 1s, 2s, 4s, 8s...) เพื่อไม่ให้ Client รุมถล่ม Server

**2. Client อยู่ใน Background:**
- **ตัดสาย WebSocket ทันที** เพื่อคืนทรัพยากรให้ Server
- ใช้ **Push Notification** แจ้งเตือน และปลุกแอปให้มา Fetch ข้อมูลเฉพาะเมื่อจำเป็น

### กรณีศึกษา: สถาปัตยกรรมระบบแชทจริง

ในระบบจริงเราไม่ได้เขียน WebSocket Server เองทั้งหมด แต่ใช้แบบ Hybrid

- **Firebase Realtime DB:** ใช้กับ State ที่ต้อง Sync ทันที (Typing Indicators, Presence)
- **Google Pub/Sub:** ใช้เป็น Message Backbone ระหว่าง 19 Microservices
- **Trade-off:** ยอมจ่ายค่า Firebase รายเดือน เพื่อไม่ต้องดูแล Reconnection Logic และ Scaling ระดับ Low-level เอง

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไม "Exponential Backoff" จึงสำคัญกับระบบ Real-time ขนาดใหญ่
> 2. ถ้าต้องส่ง "ราคาหุ้น" ที่เปลี่ยนตลอดเวลา และ Client ไม่ต้องส่งอะไรกลับ ทำไม SSE อาจดีกว่า WebSocket

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **เพื่อป้องกัน Thundering Herd Problem** ถ้า Server ล่มแล้วกลับมาออนไลน์ แล้ว Client ล้านเครื่องพยายามเชื่อมต่อพร้อมกัน Server จะล่มอีกรอบ การสุ่มเวลาและค่อย ๆ เพิ่มระยะห่างช่วยกระจายโหลด
2. **เพราะ SSE ง่ายและเบากว่า** SSE ทำงานบน HTTP ปกติ ไม่ต้องทำ Protocol Upgrade และมี Native Reconnection ให้ในตัว Server จึงถือ State น้อยกว่า

</details>

---

## สะท้อนคิด (Reflect)

หากพรุ่งนี้ผู้ใช้ระบบของคุณเพิ่มขึ้น 10 เท่า กลยุทธ์การเชื่อมต่อที่ใช้อยู่จะพังตรงไหนก่อน และต้องจ่ายอะไรเพื่อแก้

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-presence-detection|การจัดการสถานะ Online/Offline เมื่อ WebSocket หลุด]]
- [[04-push-notifications|กลยุทธ์การส่ง Push Notification เมื่อไม่ได้เชื่อมต่อ WebSocket]]
- [Case Study: การจัดการ Thundering Herd ในระบบขนาดใหญ่](../../Architecture/thundering-herd.md)
