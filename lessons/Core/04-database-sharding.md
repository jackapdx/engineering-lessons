---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, database, scalability, sharding, distributed-systems]
prerequisites: [distributed/02-consistency-vs-availability, core/03-cache-invalidation]
---

# Database Sharding (ยุทธศาสตร์การแบ่งส่วนข้อมูล)

---

## ปฐมนิเทศ (Orient)

"Hash ด้วย UserID" เป็นคำตอบพื้นฐานที่ใครก็ตอบได้ แต่ยังไม่พอสำหรับระดับ Senior บทนี้ไปต่อที่ **Consistent Hashing**, **Virtual Nodes**, การรับมือกับ **Hot Keys** และ **Zero-Downtime Resharding** เพื่อให้ระบบขยายได้โดยไม่พังกลางคัน

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** ฐานข้อมูลผู้ใช้โตจาก 1 ล้านเป็น 100 ล้านแถว ตอนนี้คุณ Shard แบบง่ายด้วย `hash(user_id) % 4` แบ่งเป็น 4 Shards (S0, S1, S2, S3) ทุกอย่างปกติ จนความจุเต็ม และต้องเพิ่ม Shard ที่ 5 (S4)
>
> **ข้อจำกัด:**
> - ระบบต้องออนไลน์ตลอด 24 ชั่วโมง (Zero-downtime requirement)
> - ต้องย้ายข้อมูล (Data Migration) ให้น้อยที่สุด เพื่อไม่ให้กระทบระบบที่กำลังทำงาน
>
> **คำถาม:** เมื่อเปลี่ยนสูตรเป็น `hash(user_id) % 5` ข้อมูลเดิมจะเป็นอย่างไร ต้องย้ายกี่เปอร์เซ็นต์ และจะใช้เทคนิคอะไรลดผลกระทบเวลาเพิ่ม Node ในอนาคต
>
> **หยุดตรงนี้ก่อน** ลองคำนวณในใจว่าการเปลี่ยนตัวหาร (Modulo) ทำให้ผลลัพธ์เปลี่ยนกี่ %

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "ย้ายข้อมูลเฉพาะส่วนต่าง" | [partial] **เข้าใจผิด** ใช้ Modulo ปกติ (`% N`) เมื่อ N เปลี่ยน ค่าที่ได้เปลี่ยนเกือบทั้งหมด จาก 4 เป็น 5 Shard ข้อมูลประมาณ 80% ต้องย้าย โหลดจะสูงจนระบบล่ม |
| "ทำ Migration ตอนเที่ยงคืน" | [partial] **ใช้ไม่ได้กับระบบ Global Scale** ผู้ใช้เข้าตลอด 24 ชั่วโมงจึงไม่มีช่วงเที่ยงคืนจริง และ Downtime นานคือความล้มเหลวทางธุรกิจ |
| "ใช้ Consistent Hashing" | [correct] **ถูก** เมื่อเพิ่ม Node ที่ N+1 ย้ายข้อมูลโดยเฉลี่ยแค่ประมาณ `1/(N+1)` (ในกรณีนี้ ~20%) และทำได้โดยไม่ต้องหยุดระบบ ถ้าออกแบบ Rebalance ดีๆ |

**ทำไมการให้เหตุผลแบบนี้สำคัญ** เพราะต้องคิดต่อจากการ "เริ่มระบบ" ไปถึงการบำรุงรักษาและการเติบโต (Scaling State) ถ้าไม่เตรียมรับ Resharding ไว้ก่อน โปรเจกต์จะติดปัญหาตอนโต

---

## คำอธิบาย (Explain)

### ปัญหาของ `hash % N`

เมื่อเปลี่ยนจำนวน Shard (N) สูตรคำนวณเปลี่ยนทันที:
- **เดิม:** `hash(42) % 4 = 2` (อยู่ Shard 2)
- **ใหม่:** `hash(42) % 5 = 2` (บังเอิญอยู่ที่เดิม)
- **ปัญหา:** `hash(44) % 4 = 0` แต่ `hash(44) % 5 = 4` (**ต้องย้าย**)

ถ้าคีย์กระจายสม่ำเสมอ การเพิ่มจาก N เป็น N+1 Shard ด้วย `hash % N` ทำให้คีย์ที่อยู่ที่เดิมเหลือประมาณ `1/(N+1)` ดังนั้นคีย์ที่ต้องย้ายคือ `N/(N+1)` (สูตร `(N-1)/N` ใช้เมื่อ N คือจำนวน Shard ใหม่ เช่น เพิ่มจาก 4 เป็น 5 Shard ย้าย `4/5` = **80%**) ตัวเลขนี้คำนวณเองจากสมการ Modulo ไม่ใช่ตัวเลขที่ตำราระบุ ตำรา DDIA Ch. 6 เพียงชี้ว่า `hash mod N` ทำให้ต้องย้ายคีย์เกินจำเป็น [source: Designing Data-Intensive Applications, Ch. 6]

