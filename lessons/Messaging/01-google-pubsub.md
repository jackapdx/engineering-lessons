---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [messaging, pubsub, cloud, system-design]
prerequisites: []
---

# Google Pub/Sub: ข้อดีของ Serverless และข้อจำกัดที่ต้องรู้

---

## ปฐมนิเทศ (Orient)

Google Cloud Pub/Sub เป็น Message Broker ที่ไม่ต้องบริหารจัดการเอง (Serverless) แต่การเลือกใช้เพียงเพราะเป็นของ Google เป็นกับดักที่เจอบ่อยในการสัมภาษณ์ System Design วิศวกรระดับ Senior ต้องรู้ว่า **จุดอ่อน** ของมันคืออะไร และเมื่อไหร่ควรใช้ **Internal Queue** (อย่าง pg-boss) หรือ **Memory Queue** (อย่าง BullMQ) แทน

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ **High-Frequency Trading Platform** ที่มีเงื่อนไขดังนี้
> 1. ต้องการ **Latency < 5ms** ในการส่งคำสั่งซื้อขาย
> 2. ต้องรับประกัน **Message Ordering** อย่างเคร่งครัด (Strict FIFO across global scale)
> 3. ต้อง **Replay Events** ย้อนหลังได้ 1 ปี เพื่อทำ Audit (Event Sourcing)
>
> **ข้อจำกัด:**
> - ระบบต้องรองรับคำสั่งซื้อขายระดับล้านรายการต่อวินาที
> - ห้ามมีข้อความหายเด็ดขาด (Zero Data Loss)
>
> **คำถาม:** ในฐานะ Lead Architect คุณจะเลือกใช้ Google Pub/Sub สำหรับงานนี้หรือไม่ ถ้าไม่ มีทางเลือกอื่นที่เหมาะกว่าอย่างไร
>
> **หยุดตรงนี้ก่อน** ลองคิดว่าบริการที่จัดการให้ทุกอย่าง (Fully Managed) มักแลกมาด้วยอะไรในแง่ Performance

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ใช้ Pub/Sub ได้ เพราะมัน Scale ได้ไม่จำกัด" | [partial] **ขาดบริบท** Pub/Sub Scale ได้มาก แต่เอกสาร Google ระบุว่า Latency โดยทั่วไปอยู่ระดับประมาณ 100ms ซึ่งไม่เข้าใกล้ < 5ms ที่ระบบ Trading ต้องการ [source: Google Cloud: Pub/Sub overview] |
| "ใช้ Pub/Sub และเปิด Ordering Key" | [partial] **ใกล้เคียง** Ordering Key ช่วยเรื่องลำดับได้ แต่สร้างคอขวด (Bottleneck) และเพิ่ม Latency อีก และยังไม่ตอบโจทย์ Replay 1 ปี |
| "ใช้ Kafka (Log-based Streaming)" | [correct] **ถูกในเชิงทิศทาง** Kafka เก็บ Log ตาม Retention ที่กำหนดเพื่อ Replay (Event Sourcing) ได้ และรับประกันลำดับภายใน 1 Partition เมื่อตั้ง Replication และ `acks=all` ก็ลดโอกาสข้อความหายได้มาก แต่ไม่ใช่คำตอบครบ เพราะ Strict FIFO ข้ามทั้งระบบทำได้ด้วย Partition เดียวเท่านั้น (Throughput ติดเพดาน) ส่วน Latency < 5ms ที่ล้านรายการต่อวินาทีต้องออกแบบและทดสอบเอง ระบบเทรดจริงมักใช้ Sequencer ใน Memory ที่เขียน Journal แล้วค่อยส่งเข้า Kafka เพื่อ Audit และ Replay ภายหลัง [source: Confluent: How to Tune Kafka's Durability and Ordering Guarantees] |

**ทำไมเหตุผลนี้สำคัญ** เพราะ Pub/Sub ถูกออกแบบมาสำหรับ **Asynchronous Messaging** (Fire-and-forget) ไม่ใช่ **High-speed Data Streaming** หรือ **Audit Log Storage** ระยะยาว

---

## คำอธิบาย (Explain)

### 1. ข้อจำกัดของ Pub/Sub (The Hard Truths)

- **Latency:** เป็น Managed Service ที่มีหลาย Layer (gRPC -> Google Network -> Internal Storage) Latency จึงสูงกว่าระบบที่อ่านจาก Memory (Redis/BullMQ)
- **Retention:** Topic ตั้ง Message Retention ได้สูงสุด **31 วัน** (ปิดไว้เป็นค่าเริ่มต้น) ส่วน Subscription ค่าเริ่มต้นคือ 7 วัน ตั้งได้สูงสุด 31 วัน ใช้เป็นแหล่งเก็บข้อมูลหลักสำหรับ Event Sourcing ระยะยาวไม่ได้ [source: Google Cloud: Pub/Sub subscription properties]
- **No Global Ordering:** ลำดับรับประกันเฉพาะข้อความที่มี Ordering Key เดียวกันและ Publish ใน Region เดียวกัน ข้ามคีย์ไม่มีลำดับ และ Publish ต่อคีย์ได้ไม่เกิน 1 MBps [source: Google Cloud: Pub/Sub order messages]

### 2. เลือกใช้ตามสถานการณ์ (Trade-off Matrix)

| คุณสมบัติ | **Google Pub/Sub** | **BullMQ (Redis)** | **Kafka** |
|:---|:---|:---|:---|
| **Latency** | ปานกลาง (ประมาณ 100ms ตามเอกสาร Google) | **ต่ำมาก** (ระดับ ms หรือต่ำกว่า ขึ้นกับ Redis และ Worker) | ต่ำ (ระดับ ms ถึงหลักสิบ ms ขึ้นกับ config) |
| **ความยาก (Ops)** | **Zero (Managed)** | ปานกลาง (Manage Redis) | สูงมาก (Manage Cluster) |
| **Retention** | 7 วัน (ค่าเริ่มต้น) ถึง 31 วัน | สั้นมาก (RAM-based) | **นานเท่าที่ต้องการ** |
| **จุดเด่น** | Fan-out ไป 100+ service | งานเบื้องหลังที่เร็ว | Streaming & Replay |

---

## ขยายความ (Extend)

### จัดการ Duplicates (Idempotency)

Pub/Sub ส่งแบบ **At-least-once Delivery** เป็นค่าเริ่มต้น จึงอาจเจอ Message ซ้ำได้ (มี Exactly-once Delivery แบบเปิดใช้เอง เฉพาะ Pull Subscription ภายใน Region เดียว แต่ฝั่งประมวลผลก็ยังควรทำ Idempotent)
1. **Idempotency Key:** ใช้ UUID ที่ Client สร้าง (เช่น `request_id`) เก็บใน Redis/DB เป็นเวลา 24 ชม.
2. **Atomic Write:** ใช้ `ON CONFLICT DO NOTHING` ใน SQL เพื่อให้ประมวลผลแค่ครั้งเดียว

- [source: Cloud Pub/Sub Documentation — At-least-once delivery]

### กรณีศึกษา: Message Backbone ของระบบแชทจริง

ในระบบตัวอย่างที่ใช้ศึกษา เราใช้ Pub/Sub เป็นแกนหลักส่งข้อความข้าม 19 Microservices
- **ทำไมถึงเลือก:** เพราะต้องการ **Native Fan-out** เมื่อมีข้อความใหม่ 1 ข้อความ ต้องส่งไปทั้ง `Notification-Service`, `Analytics-Service` และ `Search-Indexer`
- **Trade-off:** ยอมรับ Latency ที่เพิ่มขึ้นในระดับหลักสิบถึงร้อย ms (ผู้ใช้แชทไม่รู้สึก) เพื่อไม่ต้องจัดการ Infrastructure ของ Message Broker เอง และเพิ่ม Consumer ใหม่ได้ง่าย

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าต้องทำระบบ "สรุปยอดขายรายปี" โดยอ่านข้อมูลย้อนหลัง 12 เดือนจากคิว Pub/Sub ทำได้ไหม
> 2. ข้อดีที่สุดของ Pub/Sub เมื่อเทียบกับการเขียน API เรียกกันเอง (Direct HTTP) คืออะไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **ไม่ได้** เพราะ Pub/Sub เก็บข้อมูลได้สูงสุดแค่ 31 วัน (ควรย้ายข้อมูลจาก Pub/Sub ลง BigQuery หรือ Cloud Storage เพื่อวิเคราะห์ระยะยาว)
2. **Decoupling & Reliability** ถ้า service ปลายทางล่ม (Down) Pub/Sub จะเก็บข้อความไว้ให้ (Buffer) และส่งใหม่เมื่อปลายทางกลับมา ระบบโดยรวมจึงไม่พังตามกัน (Cascading Failure)

</details>

---

## สะท้อนคิด (Reflect)

"เครื่องมือที่ดีที่สุดคือเครื่องมือที่คุณรู้ว่ามันจะพังตอนไหน" ในระบบปัจจุบัน มีจุดไหนที่ใช้ Pub/Sub เพียงเพราะ "มันง่าย" ทั้งที่จริงต้องการ Latency ต่ำกว่านี้หรือไม่

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-streaming-vs-queuing|Streaming vs. Queuing: Kafka vs. RabbitMQ]]
- [[../Distributed/05-idempotency|Idempotency: มาตรฐานการรับมือการรันงานซ้ำ]]
- [[../Distributed/02-dual-write|ปัญหา Dual Write: การเขียน DB พร้อมส่ง Message]]
