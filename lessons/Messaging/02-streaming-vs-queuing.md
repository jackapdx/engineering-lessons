---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [messaging, system-design, pubsub, streaming]
prerequisites: []
---
# Streaming vs. Queuing (สายพานลำเลียง vs. ระบบส่งจดหมาย)

---

## ปฐมนิเทศ (Orient)

การสื่อสารแบบ Asynchronous ใน Microservices มี 2 แนวทางหลักที่มือใหม่มักสับสน: **ระบบคิว (Queuing)** ที่เน้นความถูกต้องและส่งของถึงปลายทาง กับ **สายพานข้อมูล (Streaming)** ที่เน้นความเร็วและประมวลผลข้อมูลปริมาณมาก

ความผิดพลาดที่พบบ่อยคือใช้ Kafka กับงานที่ RabbitMQ ทำได้ดีกว่า หรือยัด RabbitMQ ให้รับงานระดับ Terabytes บทนี้สอนแยก "จดหมาย" ออกจาก "กระแสข้อมูล" เพื่อเลือกเครื่องมือให้ถูกกับงาน

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบหลังบ้านให้แอป E-commerce ขนาดใหญ่ และมี 2 งานหลัก
> 1. **งานส่ง Email:** เมื่อลูกค้าสั่งซื้อสำเร็จ ต้องส่ง Email ยืนยัน (ห้ามหาย และอาจมี Priority ต่างกัน)
> 2. **งานเก็บ Log พฤติกรรม:** เก็บทุกการคลิกของ User เพื่อไปทำ Data Analytics (วินาทีละ 1 ล้านคลิก)
>
> **คำถาม:** คุณควรเลือก Message Broker แบบไหนสำหรับงานทั้ง 2 และใช้เครื่องมือตัวเดียวตอบโจทย์ทั้งคู่ได้หรือไม่

**หยุดตรงนี้ก่อน** ลองนึกถึงความต่างระหว่าง "ความซับซ้อนของการแจกจ่าย" กับ "ปริมาณข้อมูลที่ไหลผ่าน"

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ใช้ Kafka กับทุกอย่าง" | [partial] **เกือบใช่** Kafka ทำได้ทั้งคู่ แต่การใช้ Kafka ส่ง Email ลำบากเรื่อง Individual Ack และ Priority Queues (เหมือนเอาเรือบรรทุกน้ำมันไปส่งพัสดุหน้าบ้าน) |
| "ใช้ RabbitMQ กับทุกอย่าง" | [incorrect] **เสี่ยง** RabbitMQ จะรับไม่ไหวเมื่อเจอโหลด 1 ล้านคลิกต่อวินาที เพราะออกแบบมาจัดการความซับซ้อน ไม่ใช่ปริมาณ |
| "Email ใช้ RabbitMQ, Analytics ใช้ Kafka" | [correct] **ถูก** แยก **Smart Broker** (เน้น Routing ซับซ้อน) ออกจาก **Log-based Streaming** (เน้น High Throughput) ได้ชัดเจน |

**ทำไมหลายคนพลาด** เพราะเรามองหาเครื่องมือเดียวที่ทำได้ทุกอย่าง (Silver Bullet) แต่สถาปัตยกรรมของทั้งสองตัวออกแบบมาแก้ปัญหาคนละแบบ

---

## คำอธิบาย (Explain)

### 1. Queuing (Smart Broker / Dumb Consumer) เช่น RabbitMQ

- **แนวคิด:** เหมือนไปรษณีย์ Broker ฉลาด รู้ว่าจะส่งจดหมายไปลงถังไหน มีระบบ Priority และเมื่อ Consumer อ่านแล้ว **ข้อความจะถูกลบทิ้ง**
- **จุดเด่น:**
    - **Complex Routing:** ส่งตามเงื่อนไขซับซ้อน (Exchange Types)
    - **Consumer Capacity:** ถ้า Consumer ช้า จดหมายจะกองอยู่ในคิวจนกว่าจะมีคนมาหยิบ
    - **Individual Ack:** ยืนยันการรับทีละฉบับได้แม่นยำ

### 2. Streaming (Dumb Broker / Smart Consumer) เช่น Kafka

