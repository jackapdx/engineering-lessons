---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, storage, networking, fundamentals]
prerequisites: [core/03-cache-invalidation]
---

# Buffer vs Cache: จุดที่คนสับสนบ่อยที่สุด

---

## ปฐมนิเทศ (Orient)

เราใช้ "พื้นที่เก็บข้อมูลชั่วคราว" ตลอดเวลา แต่คำว่า **Buffer** กับ **Cache** มักถูกใช้สลับกัน ทั้งสองอย่างเก็บข้อมูลชั่วคราวเหมือนกัน แต่จุดประสงค์ (Intent) ต่างกันโดยสิ้นเชิง

ถ้าใช้ Buffer ในที่ที่ควรใช้ Cache หรือกลับกัน ระบบไม่ได้แค่ช้าลง แต่อาจเกิดคอขวด (Bottleneck) ที่คาดไม่ถึง

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ "บันทึกวิดีโอสด (Live Streaming)"
> - **ฝั่งส่ง (Producer):** กล้องส่งภาพดิบมาด้วยความเร็วสูงแต่ไม่คงที่ (Bursty)
> - **ฝั่งรับ (Consumer):** ระบบประมวลผล (Encoding) ทำงานด้วยความเร็วคงที่ และช้ากว่าความเร็วสูงสุดของกล้อง
>
> **โจทย์:** ต้องมี "ที่พักข้อมูล" ตรงกลาง เพื่อไม่ให้ภาพหลุดหาย (Data Loss)
>
> **คำถาม:** ในบริบทนี้ต้องการ **Buffer** หรือ **Cache** และคุณสมบัติที่สำคัญที่สุดของที่พักข้อมูลนี้คืออะไร
>
> **หยุดตรงนี้ก่อน** ลองคิดว่าต้องการ "ความเร็วในการอ่านซ้ำ" หรือ "ความสามารถในการรอคิว"

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "ต้องการ Cache" | [incorrect] **ผิดจุดประสงค์** Cache มีไว้ให้ "อ่านข้อมูลเดิมซ้ำได้เร็วขึ้น" แต่ใน Live Streaming ข้อมูลไหลผ่านไปแล้วไปเลย (One-way flow) การอ่านซ้ำไม่ช่วยอะไร |
| "ต้องการ Buffer" | [correct] **ถูก** ต้องมีที่พักข้อมูลเพื่อจัดการความต่างของความเร็ว (Speed Mismatch) ระหว่างฝั่งส่งที่เร็วบ้างช้าบ้าง กับฝั่งรับที่ทำงานสม่ำเสมอ |
| "ต้องการทั้งคู่" | [partial] **อาจเกินจำเป็น** ในสถานการณ์นี้ Buffer คือตัวหลัก Cache อาจช่วยในแง่อื่น แต่ไม่ได้แก้เรื่องอัตราการไหลของข้อมูล (Flow Control) |

**ทำไมการแยกแยะสำคัญ** เพราะการออกแบบ **Buffer** เน้น "ลำดับ (FIFO)" และ "การจัดการเมื่อล้น (Overflow Strategy)" ส่วน **Cache** เน้น "ความสด (Freshness)" และ "กลยุทธ์การลบ (Eviction Policy)"

---

## คำอธิบาย (Explain)

### 1. ความแตกต่างหลัก (The Core Difference)

ความต่างอยู่ที่ "ความตั้งใจ" ในการจัดการข้อมูล: Buffer มีไว้ "ส่งผ่าน" (Transit) ส่วน Cache มีไว้ "นำกลับมาใช้ใหม่" (Reuse) [source: Wikipedia: Cache (computing), Buffer vs. cache]

| มิติ | Buffer (ที่พัก) | Cache (ที่ซ่อน) |
|---|---|---|
| **จุดประสงค์ (Goal)** | **ประสานความเร็ว** ระหว่างสองฝั่งที่ทำงานไม่เท่ากัน (Speed Mismatch) | **เพิ่มความเร็ว** ในการเข้าถึงข้อมูลเดิมที่ใช้บ่อย (Latency Reduction) |
| **พฤติกรรม (Behavior)** | ข้อมูลถูกเขียนแล้ว "ส่งต่อ" (Write once, Read once) | ข้อมูลถูกเขียนแล้ว "เก็บไว้รออ่านซ้ำ" (Write once, Read many) |
| **ลำดับ (Order)** | สำคัญมาก (มักเป็น FIFO - First In, First Out) | ไม่สำคัญ เน้นความเร็วในการหา (Key-Value) |
| **ตัวอย่าง** | Video Buffering, TCP Socket Buffer, Disk Write Buffer | Browser Cache, Redis, CDN, CPU L1/L2 |

### 2. Buffering Patterns ใน System Design

#### Load Leveling (การเกลี่ยภาระ)

