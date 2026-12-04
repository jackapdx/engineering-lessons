---
verified: false
contentType: learning-loop
level: intermediate
status: polished
tags: [messaging, architecture, event-driven]
prerequisites: [01-google-pubsub, 02-streaming-vs-queuing]
---

# Event Bus (บัสข้อมูลของระบบ)

---

## ปฐมนิเทศ (Orient)

ในระบบ Microservices หรือ Monolith ขนาดใหญ่ เมื่อ Component หนึ่งทำงานเสร็จและต้องแจ้ง Component อื่น (เช่น มี Order ใหม่ ต้องแจ้งระบบคลังสินค้า ระบบขนส่ง และระบบอีเมล) การเรียกหากันตรง ๆ (Direct Call) มักทำให้ระบบผูกติดกันเกินไป (Tight Coupling) ถ้าระบบใดระบบหนึ่งพังหรือช้า ผลจะลามต่อกันเป็นทอด ๆ (Cascading Failure) การออกแบบการสื่อสารข้าม service จึงต้องสมดุลระหว่างความเร็วกับความน่าเชื่อถือ

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ E-commerce ที่มี Traffic สูง (5,000 orders/min) เมื่อลูกค้ากดสั่งซื้อ (Place Order) ระบบต้องทำ 4 อย่าง
> 1. ตัดสต็อก (Inventory)
> 2. ตัดเงิน (Payment)
> 3. ส่งอีเมลยืนยัน (Email)
> 4. อัปเดตแดชบอร์ดการขาย (Analytics)
>
> **ข้อจำกัด:**
> - ระบบ Payment มักช้า (Latency สูง) และบางครั้งล่ม
> - ระบบ Analytics ไม่ต้องอัปเดตทันที (ล่าช้าได้ไม่กี่วินาที)
> - ระบบ Inventory ต้องแม่นยำที่สุด และเมื่อ Place Order สำเร็จ สต็อกต้องถูกจองทันที
> - UX ฝั่ง Place Order ต้องตอบสนองเร็วที่สุด
>
> **คำถาม:** คุณจะออกแบบการสื่อสารระหว่าง service เหล่านี้อย่างไร เพื่อให้ Place Order เร็วที่สุดและทนต่อการล่มของ service อื่น
> 1. ใช้ HTTP Direct Call (REST/gRPC) จาก Order Service ไปยังทุก Service พร้อมกันแบบ Parallel
> 2. ให้ Order Service เขียนลง Database เดียวกันทั้งหมด แล้วใช้ Cron Job ดึงข้อมูลไปประมวลผลต่อตามรอบ
> 3. ใช้ Event Bus โดย Order Service ส่ง `OrderCreated` event แล้วให้ Service อื่น Subscribe เพื่อไปทำต่อ
> 4. ใช้ Distributed Transaction (2-Phase Commit) เพื่อให้ทุก Service ทำงานสำเร็จพร้อมกัน
>
> **หยุดตรงนี้ก่อน** ลองคิดว่าแต่ละวิธีมีข้อดีและข้อเสียอย่างไรในแง่ Latency และ Reliability เมื่อระบบใหญ่ขึ้น

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "HTTP Direct Call" | [partial] **ขาดเรื่องความทนทาน** ทำง่าย แต่ถ้า Payment Service ช้า Order Service ก็ช้าตาม (Latency Sync) และถ้า Email Service ล่ม Order อาจล้มเหลวทั้งที่ลูกค้าจ่ายเงินแล้ว |
| "Cron Job" | [partial] **ถูกครึ่งเดียว** ช่วยลด Coupling ได้ แต่เพิ่ม Latency มาก และจัดการความถี่ของ Cron ยากเมื่อ Traffic เพิ่ม อาจทำให้ Database รับภาระหนักตอนประมวลผล Batch |
| "Event Bus" | [correct] **ถูก** ตอบโจทย์ข้อจำกัด Order Service ทำงานเสร็จทันทีที่ส่ง Event (Low Latency) และถ้า Service อื่นล่ม ก็กลับมาประมวลผล Event ย้อนหลังได้ (Reliability) แม้ต้องแลกกับ Eventual Consistency ในบางระบบ |
| "Distributed Transaction" | [incorrect] **สวนทางกับ Scale** 2PC ในระบบกระจายที่บาง Service ช้า ทำให้ Latency สูงมาก (ต้องรอตัวที่ช้าที่สุด) และระบบพังง่าย (Fragile) |

