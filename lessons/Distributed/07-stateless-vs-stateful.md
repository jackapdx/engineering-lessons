---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, distributed-systems, architecture]
prerequisites: [distributed/04-spof]
next: [distributed/08-multi-tenant]
---

# Stateless VS Stateful (ระบบไร้สถานะ vs ระบบมีสถานะ)

---

## ปฐมนิเทศ (Orient)

ระบบที่ Scale แบบ Horizontal ได้ต้องออกแบบให้เป็น **Stateless** ให้มากที่สุด แต่เราหนี **State** ไม่พ้นทั้งหมด เช่น ฐานข้อมูลหรือระบบแชทแบบ Real-time บทนี้ช่วยแยกว่าส่วนไหนควรเป็น Stateless เพื่อให้ขยายระบบง่าย และส่วนไหนต้องยอมเป็น Stateful เพื่อประสิทธิภาพ

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ **Shopping Cart** ให้เว็บ E-commerce ขนาดใหญ่ที่มีผู้ใช้หลักล้านคน ทีมเถียงกันเรื่องที่เก็บสินค้าในตะกร้า:
> 1. เก็บใน **Memory ของ Web Server** โดยตรง (เร็วมาก)
> 2. เก็บใน **Redis** (Stateless server, Stateful storage)
> 3. เก็บใน **Signed Cookie/JWT** ที่ Client (ไม่ต้องมี Server storage เลย)
>
> **คำถาม:** วัน Black Friday Traffic พุ่งขึ้น 10 เท่า และคุณต้องเพิ่ม Web Server จาก 2 เครื่องเป็น 20 เครื่อง "ทันที" โดยที่ของในตะกร้าผู้ใช้ต้องไม่หาย คุณจะเลือกวิธีไหน และวิธีนั้นมีข้อเสีย (Trade-off) อะไร

**หยุดตรงนี้ก่อน** ลองนึกดูว่าถ้า Server เครื่องที่ผู้ใช้คนนั้นต่ออยู่ตายขึ้นมา ข้อมูลจะยังอยู่ไหม

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "เก็บใน Memory ของ Server" | [incorrect] **เสี่ยงมาก** ถ้า Load Balancer ส่งผู้ใช้ไปเครื่องอื่น หรือเครื่องนั้น Restart ข้อมูลจะหายทันที (Stateful logic ที่ Scale ยาก) |
| "เก็บใน Signed Cookie/JWT" | [partial] **เกือบถูก** Server เป็น Stateless สมบูรณ์ แต่ถ้าเก็บใน Cookie จะติดขีดจำกัดของ Browser ที่ราว 4KB ต่อ Cookie (เป็นขีดจำกัดของ Cookie ไม่ใช่ของ JWT) และมีความเสี่ยงด้านความปลอดภัยถ้าต้องเก็บข้อมูลเยอะ |
| "เก็บใน Redis" | [correct] **ถูก** นี่คือแนวทาง **Stateless App with External State** Server แต่ละเครื่องไม่มีสถานะของตัวเอง จึงสลับเครื่องไปมาได้โดยข้อมูลไม่หาย |

**ทำไมหลายคนพลาด** เพราะคิดถึงแต่ความเร็ว (In-memory latency) แล้วลืมเรื่องความยืดหยุ่น (Elasticity) ของระบบกระจายตัว

---

### คำอธิบาย (Explain)

การเลือกระหว่าง Stateless กับ Stateful เป็นรากฐานของโครงสร้างระบบ มีผลโดยตรงต่อ Scalability และความซับซ้อนในการดูแล [source: Microsoft Azure Architecture Center — Stateless vs. Stateful]

### 1. Stateless (ไร้สถานะ)

Server แต่ละเครื่อง **"ไม่จำ"** อะไรเกี่ยวกับ Request ก่อนหน้า ทุก Request ต้องมีข้อมูลครบในตัวเอง หรือไปดึงจากแหล่งเก็บข้อมูลกลาง (Centralized Store)

- **ข้อดี:** Scale ง่ายมาก (Horizontal Scaling), ทำ Load Balancing ง่าย (Round Robin ได้เลย), ทนทาน (Fault Tolerant) เพราะเครื่องไหนตายก็แทนกันได้
- **ตัวอย่าง:** REST API ที่ใช้ JWT, ระบบคำนวณภาษี, Web Server ทั่วไป

### 2. Stateful (มีสถานะ)

Server **"จำ"** ข้อมูลของผู้ใช้ไว้ในตัวเอง (In-process/In-memory) การคุยครั้งต่อไปต้องไปที่ Server "เครื่องเดิม" เท่านั้น