ใช้ Message Queue (เช่น Kafka, RabbitMQ) เป็น Buffer ขนาดใหญ่ รับ Traffic ที่มาเป็นลูกคลื่น (Spikes) ไม่ให้ Database หรือ Backend ล่ม
- **Gain:** ระบบไม่ล่มเมื่อมีคนเข้าพร้อมกันจำนวนมาก
- **Sacrifice:** ข้อมูลอาจดีเลย์ (Consistency/Staleness) เพราะต้องรออยู่ในคิว

#### Double Buffering

ใช้พื้นที่เก็บข้อมูล 2 ชุดสลับกัน ฝั่งหนึ่งเขียน (Write) ขณะที่อีกฝั่งประมวลผล (Process) เพื่อให้งานไหลต่อเนื่อง (เช่น งาน Graphic หรือ Real-time Signal Processing)

---

## ขยายความ (Extend)

### เมื่อ Buffer กลายเป็นปัญหา (Bufferbloat)

ถ้า Buffer ใหญ่เกินไปเพราะอยากไม่ให้เสียข้อมูลเลย (No Data Loss) จะเจอ **Latency สูงมาก** เพราะข้อมูลต้องต่อคิวนานก่อนถูกประมวลผล
- **ข้อแนะนำ:** ในระบบ Real-time (เช่น Voice Call) บางครั้ง "ทิ้งข้อมูล (Drop Packets)" ยังดีกว่า "รอใน Buffer นานเกินไป"

### ตัวที่เป็นทั้งสองอย่าง: Buffer Pool ใน Database

ใน PostgreSQL หรือ MySQL มี **Buffer Pool** (หรือ Buffer Cache) ที่ทำหน้าที่ทั้งสองแบบ:
1. **เป็น Buffer:** พักข้อมูลที่เพิ่งเขียน (Dirty Pages) ไว้ใน RAM ก่อน Flush ลง Disk เพื่อลดจำนวน I/O
2. **เป็น Cache:** เก็บข้อมูลที่เพิ่งอ่านไว้ใน RAM เพื่อให้ Query ครั้งต่อไปไม่ต้องอ่านจาก Disk

### สรุปสำหรับการสัมภาษณ์

- พูดถึง **"การรับมือ Traffic Spikes"** ให้ใช้คำว่า **Buffering** (Message Queues)
- พูดถึง **"การลด Latency ของการอ่าน"** ให้ใช้คำว่า **Caching** (Redis/CDN)

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ใน YouTube การที่วิดีโอ "หมุนๆ (Buffering)" เกิดจากอะไร และพยายามแก้ปัญหาอะไร
> 2. ทำไมเรามักไม่เรียก Redis ว่าเป็น "Buffer"
> 3. ถ้าต้องเลือกระหว่าง "Buffer เล็กแต่เร็ว" กับ "Buffer ใหญ่แต่ช้า" ในระบบ Streaming หุ้น (Stock Price) จะเลือกอันไหน

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Buffering** พยายามแก้ปัญหา **Network Instability** (ความเร็วเน็ตไม่คงที่) โดยสะสมข้อมูลไว้ล่วงหน้า เพื่อให้วิดีโอเล่นต่อเนื่องแม้เน็ตจะกระตุกชั่วคราว
2. เพราะบทบาทหลักของ Redis ในงานส่วนใหญ่คือเก็บข้อมูลไว้ให้ **อ่านซ้ำเร็วๆ** (Read Many) แต่ Redis ก็ใช้เป็น Buffer ได้เมื่อใช้ List หรือ Stream เป็นคิว ตอนนั้นมันทำหน้าที่ Buffer จริง ชื่อเรียกจึงขึ้นกับวิธีใช้ ไม่ใช่ตัวผลิตภัณฑ์
3. **Buffer เล็กแต่เร็ว** เพราะข้อมูลหุ้นเน้นความสด (Real-time) ข้อมูลที่มาช้าเพียง 1 วินาทีอาจไร้ค่า การสะสมใน Buffer ขนาดใหญ่ทำให้ Latency สูงจนรับไม่ได้

</details>

---

## สะท้อนคิด (Reflect)

> ในโปรเจกต์ของคุณ มีจุดไหนที่เรียกว่า "Cache" แต่จริงๆ ทำหน้าที่เป็น "Buffer" ไหม ถ้าเข้าใจหน้าที่จริง จะ Tune พารามิเตอร์ของระบบได้แม่นขึ้น

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[03-cache-invalidation|Cache Invalidation: ปัญหาโลกแตกของ Caching]]
- [[Messaging/01-google-pubsub|Pub/Sub & Load Leveling]]
- [[Networking/02-tcp-vs-udp|TCP Flow Control & Buffering]]
- [[Postgres/10-explain-analyze|Postgres Buffers Analysis]]

> **อ้างอิง:**
> - [Designing Data-Intensive Applications, Ch. 3: Storage and Retrieval]
> - [Cloud Design Patterns: Queue-Based Load Leveling](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling)
> - [Buffer vs Cache: What is the Difference?](https://www.geeksforgeeks.org/difference-between-buffer-and-cache/)