**ทำไมเหตุผลนี้สำคัญ**
เราเลือก Event-Driven Architecture ไม่ใช่เพราะมันทันสมัย แต่เพราะในบริบทนี้ยอมแลก **ความสอดคล้องทันที (Immediate Consistency)** ในบางระบบ (เช่น Analytics, Email) เพื่อให้ได้ **ความทนทาน (Reliability)** และ **ความเร็ว (Latency)** ในส่วนที่ผู้ใช้สัมผัสโดยตรง

## คำอธิบาย (Explain)

Event Bus ทำหน้าที่เป็น **Message Broker** ที่ให้ผู้ส่ง (Publisher) กระจายข้อมูลออกไปโดยไม่ต้องสนใจว่าใครจะนำไปใช้ต่อ (Decoupling)

### เปรียบเทียบรูปแบบการสื่อสาร

| Approach | สิ่งที่แก้ปัญหาได้ (Solves) | สิ่งที่ต้องแลก (What You Give Up) | เหมาะกับสถานการณ์ (Best When) |
|---|---|---|---|
| **Synchronous (HTTP/gRPC)** | ความซับซ้อนต่ำ, ทราบผลลัพธ์จากปลายทางทันที | Latency สะสม, ระบบผูกติดกัน (High Coupling), ความทนทานต่อ Partial Failure | ต้องการ Strong Consistency, ระบบภายในที่เชื่อถือได้สูงมาก |
| **Shared Database (Polling)** | ข้อมูลรวมศูนย์, ใช้เครื่องมือที่ทีมคุ้นเคย | คอขวดที่ DB เดียว, ภาระ CPU ตอน Polling, Scale ข้ามระบบยาก | ระบบขนาดเล็ก, ทีมเดียวดูแลทั้งหมด |
| **Event-Driven (Event Bus)** | Latency ต่ำ, Decoupling, ความทนทาน | ความง่ายในการติดตาม (Observability), ต้องจัดการ Eventual Consistency | ระบบที่มี Traffic สูง, งานที่ทำแบบ Asynchronous ได้ |

### กลไกสำคัญของ Event Bus

1. **Fan-out:** ส่ง 1 Message แต่มีผู้รับ (Subscriber) ได้หลายคน (1-to-Many)
2. **Durability:** ถ้าผู้รับพัง Message ยังค้างอยู่ในระบบจนกว่าจะกลับมาทำงาน
3. **Retries:** ถ้าประมวลผลพลาด สั่งให้ Bus ส่งมาใหม่ได้ หรือส่งเข้า Dead Letter Queue (DLQ)

```javascript
// Publisher: Order Service
// ไม่ต้องรอ Service อื่นทำงานเสร็จ
// ข้อควรระวัง: ต้องมั่นใจว่า Event ถูกเขียนลง Bus สำเร็จ (อาจใช้ Transactional Outbox pattern ช่วย)
await eventBus.publish('OrderCreated', {
  orderId: 'ORD-123',
  userId: 'USER-456',
  items: [...]
});

// Consumer: Email Service
// ทำงานตามความเร็วที่ตัวเองไหว (Backpressure)
// ข้อควรระวัง: ต้องรองรับกรณีที่ Message เดิมถูกส่งมาซ้ำ (Idempotency)
eventBus.subscribe('OrderCreated', async (event) => {
  await sendEmail(event.userId, 'ขอบคุณที่สั่งซื้อ');
});
```

