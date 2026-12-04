---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, distributed, scalability, security, performance]
prerequisites: [docs/Learn/Lessons/Distributed/00-overview.md, docs/Learn/Lessons/09-load-balancer.md]
---

# Distributed Rate Limiting (การควบคุมปริมาณ Request ในระบบกระจาย)

---

## ปฐมนิเทศ (Orient)

เมื่อระบบขยายจาก Server เครื่องเดียวเป็น Cluster 50 เครื่อง Rate Limiting แบบ In-memory จะเริ่มมีปัญหา ถ้าตั้งโควต้า 100 req/min แต่ละเครื่องจะนับของตัวเอง ผู้ใช้จึงยิงได้ถึง 5,000 req/min บทนี้สอนวิธีทำ **Global Rate Limiting** ให้แม่นและเร็ว โดยไม่ให้ตัวจำกัดกลายเป็นคอขวดเอง

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณเป็นวิศวกรของระบบ Chat ที่มี API Server 20 เครื่อง โจทย์คือจำกัดการส่งข้อความของผู้ใช้ที่ "10 ข้อความต่อนาที" เพื่อกัน Spam
>
> **ข้อจำกัด:**
> 1. การเช็ค Rate Limit ต้องใช้เวลาไม่เกิน 5ms (Latency-sensitive)
> 2. ห้ามปล่อยให้ยิงเกินโควต้าเด็ดขาด (Accuracy is important)
> 3. ระบบต้องทำงานได้แม้ API Server บางเครื่องตาย
>
> **คำถาม:** คุณจะเลือกสถาปัตยกรรมแบบไหนในการเก็บสถานะ (State) ของการนับ และจะเลือกอัลกอริทึมไหนระหว่าง **Fixed Window** กับ **Sliding Window Log**
>
> **หยุดตรงนี้ก่อน** ลองเทียบข้อดีข้อเสียด้านความแม่นยำ ระหว่างเก็บข้อมูลที่ Redis กลางกับนับที่เครื่องตัวเอง (Local)

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "นับที่เครื่องใครเครื่องมัน (Local Counter)" | [partial] **ไม่แม่น** ผู้ใช้ยิงไป Server อื่นเพื่อเริ่มนับใหม่ได้ โควต้าจริงจึงสูงกว่าที่ตั้งมาก เหมาะเฉพาะกรณีที่ต้องการแค่ป้องกันเครื่องตัวเองแบบคร่าวๆ |
| "ใช้ Redis กลาง + Fixed Window" | [correct] **ใช้งานได้จริง** เป็นวิธีที่นิยมที่สุดเพราะเร็วและแชร์โควต้าร่วมกันได้ แต่ต้องระวัง **Traffic Spike** ที่ขอบหน้าต่างเวลา (Window boundary) |
| "ใช้ Redis + Sliding Window Log" | [correct] **แม่นที่สุด** ไม่มี Burst ที่ขอบหน้าต่างแบบ Fixed Window เพราะนับย้อนหลังตามเวลาจริงทุก Request แต่ใช้พื้นที่เก็บข้อมูลมากกว่าและคำนวณซับซ้อนกว่า (CPU/Memory usage) |

**ทำไมเหตุผลนี้สำคัญ** เพราะต้องเลือกเครื่องมือตาม **"Cost of Error"** ถ้าปล่อยให้ยิงเกินนิดหน่อยแล้วระบบไม่พัง วิธีที่ง่ายและเร็วที่สุดมักเหมาะสุด แต่ถ้าเป็นระบบจ่ายเงิน ความแม่นยำสำคัญกว่า [source: Cloudflare — How we built rate limiting]

---

## คำอธิบาย (Explain)

### 1. สถานที่เก็บข้อมูล (Where to store?)

| แบบ (Type) | ความแม่นยำ | Latency | สิ่งที่ต้องแลก (Trade-off) |
|---|---|---|---|
| **Local (In-memory)** | ต่ำ (ต่อเครื่อง) | ต่ำมาก (< 1ms) | นับยอดรวมไม่ได้, จัดการลำบาก |
| **Centralized (Redis)** | สูง (Global) | ปานกลาง (Network hop) | **SPOF**: ถ้า Redis พัง Rate Limit จะใช้งานไม่ได้ |
| **Hybrid (Local + Sync)** | ปานกลาง | ต่ำ | ซับซ้อนมาก ต้องซิงค์ข้อมูลระหว่างเครื่องตลอดเวลา |

### 2. อัลกอริทึมยอดนิยม