### Consistent Hashing

แทนที่จะ Map คีย์ไปหา Shard โดยตรง ให้ใช้ **"วงแหวน (Ring)"**:
1. **Hash ทั้ง Shard และ Key** ลงบนวงแหวนเดียวกัน (ค่า 0 ถึง 2^32-1)
2. **Clockwise Rule:** คีย์ถูกเก็บใน Shard ที่อยู่ "ถัดไปตามเข็มนาฬิกา"
3. **Virtual Nodes:** Shard จริงหนึ่งตัวถูก Hash ลงหลายจุดบนวงแหวน เพื่อกระจายโหลดให้สมดุล (Balance Load)

**ข้อดี:** เมื่อเพิ่ม Shard ใหม่ ข้อมูลที่ต้องย้ายโดยเฉลี่ยเหลือประมาณ `1/(N+1)` ของทั้งหมด (N คือจำนวน Shard เดิม) และย้ายเฉพาะคีย์ที่ตกไปอยู่ใน Shard ใหม่ ถ้าไม่ใช้ Virtual Nodes สัดส่วนจริงอาจเบี่ยงจากค่าเฉลี่ยมาก

---

## ขยายความ (Extend)

### 4 ความท้าทายและวิธีแก้

| ปัญหา (Challenge) | แนวทางแก้ไข (Solution) | สิ่งที่ต้องแลก (Trade-off) |
|:---|:---|---|
| **Hot Keys (Celebrity)** | แยก Hot Users ไปอยู่ Dedicated Shard/Replica พิเศษ | Logic การเลือก Shard ซับซ้อนขึ้น |
| **Cross-shard Joins** | ทำ **Denormalization** หรือ Join ที่ระดับ Application | เปลืองพื้นที่เก็บข้อมูล และต้องจัดการความสอดคล้องเอง |
| **Global Unique IDs** | ใช้ [[Distributed/10-distributed-id-generation|Snowflake ID]] (Timestamp + MachineID) | ต้องมีระบบ ID Generator ที่เชื่อถือได้เพิ่ม |
| **Distributed Transactions** | ใช้ **Saga Pattern** หรือ Event-driven | พัฒนายากขึ้น และระบบเป็น Eventual Consistency |

### Snowflake ID

ให้แต่ละ Shard สร้าง ID เองได้โดยไม่ซ้ำข้ามเครื่อง (รายละเอียดที่ [[Distributed/10-distributed-id-generation|บทที่ 10: Distributed ID Generation]]):
- **Timestamp (41 bits):** เรียงตามเวลาได้
- **Machine ID (10 bits):** รองรับ 1,024 เครื่อง
- **Sequence (12 bits):** รองรับ 4,096 ID ต่อ 1 มิลลิวินาที

---

## จุดตรวจสอบ (Checkpoint)

<blockquote>
<strong>Quick Check:</strong>
1. ถ้ามี 10 Shards และต้องการเพิ่มเป็น 11 Consistent Hashing ต้องย้ายข้อมูลกี่ % เมื่อเทียบกับ Modulo ปกติ
2. "Virtual Nodes" ใน Consistent Hashing ช่วยแก้ปัญหาเรื่องอะไร
</blockquote>

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Consistent Hashing ย้าย ~9% (1/11)** ส่วน Modulo ปกติย้าย **~91% (10/11)**
2. **ช่วยเรื่อง Load Balancing** ถ้าจุดบนวงแหวนมีน้อย Shard หนึ่งอาจรับช่วงข้อมูล (Range) กว้างกว่า Shard อื่น การเพิ่ม Virtual Nodes ช่วยเฉลี่ยพื้นที่บนวงแหวนให้เท่ากันขึ้น

</details>

---

## สะท้อนคิด (Reflect)

<blockquote>
ฐานข้อมูลที่คุณใช้อยู่ ถ้าพรุ่งนี้ Traffic พุ่งขึ้น 100 เท่า คุณจะ Shard อย่างไรโดยไม่ให้ธุรกิจหยุด และจะจัดการความสัมพันธ์ของข้อมูล (Relationships) อย่างไรเมื่อข้อมูลไม่ได้อยู่เครื่องเดียวกันแล้ว
</blockquote>

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Distributed/02-consistency-vs-availability|CAP Theorem: เมื่อข้อมูลกระจายตัว Consistency จะเป็นอย่างไร]]
- [[03-cache-invalidation|Cache Invalidation: การใช้แคชเพื่อลดภาระ DB]]
- [[Postgres/01-table-partitioning|Table Partitioning: ขั้นตอนแรกก่อนไปถึง Sharding ใน Postgres]]
- [[Distributed/10-distributed-id-generation|Distributed ID Generation: UUID vs Snowflake]]
