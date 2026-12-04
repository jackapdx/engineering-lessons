---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [cloud, serverless, gcp, cloud-run]
---

# Cloud Run Functions: เมื่อไหร่ควรใช้ฟังก์ชัน และเมื่อไหร่ควรใช้บริการ?

---

## ปฐมนิเทศ (Orient)

เมื่อก่อนมี **Cloud Functions** สำหรับงานเล็ก และ **Cloud Run** สำหรับ Container ขนาดใหญ่ ตอนนี้ Google รวมสองตัวนี้ไว้ใต้ชื่อ **Cloud Run Functions (2nd Gen)** บทนี้ช่วยให้เลือกได้ว่าควรเขียนเป็น Functions หรือ Services เพื่อให้ระบบประหยัดและสเกลได้ดี

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณต้องสร้างระบบ **"ย่อรูปภาพโปรไฟล์"**
> - เมื่อ User อัปโหลดรูปขึ้น Cloud Storage
> - ระบบต้องย่อรูปทันที (Event-driven)
> - งานนี้รันเป็นครั้งคราว (ไม่ต่อเนื่อง) และต้องสเกลจาก 0 เป็น 1,000 พร้อมกันได้เร็ว
>
> **คำถาม:** ในฐานะ Senior Architect คุณจะเลือกตัวไหน
> 1. **Cloud Run Service** (รันแอป Express/FastAPI ใน Container)
> 2. **Cloud Run Function** (เขียนแค่ฟังก์ชันเดียวรับ Event จาก Storage)
>
> **หยุดคิดสักครู่** (คำใบ้: ลองนึกถึงความง่ายในการเชื่อม Storage กับโค้ดของคุณ)

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "Cloud Run Service" | [partial] **ใช้ได้ แต่เหนื่อยกว่า** ต้องเขียน Web Server เอง จัดการ Dockerfile และตั้งค่า Routing เพื่อรับ Webhook จาก Storage ด้วยมือ |
| "Cloud Run Function" | [correct] **ถูก** เหมาะกับงาน Event-driven เพราะมี Trigger สำเร็จรูป (Native Integration) และดูแลแค่ Logic ของฟังก์ชันเดียว |

**ทำไมหลายคนพลาด** เพราะเราชินกับการเขียน "แอปเต็มรูปแบบ" (Full Service) จนลืมว่าบางงานเขียนแค่ "หนึ่งฟังก์ชัน" (FaaS) ก็เร็วและปลอดภัยกว่า

---

### คำอธิบาย (Explain)

Cloud Run functions (เดิมคือ Cloud Functions) เป็น "ชั้นเชื่อมต่อ (Connective layer)" ที่ให้คุณเขียนโค้ดเชื่อมและขยายบริการต่าง ๆ ของคลาวด์ [source: Google Cloud Documentation — Cloud Run functions]

### 1. Cloud Run Functions (2nd Gen) คืออะไร

คือการเอา "โค้ดฟังก์ชันเดียว" ไปรันบน Infrastructure ของ Cloud Run ได้ข้อดีของทั้งสองแบบ

- **Event-driven:** ต่อกับระบบอื่น (Pub/Sub, Storage, Firebase) ได้ง่ายผ่าน Trigger
- **No Infrastructure:** ไม่ต้องเขียน Dockerfile หรือจัดการ HTTP Server เอง
- **Scale to Zero:** ถ้าไม่มีงาน ก็ไม่เสียเงิน

### 2. ความแตกต่างที่ต้องรู้

| คุณสมบัติ | Functions (FaaS) | Services (CaaS) |
|:---|:---:|:---:|
| **หน่วยย่อยที่สุด** | Function เดียว | Container (ทั้งแอป) |
| **การเชื่อมต่อ** | Native Triggers (GCP Events) | HTTP Requests |
| **Concurrency** | มักเป็น 1 Request/Instance | Cloud Run Service ค่าเริ่มต้น 80 Requests/Instance (ตั้งได้ถึง 1,000) |
| **เหมาะสำหรับ** | งานเบื้องหลัง (Webhooks, ETL) | Web APIs, Microservices |

---

## ขยายความ (Extend)

### การรับมือ Cold Start

ปัญหาหลักของ Serverless คือ **Cold Start** เวลาที่ใช้ "ตื่น" เมื่อมี Request แรกหลังจาก Instance ดับไป

- **Min Instances:** ตั้งขั้นต่ำเป็น 1 ให้มี Instance ตื่นรออยู่เสมอ (เสียเงินเพิ่มเล็กน้อย)
- **Lightweight Code:** อย่าใส่ Library ที่ไม่จำเป็น เพราะทำให้โหลดตอนตื่นนานขึ้น
- **Global Variables:** ประกาศตัวแปรนอกฟังก์ชัน (เช่น DB Connection) เพื่อให้ Instance ที่ "อุ่น" อยู่แล้วใช้ซ้ำได้

### เมื่อไหร่ควรเปลี่ยนจาก Functions ไปเป็น Service

- เมื่อฟังก์ชันเริ่มเยอะและซับซ้อนจนจัดการยาก (กลายเป็น Distributed Monolith)
- เมื่อต้องการลดต้นทุนด้วยการรัน **Multiple Requests** ใน Instance เดียว (Concurrency)

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. Cloud Run Functions (2nd Gen) รันอยู่บนเทคโนโลยีพื้นฐานอะไร
> 2. ถ้ามีแอป Express.js ที่มี 10 Routes ควรใช้ Functions หรือ Service
> 3. "Concurrency" ของ Cloud Run Service ช่วยประหยัดเงินได้อย่างไรเมื่อเทียบกับ Functions แบบเดิม

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Cloud Run** (ใช้เทคโนโลยี Container เดียวกัน แต่ซ่อนความซับซ้อนไว้)
2. **Cloud Run Service** เพราะมันเป็นแอปสมบูรณ์ตัวหนึ่ง การแยก 10 Routes เป็น 10 Functions ดูแลยากมาก
3. ช่วยให้ **Instance เดียวรับได้หลายงานพร้อมกัน** ไม่ต้องเปิดหลายเครื่อง ค่า Compute ต่อปริมาณงานจึงต่ำลง

</details>

---

## สะท้อนคิด (Reflect)

ในโปรเจกต์ของคุณ มีงานไหนที่เขียน Web Server เต็มรูปแบบเพียงเพื่อรัน Logic เล็ก ๆ อย่างส่งอีเมล หรืออัปเดตข้อมูลใน Database ไหม ถ้าลดเหลือฟังก์ชันเดียว จะลดพื้นที่เกิดบั๊กและความเสี่ยงด้านความปลอดภัยได้มาก

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Messaging/01-google-pubsub|การใช้ Pub/Sub เป็น Trigger ให้กับ Cloud Run Functions]]
- [[../Networking/01-load-balancing-l4-l7|Load Balancing สำหรับ Cloud Run]]
- [GCP Documentation: Cloud Run Functions 2nd Gen](https://cloud.google.com/functions/docs/2nd-gen/overview)