1. **Fixed Window Counter:** แบ่งเวลาเป็นช่อง เช่น 1 นาทีพอดี ง่ายที่สุด แต่มีจุดอ่อนคือผู้ใช้ยิง 10 ครั้งตอนท้ายนาทีที่ 1 และอีก 10 ครั้งตอนต้นนาทีที่ 2 รวมเป็น 20 ครั้งในไม่กี่วินาที
2. **Sliding Window Log:** เก็บ Timestamp ของทุก Request ไว้ใน Set (เช่น Redis Sorted Set) เมื่อมี Request ใหม่ จะลบ Timestamp ที่เก่าเกินไปทิ้งแล้วนับที่เหลือ **(แม่นที่สุด แต่เปลือง RAM)**
3. **Token Bucket:** (นอกโจทย์ข้อนี้ แต่ใช้บ่อย) มี "ถัง" เก็บเหรียญ เหรียญเติมเข้าถังด้วยความเร็วคงที่ Request ต้องหยิบเหรียญไปถึงจะผ่านได้ **(รองรับ Burst traffic ได้ดี)**

---

## ขยายความ (Extend)

### Advanced Patterns

### ประสิทธิภาพ: Redis + Lua Scripts

การเช็ค Rate Limit ใน Redis มักใช้หลายคำสั่ง (GET, INCR, EXPIRE) ถ้าส่งแยกกันจะเสียเวลา Network Round-trip

**Solution:** ใช้ **Lua Script** ส่งคำสั่งทั้งหมดไปรันที่ Redis ในครั้งเดียว (Atomic operation) ช่วยลด Latency และกัน Race Conditions

### ความทนทาน: Fail-open vs Fail-closed

ถ้า Redis (Rate Limiter) พัง ระบบจะทำอย่างไร

- **Fail-open:** ปล่อย Request ผ่านไปก่อน (เน้น Availability)
- **Fail-closed:** บล็อกทุกอย่าง (เน้น Security/Budget)

> **Senior Advice:** ในระบบส่วนใหญ่มักเลือก **Fail-open** พร้อม Local Rate Limit สำรอง เพื่อไม่ให้ระบบล่มเพราะตัวเช็คพัง

### Multi-tier Rate Limiting

อย่าพึ่งระดับเดียว:

- **L4/L7 (Infrastructure):** บล็อกที่ Cloudflare/NGINX (เน้นป้องกัน DDoS)
- **API Gateway (App level):** บล็อกตาม API Key/UserID (เน้น Business Logic)

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ปัญหา "Boundary Spike" เกิดกับอัลกอริทึมไหน และแก้อย่างไร
> 2. ทำไมควรใช้ Lua Script เมื่อทำ Rate Limiting ด้วย Redis
> 3. ถ้าต้องทำ Rate Limit ให้ระบบที่มีผู้ใช้ 100 ล้านคน และแต่ละคนมีโควต้าต่างกัน อัลกอริทึมไหน "เปลือง RAM" ที่สุด

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Fixed Window** แก้ได้โดยใช้ **Sliding Window** (แบบ Log หรือแบบ Weight) เพื่อเฉลี่ยการนับตามเวลาจริง
2. **เพื่อ Atomicity และลด Latency** ลดจำนวนครั้งที่ต้องคุยกับ Redis (Round-trip) และกันไม่ให้ข้อมูลเปลี่ยนระหว่างที่เช็คและอัปเดต
3. **Sliding Window Log** เพราะต้องเก็บทุก Timestamp ของทุกผู้ใช้ (ถ้า 1 คนยิง 100 ครั้ง ก็ต้องเก็บ 100 ตัวเลข) ขณะที่แบบ Counter เก็บแค่ตัวเลขเดียว

</details>

---

## สะท้อนคิด (Reflect)

ถ้าพรุ่งนี้มีบอทมารุมยิง API ของคุณล้านครั้งต่อวินาที ระบบจะป้องกันตัวเองได้ไหม ระหว่าง Database กับ Rate Limiter จุดไหนจะพังก่อน

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Networking/09-load-balancer|Load Balancer: การกระจายงานให้เครื่องลูกข่าย]]
- [[../Networking/14-kong-api-gateway|Kong API Gateway และการทำ Rate Limiting สำเร็จรูป]]
- [[../Messaging/02-streaming-vs-queuing|การใช้ Message Queue เพื่อจัดการ Backpressure แทน Rate Limiting]]
- [[../NoSQL/01-sql-vs-nosql-tradeoffs|Redis vs SQL: ทำไม Redis ถึงเหมาะกับการเก็บสถานะชั่วคราว]]