- **ข้อดี:** ประสิทธิภาพสูง Latency ต่ำที่สุดเพราะไม่ต้องคุยกับ DB หรือ Network และเหมาะกับงานที่ต้องคุยต่อเนื่องตลอด
- **ตัวอย่าง:** ฐานข้อมูล (PostgreSQL), ระบบแชท (WebSockets), ระบบเกมออนไลน์

### ตารางเปรียบเทียบเชิงลึก

| หัวข้อเปรียบเทียบ | Stateless | Stateful |
|:---|:---|:---|
| **การขยายระบบ (Scaling)** | ง่ายมาก (แค่เพิ่มเครื่อง) | ยาก (ต้องจัดการ Data Consistency) |
| **การกระจายโหลด** | ใช้ Load Balancer แบบทั่วไปได้ | ต้องใช้ **Sticky Sessions** (Session Affinity) |
| **ความทนทาน (Resilience)** | สูงมาก เครื่องแทนกันได้หมด | ต่ำ เครื่องตายข้อมูลในตัวหายทันที |
| **ความซับซ้อน** | โค้ดง่าย แต่ต้องจัดการที่เก็บข้อมูลกลาง | โค้ดซับซ้อน (Concurrency, Locks) |

---

## ขยายความ (Extend)

### เมื่อไหร่ที่หนี Stateful ไม่พ้น

ในระบบใหญ่ เรามักทำแอปเป็น Stateless แล้วใช้ **Stateful Infrastructure** มาช่วย:

- **Distributed Caching (Redis/Memcached):** แชร์สถานะระหว่าง Stateless Server
- **WebSocket Management:** เมื่อผู้ใช้ต่อ Socket กับ Server A แล้ว Server B จะไม่รู้เรื่อง วิธีแก้คือใช้ **Pub/Sub (Redis)** กระจายข้อความข้ามเครื่อง
- **StatefulSets ใน Kubernetes:** ถ้าต้องรัน Database หรือ Kafka บน K8s ให้ใช้ StatefulSet เพื่อให้ Pod ได้ "ชื่อเดิม" และ "Storage เดิม" เสมอ แม้ถูกย้ายไปรันบน Node อื่น

### กลยุทธ์ Sticky Sessions (Session Affinity)

ถ้าจำเป็นต้องใช้ Stateful (เช่น แอปเก่าที่แก้ไม่ได้) Load Balancer ต้องจำว่า IP นี้ต้องไปที่ Server เครื่องเดิมเสมอ

- **ข้อเสีย:** ถ้า Server เครื่องนั้นเป็นคอขวด (Hot Spot) จะกระจายโหลดไปเครื่องอื่นไม่ได้เลย จนกว่า Session จะหมดอายุ

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าใช้ JWT ทำ Authentication ระบบนั้นเป็น Stateless หรือ Stateful
> 2. ข้อเสียที่ใหญ่ที่สุดของการเก็บ Session ใน Memory ของ Web Server คืออะไร
> 3. ทำไม Load Balancer ของระบบ Stateless ถึงทำงานได้ดีกว่าระบบ Stateful

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**Stateless** เพราะสถานะการล็อกอินอยู่ฝั่ง Client (ในตัว JWT) Server ไม่ต้องเก็บไว้ใน DB หรือ Memory เพื่อตรวจสอบทุก Request

**Scalability และ Fault Tolerance** เพิ่มหรือลดเครื่องตามใจไม่ได้ และถ้าเครื่องล่ม Session ทั้งหมดในเครื่องนั้นจะหายทันที

**ความยืดหยุ่นในการกระจายโหลด** Load Balancer ส่ง Request ไปเครื่องที่ว่างที่สุดได้ทันที (Least Connections/Round Robin) โดยไม่ต้องห่วงว่าต้องกลับไปเครื่องเดิม

</details>

---

## สะท้อนคิด (Reflect)

"Everything is stateless until it isn't." งานของเราคือผลัก State ออกจาก Application logic ให้ไกลที่สุด เพื่อให้ระบบเกิดและดับได้ตลอดโดยไม่กระทบผู้ใช้

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-consistency-vs-availability|Consistency vs Availability: เมื่อ State ต้องกระจายตัว]]
- [[../Networking/01-load-balancing-l4-l7|Load Balancing: การจัดการ Sticky Session]]
- [[../Messaging/01-google-pubsub|Pub/Sub: หัวใจของการแชร์สถานะในระบบ Real-time]]
