---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, distributed, patterns, idempotency]
prerequisites: []
---
# Idempotency (การทำงานซ้ำที่ให้ผลลัพธ์เดิม)

---

## ปฐมนิเทศ (Orient)

ใน Distributed Systems ของพังเป็นเรื่องปกติ เครือข่ายหลุด server restart หรือ request timeout ได้ทุกเมื่อ ผลที่ตามมาคือ client ต้อง retry และการ retry ทำให้งานเดิมถูกทำซ้ำ ลูกค้าโดนหักเงินสองรอบ หรือของถูกส่งซ้ำสองชิ้น

ทางออกคือออกแบบให้คำสั่งเป็น **Idempotent** เรียกคำสั่งเดิมกี่ครั้ง ผลสุดท้ายต้องเท่ากับเรียกครั้งเดียว บทนี้ให้คุณลองแก้โจทย์เองก่อน แล้วค่อยดูว่าแต่ละวิธีพลาดตรงไหน

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบ "Wallet" ของแอปสั่งอาหาร ลูกค้ากด "ชำระเงิน" แล้วแอปเรียก API `/v1/payments/withdraw`
>
> **ปัญหา:** สัญญาณ 5G ไม่นิ่ง แอปหมุนค้าง 10 วินาทีจน timeout ลูกค้าเลยกด "ชำระเงิน" ซ้ำอีกรอบ
>
> **คำถาม:** ถ้า API ทำแค่ `UPDATE balances SET amount = amount - 100 WHERE user_id = 1` จะเกิดอะไรขึ้น แล้วคุณจะแก้ยังไงโดยไม่ต้องหวังว่าเน็ตจะดีขึ้น

**หยุดตรงนี้ก่อน** ลองคิดวิธีของคุณเอง จะเป็นคำสั่ง SQL หรือแนวทางออกแบบก็ได้

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "เช็คยอดเงินก่อนหัก" | [incorrect] **เสี่ยงมาก** ถ้า 2 request เข้ามาพร้อมกัน จะเกิด Race Condition (Read-Modify-Write) |
| "ใช้ Database Transaction" | [partial] **เกือบถูก** Transaction ทำให้ข้อมูลในรอบเดียวถูกต้อง แต่ถ้า client ส่งมาสองรอบแยกกัน Transaction ก็ช่วยไม่ได้ |
| "ใช้ Idempotency Key (UUID)" | [correct] **ถูก** ให้ client ส่ง key ที่ไม่ซ้ำมากับ request แล้ว server เช็คว่า key นี้เคยประมวลผลแล้วหรือยัง วิธีนี้เป็นมาตรฐานที่ใช้กันทั่วไป |

**ทำไมหลายคนพลาด** เพราะเรามักคิดแค่ Happy Path แล้วลืมว่าใน Distributed Systems การได้ message เดิมซ้ำ (At-least-once delivery) เลี่ยงไม่ได้

---

## คำอธิบาย (Explain)

### ปัญหาหลัก

ถ้าระบบรับประกันแค่ At-least-once delivery message เดิมจะมาซ้ำได้ สิ่งที่เราคุมได้คือทำให้การประมวลผลซ้ำไม่เปลี่ยนผลลัพธ์ [source: Stripe Blog: Designing robust and predictable APIs with idempotency]

### คำสั่งแบบไหน Idempotent

| ประเภท | ตัวอย่างคำสั่ง | Idempotent ไหม |
|:---:|---|:---:|
| **Absolute Set** | `SET x = 10` | ใช่ ทำกี่ครั้ง x ก็เป็น 10 |
| **Incremental** | `SET x = x + 1` | ไม่ใช่ ทำซ้ำแล้ว x เพิ่มเรื่อย ๆ |
| **Delete** | `DELETE FROM users WHERE id = 5` | ใช่ ครั้งแรกลบจริง ครั้งที่สองก็ไม่มีให้ลบอยู่แล้ว |
| **Create** | `INSERT INTO orders (...)` | ไม่ใช่ ถ้าไม่มี Unique Constraint จะได้ record ซ้ำ |

### วิธีทำให้ Idempotent ในทางปฏิบัติ

**Idempotency Key (ใช้บ่อยที่สุด)**
- Client สร้าง UUID ให้ทุก transaction
- Server เก็บ key ลงตาราง `idempotency_keys` พร้อมผลลัพธ์
- ถ้า key เดิมมาซ้ำ ให้คืนผลลัพธ์เดิมจาก DB ทันที ไม่ต้องประมวลผลใหม่

