---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, messaging, consistency, distributed-systems]
prerequisites: [Chat/01-websocket-realtime]
---

# Message Ordering & Delivery (การรับประกันลำดับและความถูกต้องของข้อความ)

---

## ปฐมนิเทศ (Orient)

ใน Distributed Systems การส่งข้อความไม่ง่ายอย่างที่คิด คุณส่ง "สวัสดี" ตามด้วย "เป็นไงบ้าง" แต่เพื่อนเห็น "เป็นไงบ้าง" ขึ้นก่อน นี่คือปัญหา **Message Ordering** นอกจากนี้ข้อความยังอาจหายหรือซ้ำ (Duplicates) ได้ บทนี้สอนวิธีแก้ด้วยการจัดการที่ปลายทาง (End-to-End Principle)

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณใช้ Google Pub/Sub (หรือ Kafka) ส่งข้อความแชทให้ผู้ใช้ 1 ล้านคน
>
> **เหตุการณ์:**
> 1. ผู้ใช้ A ส่งข้อความ "สวัสดี" (Msg 1)
> 2. ผู้ใช้ A ส่งข้อความ "หิวข้าวยัง?" (Msg 2)
> 3. Broker สะดุด (Network Retry) ทำให้ Msg 1 ถูกส่งซ้ำ
>
> **ข้อจำกัด:**
> - ผู้รับต้องเห็นลำดับที่ถูกต้อง 100% (Correct Timeline)
> - ต้องรองรับ High Throughput (รอให้ Msg 1 สำเร็จก่อนส่ง Msg 2 ไม่ได้)
>
> **คำถาม:** คุณจะใช้เทคนิคอะไรให้แอปผู้รับแสดงลำดับถูกเสมอ แม้ Broker ส่งสลับมา และจะจัดการ "ข้อความที่อาจซ้ำ" อย่างไร

**หยุดตรงนี้ก่อน** ลองคิดว่า "เวลาที่ Server" กับ "เวลาที่ Client" อย่างไหนน่าเชื่อถือกว่าสำหรับการจัดลำดับ

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "Broker จะเรียงให้เอง" | [incorrect] **เสี่ยง** Broker ส่วนใหญ่รับประกันลำดับแค่บางเงื่อนไข (เช่น ภายใน Partition เดียวกัน) ถ้าเกิด Network Retry ลำดับสลับได้ทันที |
| "ใช้ Timestamp ของ Server" | [partial] **ใกล้เคียง** แต่ถ้ามีข้อความเข้ามาในมิลลิวินาทีเดียวกัน หรือ Server หลายตัวมี Clock ไม่ตรงกัน (Clock Skew) ลำดับก็ยังพังได้ |
| "Client-side Sequence Numbers + Idempotency Keys" | [correct] **ถูก** ความถูกต้องที่แม่นที่สุดต้องจัดการที่ชั้น Application ใช้หมายเลขลำดับ (Sequence) กำกับลำดับ และใช้ UUID กันความซ้ำ |

**ทำไมเหตุผลข้อนี้สำคัญ** เพราะในระบบขนาดใหญ่ เรามักเลือกความเร็ว (Availability) ก่อนลำดับที่เป๊ะจาก Broker (Strict Ordering) จึงต้องจัดการลำดับที่ปลายทาง (Application Layer)

---

## คำอธิบาย (Explain)

### 3 มาตรฐานการส่งข้อมูล (Delivery Semantics)

| Semantics | คำอธิบาย | ความเสี่ยง | ความยาก |
|---|---|---|---|
| **At-most-once** | ส่งครั้งเดียว ไม่ตามผล | ข้อความหาย (Data Loss) | ง่ายที่สุด |
| **At-least-once** | ส่งจนกว่าจะถึง | ข้อความซ้ำ (Duplicates) | ปานกลาง (นิยมที่สุด) |
| **Exactly-once** | ส่งครั้งเดียวและไม่ซ้ำ | ช้าลง (Latency เพิ่ม) | ยากที่สุด (High Coordination) |

### วิธีแก้ 3 ปัญหาหลักของระบบแชท

1. **ข้อความสลับลำดับ (Ordering)**
   - อย่าพึ่ง Time-order อย่างเดียว
   - ใช้ **Logical Clocks** หรือ **Sequence Numbers** ที่ Client/Sender เป็นคนกำกับ
   - [source: Lamport Timestamps — Leslie Lamport, 1978]