- **แนวคิด:** เหมือนสายพานลำเลียงหรือบันทึกประจำวัน (Log) ข้อมูลถูกเขียนต่อท้ายไปเรื่อย ๆ และ **ไม่ถูกลบ** เมื่ออ่านเสร็จ (ถูกลบตาม Retention ที่ตั้งไว้) Consumer ต้องจำเองว่าอ่านถึงไหนแล้ว (Offset)
- **จุดเด่น:**
    - **Replayability:** กลับมาอ่านข้อมูลย้อนหลังได้ (Time Travel)
    - **Massive Scalability:** รองรับ Throughput สูงมากได้ง่ายกว่าผ่านระบบ Partitions
    - **Fan-out Efficiency:** Consumer 10 ตัวอ่านข้อมูลชุดเดียวกันได้โดยไม่ต้อง Copy ข้อมูล 10 รอบ

### ตารางเปรียบเทียบ

| คุณสมบัติ | **RabbitMQ (Queuing)** | **Kafka (Streaming)** |
|:---|:---:|:---:|
| **ความฉลาด (Logic)** | อยู่ที่ Broker | อยู่ที่ Consumer |
| **การลบข้อมูล** | ลบทันทีหลังอ่านสำเร็จ | เก็บไว้ตามระยะเวลาที่ตั้ง (Retention) |
| **ความเร็ว (Throughput)** | ปานกลาง | สูงมาก |
| **ลำดับ (Ordering)** | ยากถ้ามี Consumer หลายตัว | แม่นยำภายใน Partition |

---

## ขยายความ (Extend)

### เมื่อไหร่ควรเลือกอะไร (Decision Matrix)

**เลือก RabbitMQ (หรือ Smart Brokers) เมื่อ**
- ต้องการ **Work Queues** (แจกจ่ายงานให้ Workers หลายตัวทำ)
- ต้องการ **Priority** (งานด่วนต้องได้ทำก่อน)
- ต้องการ **Request/Response** แบบ Asynchronous
- ไม่ต้องกลับมาอ่านข้อมูลย้อนหลัง

**เลือก Kafka (หรือ Log-based Streaming) เมื่อ**
- ต้องประมวลผล **Event Streaming** (Real-time Analytics, Monitoring)
- ต้องทำ **Event Sourcing** (ใช้ Log เป็น Source of Truth)
- ต้องส่งข้อมูลชุดเดียวกันให้หลาย service (Fan-out) ในปริมาณมาก
- ต้องเก็บข้อมูลไว้ดูย้อนหลังได้นาน ๆ

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าระบบต้องการฟีเจอร์ "ย้อนดูประวัติการแชทของเมื่อวาน" เครื่องมือไหนตอบโจทย์กว่า
> 2. ใน RabbitMQ เมื่อ Consumer อ่านข้อความสำเร็จแล้ว ข้อความนั้นไปอยู่ที่ไหน
> 3. ทำไม Kafka ถึงรองรับ Throughput ได้สูงกว่า RabbitMQ มาก

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**Kafka** เพราะเก็บข้อมูลย้อนหลังได้ (Retention) ส่วน RabbitMQ ลบทิ้งทันทีหลังอ่าน

**ถูกลบทิ้ง (Deleted)** ออกจากคิวโดยอัตโนมัติ (ยกเว้นมีการตั้งค่าพิเศษ)

เพราะ Kafka เป็น **Append-only Log** (เขียนต่อท้ายอย่างเดียว) และผลักภาระความฉลาดไปให้ Consumer ตัว Broker จึงทำงานได้เร็วมาก

</details>

---

## สะท้อนคิด (Reflect)

ในระบบที่คุณดูแลอยู่ มีตรงไหนที่ใช้ Kafka เป็นแค่ Simple Queue (อ่านแล้วจบไป) หรือใช้ RabbitMQ เก็บข้อมูลปริมาณมากจน Memory เต็มบ่อยไหม การเปลี่ยนเครื่องมือให้ตรงกับลักษณะการไหลของข้อมูลอาจลดค่า Infrastructure ได้มาก

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-google-pubsub|Google Pub/Sub: คลาวด์คิวที่รวมจุดเด่นของทั้งสองฝั่ง]]
- [[../Distributed/03-feed-fan-out|Feed Fan-out: การประมวลผลข้อมูลระดับโลก]]
- [[../Workers/02-bullmq-redis-performance|BullMQ: เมื่อความเร็ว Redis เจอความซับซ้อนของคิว]]
