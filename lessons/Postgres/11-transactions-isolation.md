---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# Transactions& Isolation Levels (ความถูกต้องในโลกที่วุ่นวาย)

---

## ปฐมนิเทศ (Orient)

ใน Distributed Systems ข้อมูลถูกแก้พร้อมกันจากหลายทางได้ (Concurrency) คำถามคือ **"ฐานข้อมูลของคุณรับประกันความถูกต้อง (Consistency) ได้แค่ไหน"**

PostgreSQL รองรับ ACID แต่ Isolation Level แต่ละระดับมีราคาที่ต้องจ่าย คือแลกกันระหว่าง **ความถูกต้อง** กับ **ความเร็ว** บทนี้ช่วยตัดสินใจว่าเมื่อไหร่ใช้ค่ามาตรฐาน (Read Committed) และเมื่อไหร่ต้องยกเป็น Serializable

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณทำระบบโอนเงิน (Money Transfer) Transaction มีขั้นตอนดังนี้:
> 1. `SELECT balance FROM accounts WHERE id = 1;` (อ่านได้ 1,000 บาท)
> 2. ตรวจใน Code ว่ายอดพอไหม (1,000 >= 100) แล้วได้ "พอ"
> 3. `UPDATE accounts SET balance = balance - 100 WHERE id = 1;`
>
> **คำถาม:** ถ้ามี 2 Transaction ทำแบบเดียวกันนี้ "พร้อมกัน" เป๊ะ ยอดเงินมีโอกาสติดลบไหม ทั้งที่ Postgres เป็น ACID

**หยุดคิดสักครู่** ACID รับประกันว่า Transaction สำเร็จทั้งหมดหรือไม่สำเร็จเลย แต่รับประกันไหมว่าผลลัพธ์จะตรงกับตรรกะที่คุณเขียน

---

## ผลตอบรับ (Feedback)

| สิ่งที่คุณอาจคิด | การวิเคราะห์ |
|---|---|
| "ไม่ติดลบแน่นอน เพราะมี Transaction ครอบอยู่" | [incorrect] **ผิด** ภายใต้ระดับ **Read Committed** (ค่าเริ่มต้น) ทั้ง 2 อันอ่านยอด 1,000 บาทได้พร้อมกันก่อนมีการ Commit ทั้งคู่เลยคิดว่าเงินพอ และหักจนติดลบ |
| "ต้องใช้ SELECT FOR UPDATE ล็อกแถวไว้" | [correct] **ถูก** แก้ตรงจุดที่สุด (Pessimistic Locking) |
| "เปลี่ยน Isolation Level เป็น Serializable" | [correct] **ถูกในทางทฤษฎี** ฐานข้อมูลรับผิดชอบให้เอง แต่ต้องระวัง Error และต้องมีระบบ Retry |

---

### คำอธิบาย (Explain)

PostgreSQL รองรับ Isolation Level ตามมาตรฐาน SQL โดยใช้ MVCC เพื่อให้การทำงานแบบขนานไม่ทำให้ข้อมูลเสียความถูกต้อง [source: PostgreSQL Documentation — Transaction Isolation]

### 1. 4 ระดับของ Isolation ใน PostgreSQL

| Level | ความเข้มงวด | สรุปสั้น ๆ |
|---|---|---|
| **Read Uncommitted** | ต่ำสุด | ใน Postgres ทำงานเหมือน Read Committed (ไม่มี Dirty Read) |
| **Read Committed** (Default) | ปานกลาง | อ่านได้เฉพาะข้อมูลที่ Commit แล้ว แต่ถ้าอ่านซ้ำใน Transaction เดียวกัน ข้อมูลอาจเปลี่ยน |
| **Repeatable Read** | สูง | อ่านกี่ครั้งใน Transaction เดียวกัน ข้อมูลก็เหมือนเดิมเสมอ |
| **Serializable** | สูงสุด | ผลลัพธ์เหมือนรัน Transaction ทีละอันเรียงกัน (Sequential) |