**Unique Constraints (ระดับ Database)**
- ใช้ `UNIQUE INDEX` กับฟิลด์ที่รวมกันแล้วต้องไม่ซ้ำ เช่น `user_id` กับ `order_ref`
- ใช้ `ON CONFLICT DO NOTHING` หรือ `ON CONFLICT DO UPDATE` (Upsert)

**State Machine Validation**
- เช็คสถานะก่อนทำงาน เช่น จ่ายเงินได้เฉพาะ Order ที่ยังเป็น `PENDING`
- `UPDATE orders SET status = 'PAID' WHERE id = 1 AND status = 'PENDING'`

---

## ขยายความ (Extend)

### Idempotent Consumer สำหรับ Kafka และ Pub/Sub

ระบบ Messaging ส่วนใหญ่ให้ **At-least-once delivery** Consumer จึงอาจได้ message เดิมซ้ำ

แพตเทิร์นที่ใช้กัน:

```typescript
async function processOrder(message: Message) {
  const { orderId, idempotencyKey } = message.data;

  // 1. เช็คตาราง idempotency ก่อน (หรือใช้ Redis)
  const processed = await db.idempotency.findUnique({ where: { key: idempotencyKey } });
  if (processed) return processed.result;

  // 2. ประมวลผลใน Transaction เดียวกับที่บันทึก key (key ต้องมี Unique Constraint กันสองงานที่ผ่านขั้น 1 พร้อมกัน)
  return await db.$transaction(async (tx) => {
    const result = await tx.order.create({ data: { id: orderId, ... } });
    await tx.idempotency.create({ data: { key: idempotencyKey, result } });
    return result;
  });
}
```

### ระวัง Side Effect ที่ไม่ใช่ Database

ถ้าฟังก์ชันต้อง **ส่ง email** หรือ **เรียก API ภายนอก** เช่น Stripe API ปลายทางต้องรองรับ Idempotency Key ด้วย Stripe รับ key ผ่าน HTTP header `Idempotency-Key` สำหรับ POST request (GET และ DELETE เป็น Idempotent อยู่แล้ว) ผู้ให้บริการรายอื่นบางเจ้ามีกลไกคล้ายกัน แต่ชื่อ header และกติกาต่างกัน ต้องอ่านเอกสารของแต่ละเจ้า [source: Stripe Docs: Idempotent requests]

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. คำสั่ง `UPDATE users SET points = 100 WHERE id = 1` เป็น Idempotent ไหม
> 2. ใน API ชำระเงิน ใครควรสร้าง Idempotency Key ระหว่าง Client กับ Server
> 3. ทำไมใช้แค่ `INSERT IGNORE` ถึงยังไม่พอสำหรับ Idempotency ที่สมบูรณ์

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**เป็น Idempotent** เพราะรันกี่ครั้ง `points` ก็ยังเป็น 100 ต่างจาก `points = points + 100`

**Client** ควรเป็นคนสร้าง เพราะ client รู้ว่าการกดครั้งนั้นคือ "ความตั้งใจ (Intent)" เดิม แม้จะ retry เอง

เพราะ `INSERT IGNORE` แค่กัน error แต่ไม่ได้คืน response เดิมให้ client ซึ่งอาจทำให้ client สับสน

</details>

---

## สะท้อนคิด (Reflect)

ลองนึกถึงระบบที่คุณทำอยู่ มี API ไหนที่ถูกเรียกซ้ำแล้วข้อมูลพังไหม คุณพึ่งแค่ UI เช่น disable ปุ่มหลังกดหรือเปล่า จำไว้ว่า UI validation ไม่ใช่ทั้ง Security และ Reliability

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-consistency-vs-availability|CAP Theorem และ Reliability]]
- [[Distributed/02-dual-write|Dual Write: เมื่อการเขียน 2 ที่พร้อมกันต้องการ Idempotency]]
- [[Distributed/12-distributed-transactions|Distributed Transactions: Saga และการรันชดเชยข้อมูล]]
- [[Messaging/01-google-pubsub|Google Pub/Sub: การรับมือกับ Message ซ้ำ]]
- [[Workers/02-bullmq-redis-performance|Worker & Idempotency: การรันงานซ้ำอย่างปลอดภัย]]