2. **ข้อความซ้ำ (Duplicates)**
   - ใช้ **[[../Distributed/05-idempotency|Idempotency Key]]** (เช่น UUID ที่ Client สร้าง)
   - ฝั่งผู้รับต้องทำ Deduplication ก่อนประมวลผลหรือแสดงผล

3. **ข้อความหาย (Loss)**
   - ใช้ **Acknowledgment (Ack)** และ **Retries**
   - ใช้ **Gap Detection** เพื่อดึงส่วนที่หายมา (Sync) เมื่อพบว่าลำดับข้ามไป

---

## ขยายความ (Extend)

### การใช้ Idempotency ในฐานข้อมูล

ตัวอย่าง SQL ที่ทำให้ระบบทนต่อการส่งซ้ำ

```sql
-- ป้องกันการเขียนข้อมูลซ้ำ แม้ Broker จะส่งมา 10 รอบ
INSERT INTO messages (message_id, text, sender_id, sequence)
VALUES ('uuid-abc-123', 'สวัสดี', 1, 101)
ON CONFLICT (message_id) DO NOTHING;
```

### กลยุทธ์ Reordering ที่ Client (The Buffer Strategy)

ถ้า Client ได้ Msg 102 ก่อน Msg 101

1. เก็บ Msg 102 ไว้ใน **Buffer** ชั่วคราว
2. รอสั้น ๆ (Short Timeout) หรือขอ Sync ใหม่สำหรับ Msg 101
3. เมื่อได้ Msg 101 แล้ว ค่อยแสดง Msg 101 และ 102 พร้อมกันตามลำดับ

**Trade-off:** ยอมให้ Latency เพิ่มเล็กน้อย เพื่อให้หน้าจอถูกต้อง (UI Consistency)

### กรณีศึกษา: Pub/Sub ในระบบแชทจริง

ในระบบตัวอย่าง

- ใช้ Google Pub/Sub ซึ่งเป็น **At-least-once**
- ยอมให้ข้อมูลซ้ำไหลเข้าระบบ (Write Amplification) แล้วกรองออกที่ **Read Model** (View) โดยเช็ค Message UUID
- **ผลลัพธ์:** ระบบทนทาน (Resilient) แม้ Cloud Provider สะดุด ก็ยังทำงานต่อได้โดยไม่มีข้อความหาย

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไมระบบแชทส่วนใหญ่เลือก At-least-once แทนที่จะทำ Exactly-once ให้ได้ 100%
> 2. ถ้าใช้ "Sequence Number" ของผู้ส่งจัดลำดับ แล้วผู้ส่งคนเดียวกันส่งจาก 2 อุปกรณ์พร้อมกัน (Mobile และ Web) จะแก้ปัญหาลำดับอย่างไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **เพราะ Trade-off เรื่อง Performance** Exactly-once ต้องใช้ Distributed Locking หรือ Two-phase Commit ซึ่งช้าและ Scale ยาก การใช้ At-least-once + Deduplication ที่ปลายทางได้ผลเหมือนกันแต่เร็วกว่ามาก
2. **ต้องใช้ Server-assigned Sequence หรือ Global Ordering Key** ถ้ามีหลายอุปกรณ์ Client-side Sequence อย่างเดียวไม่พอ Server ต้องกำหนดลำดับกลาง (Global Order) อีกชั้นเพื่อรวมไทม์ไลน์ให้ถูก

</details>

---

## สะท้อนคิด (Reflect)

คุณส่งข้อความในลิฟต์ที่เน็ตขาด ๆ หาย ๆ พอออกจากลิฟต์ ข้อความถูกส่งไป 2 ครั้ง คุณจะรู้สึกอย่างไร แล้วถ้ามันไม่ถูกส่งเลยล่ะ การออกแบบระบบคือการเลือกว่าผู้ใช้ยอมรับอะไรได้มากที่สุด ในวันที่เทคโนโลยีทำงานไม่สมบูรณ์

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Distributed/05-idempotency|Idempotency: การป้องกันข้อมูลซ้ำซ้อน]]
- [[05-read-receipts-typing|Read Receipts: เมื่อการส่งสถานะ 'อ่านแล้ว' ก็ต้องการลำดับที่ถูกต้อง]]
- [Whitepaper: Exactly-once is possible (but at what cost?)](../../Research/exactly-once-tradeoffs.md)