> **อ้างอิง:**
> - [AWS Architecture Blog — What is an Event-Driven Architecture?](https://aws.amazon.com/event-driven-architecture/)
> - [Martin Fowler — What do you mean by"Event-Driven"?](https://martinfowler.com/articles/201701-event-driven.html)

## ขยายความ (Extend)

### ควรใช้ Event Bus เมื่อ

- ต้องการลด Latency ของ User-facing Action โดยย้ายงานที่ทำทีหลังได้ไปเป็น Background
- มีหลาย Services ที่ต้องรับรู้ข้อมูลจากแหล่งเดียวกัน (Fan-out)
- ต้องการเพิ่มความทนทาน (Reliability) ให้ระบบฟื้นตัวจากการล่มบางส่วน (Partial Failure) ได้

### ควรหลีกเลี่ยง Event Bus เมื่อ

- ระบบต้องการ **Strong Consistency** ระหว่าง Services (เช่น การโอนเงินข้ามธนาคารที่ยอดต้องตรงกันเป๊ะในทุกระบบทันที)
- สถาปัตยกรรมยังเป็น Simple Monolith ขนาดเล็ก การเพิ่ม Event Bus จะเพิ่ม Operational Cost โดยไม่จำเป็น

### สิ่งที่ต้องแลก (Trade-offs)

- **Eventual Consistency:** ข้อมูลในแต่ละระบบอัปเดตไม่พร้อมกัน ต้องจัดการ UX ไม่ให้ผู้ใช้สับสน (เช่น แสดงสถานะ "กำลังดำเนินการ")
- **Observability:** ติดตามยากว่าคำสั่งซื้อนี้ค้างอยู่ที่ Service ไหน (มักต้องใช้ Distributed Tracing อย่าง Jaeger/OpenTelemetry)
- **Idempotency:** ต้องเขียน Consumer ให้รองรับการทำงานซ้ำ เพราะในระบบกระจายมีโอกาสเกิด At-least-once delivery

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้า Payment Service ล่ม การใช้ Event Bus ช่วยให้ Order Service ทำงานต่อได้อย่างไร
> 2. ถ้าเปลี่ยนเงื่อนไขเป็น "ระบบ Analytics ต้องแสดงยอดขายตรง 100% เสมอแบบ Real-time จริง ๆ" Event Bus ยังเหมาะอยู่ไหม

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **ช่วยแยก (Decoupling) Order Service ออกมา** Order Service ส่ง Event เข้าบัสแล้วจบงานทันที Event ที่ค้างอยู่จะถูกเก็บไว้ เมื่อ Payment Service กลับมาออนไลน์ ก็ดึง Event ที่ค้างไปประมวลผลย้อนหลังเอง
2. **อาจไม่เหมาะ** เพราะ Event Bus ทำงานบน Eventual Consistency ซึ่งมี Latency Lag เสมอ ถ้าต้องการ Strong Real-time Consistency จริง ๆ อาจต้องกลับไปใช้ Synchronous API หรือ Shared Database ซึ่งต้องแลกกับข้อเสียด้าน Coupling และ Performance

</details>

## สะท้อนคิด (Reflect)

ในระบบที่คุณดูแลอยู่ มีจุดไหนที่ยังเรียกหากันแบบ Sync API ทั้งที่เป็นงานที่รอได้ (Asynchronous) หรือไม่ และถ้าเปลี่ยนมาใช้ Event Bus คุณพร้อมรับมือกับการส่งข้อความซ้ำ (Duplication) และความล่าช้า (Lag) แล้วหรือยัง

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-google-pubsub|Google Cloud Pub/Sub]]
- [[02-streaming-vs-queuing|Streaming vs Queuing]]
- [[../Distributed/02-dual-write|Distributed/Dual Write Problem]]
- [[../Distributed/05-idempotency|Idempotency: การออกแบบระบบให้รันซ้ำได้]]