### 2. ความผิดปกติที่อาจเกิดขึ้น (Anomalies)

- **Dirty Read:** อ่านข้อมูลที่คนอื่นกำลังแก้แต่ยังไม่ Commit (Postgres ป้องกันให้เสมอ)
- **Non-repeatable Read:** อ่านแถวเดิมซ้ำ 2 ครั้งใน Transaction เดียวกันแต่ได้ค่าไม่เท่ากัน
- **Phantom Read:** SELECT ช่วงข้อมูลเดิม 2 ครั้ง แต่ได้จำนวนแถวไม่เท่ากัน (เพราะมีคนแทรกข้อมูลใหม่)
- **Serialization Anomaly:** ผลรวมของระบบผิดพลาด แม้แต่ละ Transaction จะดูถูกต้อง (เช่น โจทย์โอนเงินข้างต้น)

---

## ขยายความ (Extend)

### Serialization Failure: สิ่งที่ต้องเตรียมรับมือ

เมื่อใช้ `SERIALIZABLE` หรือ `REPEATABLE READ` บางครั้ง Postgres จะตอบว่า **"ทำ Transaction นี้ให้สำเร็จไม่ได้ เพราะจะขัดแย้งกับ Transaction อื่น"** (Error 40001)

- **ทางแก้:** Application ต้องมีกลไก **"Retry"** อัตโนมัติเมื่อเจอ Error นี้

### การเลือก Isolation Level ให้เหมาะกับงาน

- **Read Committed:** เป็นค่า Default และพอสำหรับงานส่วนใหญ่ (เร็ว ไม่ซับซ้อน แต่ต้องรับได้กับ Non-repeatable Read)
- **Repeatable Read:** งานทำ Report ที่ต้องการให้ข้อมูลนิ่งตลอดการรัน
- **Serializable:** งานเกี่ยวกับเงินหรือกฎทางธุรกิจซับซ้อนที่พลาดไม่ได้

### Lost Update Protection

ตอน `UPDATE` อย่าเขียนแค่ `SET balance = {new_val}` ให้คำนวณใน SQL เลย:

```sql
UPDATE accounts SET balance = balance - 100 
WHERE id = 1 AND balance >= 100;
-- วิธีนี้จะปลอดภัยกว่ามากแม้จะอยู่ใน Read Committed
```

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. Isolation Level เริ่มต้นของ PostgreSQL คืออะไร
> 2. ความผิดปกติแบบใดที่ `Repeatable Read` ป้องกันได้แต่ `Read Committed` ทำไม่ได้
> 3. ถ้าได้รับ Error `serialization_failure` ควรทำอย่างไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**Read Committed**

**Non-repeatable Read** (และใน Postgres ป้องกัน Phantom Read ได้ด้วย)

**รัน Transaction นั้นใหม่อีกครั้ง (Retry)** จนกว่าจะสำเร็จ

</details>

---

## สะท้อนคิด (Reflect)

ในแอปของคุณ จัดการ "ยอดเงิน" หรือ "จำนวนสินค้าคงเหลือ" ยังไง พึ่งแค่ Isolation Level เริ่มต้น หรือมีการล็อก (Locking) ที่รัดกุมแล้ว ความผิดพลาดแค่ 1 ในล้านครั้งกับเงินอาจเสียหายมาก

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[09-locking-concurrency\|Locking & Concurrency: วิธีใช้ SELECT FOR UPDATE เพื่อเสริมความปลอดภัยให้ Transaction]]
- [[05-vacuum-mvcc\|VACUUM & MVCC: เข้าใจว่า MVCC สร้าง Snapshot ของแต่ละ Transaction อย่างไร]]
- [[12-extensions-ecosystem\|Extensions: เครื่องมือช่วยตรวจสอบความถูกต้องของข้อมูล]]
