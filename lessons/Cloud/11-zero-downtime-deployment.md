---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [devops, system-design, zero-downtime, database-migrations]
prerequisites: [networking/09-load-balancer, core/10-monolith-microservice-monorepo]
---

# Zero Downtime Deployment: เมื่อการอัปเดตระบบต้องไม่สะดุด

---

## ปฐมนิเทศ (Orient)

การกดปุ่ม Deploy แล้วภาวนาไม่ให้ระบบล่มเป็นสัญญาณของ Ops ที่ยังไม่นิ่ง ในระบบขนาดใหญ่ การอัปเดตซอฟต์แวร์ต้องทำได้ตลอดเวลา โดยผู้ใช้ **ไม่รู้สึกถึงความเปลี่ยนแปลง** (Zero Downtime)

ปัญหาจริงไม่ใช่การสลับ Traffic ระหว่างเซิร์ฟเวอร์ แต่คือ **"ความไม่เข้ากันของข้อมูล" (Schema Incompatibility)** เมื่อโค้ดเวอร์ชันใหม่ต้องรันคู่กับฐานข้อมูลเวอร์ชันเก่า (หรือกลับกัน) ระหว่างการเปลี่ยนผ่าน

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณใช้ **Blue-Green Deployment** อัปเดตระบบ E-commerce
> - **โจทย์:** ต้องเปลี่ยนชื่อคอลัมน์จาก `user_name` เป็น `full_name` ในฐานข้อมูล PostgreSQL
> - **สถานะปัจจุบัน:** Blue (v1) รันอยู่และใช้คอลัมน์ `user_name`
>
> **คำถาม:** ถ้ารัน Migration เปลี่ยนชื่อคอลัมน์ (RENAME COLUMN) ทันทีที่เริ่ม Deploy เวอร์ชันใหม่ (Green - v2) ระบบจะเป็นอย่างไร และจะแก้อย่างไรให้ Zero Downtime จริง
>
> **หยุดตรงนี้ก่อน** อย่าเพิ่งตอบว่า "ก็แค่สลับ Traffic ให้เร็ว" เพราะต่อให้สลับใน 1 มิลลิวินาที Blue ที่เหลืออยู่ก็อาจพังไปแล้ว

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "รัน Migration แล้วรีบสลับ Blue เป็น Green" | [incorrect] **พังแน่นอน** ระหว่างที่ Green รัน Health Check เซิร์ฟเวอร์ Blue ที่ยังรับ Traffic อยู่จะ Error ทันที เพราะหาคอลัมน์ `user_name` ไม่เจอ (ชื่อถูกเปลี่ยนไปแล้ว) |
| "เข้า Maintenance Mode สัก 5 นาที" | [incorrect] **ไม่ตรงโจทย์** นี่คือ Downtime แม้จะสั้นก็กระทบ SLA และประสบการณ์ผู้ใช้ |
| "ใช้ท่า Expand-Contract (Parallel Change)" | [correct] **ถูก** ต้อง "แตก (Expand)" ให้ DB รองรับทั้งสองชื่อก่อน แล้วค่อย "หุบ (Contract)" หลังทุกอย่างนิ่ง วิธีนี้ปลอดภัยกว่ามากและเป็นแนวทางมาตรฐาน แต่ไม่ได้ปลอดภัย 100% เอง ต้องมี Dual Write ที่ถูกต้อง, Backfill ที่ไม่ล็อกตารางนาน, และเช็กให้แน่ว่าไม่มีโค้ดเก่าใช้คอลัมน์เดิมก่อน Contract |

**ทำไมการให้เหตุผลแบบนี้สำคัญ** เพราะ Zero Downtime คือเรื่องของ **Backward & Forward Compatibility** อย่ามองแค่สถานะ A ไป B ให้มองสถานะ "A และ B รันพร้อมกัน" (Transient State) ซึ่งเป็นช่วงที่เปราะบางที่สุด

---

### คำอธิบาย (Explain)

การเลือกวิธี Deploy ขึ้นกับงบประมาณและความเสี่ยงที่ยอมรับได้ เป้าหมายคือเปลี่ยนเวอร์ชันโดยไม่กระทบผู้ใช้ [source: AWS Whitepaper: Blue/Green Deployments on AWS]

### 1. ยุทธศาสตร์การ Deploy (Deployment Strategies)

| Strategy | วิธีการ | ข้อดี | สิ่งที่ต้องแลก (Trade-off) |
|---|---|---|---|
| **Rolling Update** | ค่อยๆ เปลี่ยนทีละเครื่องใน Pool | ใช้ทรัพยากรเท่าเดิม | ระบบมี 2 เวอร์ชันรันพร้อมกันนานที่สุด |
| **Blue-Green** | มี Pool ใหม่ (Green) เท่ากับของเดิม (Blue) แล้วสลับทีเดียว | Rollback เร็วมาก (แค่สลับคืน) | ต้องใช้ทรัพยากร x2 (เปลืองเงิน) |
| **Canary** | ปล่อยเวอร์ชันใหม่ให้ผู้ใช้ส่วนน้อยก่อน (เช่น 5-10%) | เจอ Bug เร็วโดยกระทบน้อย | จัดการ Traffic ยาก (ต้องใช้ Sticky Session หรือ Header) |

### 2. หัวใจของ Zero Downtime DB: Expand-Contract Pattern

การเปลี่ยน Schema แบบ Breaking Changes มักแบ่งเป็นขั้นตอนตามนี้ (รายละเอียดแต่ละทีมต่างกันได้ แต่หลักคือ Expand ก่อน Contract ทีหลัง):

1. **Expand (Phase 1):** เพิ่มคอลัมน์ใหม่ (`full_name`) แบบ Nullable ใน DB (ห้ามลบอันเก่า)
2. **Migrate (Phase 2):** อัปเดตโค้ดเวอร์ชันใหม่ให้ **เขียนลงทั้งสองคอลัมน์** (Dual Write) แต่ยังอ่านจากอันเก่า
3. **Backfill (Phase 3):** รันสคริปต์ย้ายข้อมูลจาก `user_name` ไป `full_name` สำหรับข้อมูลเก่า
4. **Switch (Phase 4):** อัปเดตโค้ดให้อ่านและเขียนจาก `full_name` อย่างเดียว
5. **Contract (Phase 5):** เมื่อมั่นใจว่าไม่มีใครใช้ `user_name` แล้ว ค่อย DROP คอลัมน์นั้น

---

## ขยายความ (Extend)

### การจัดการ Stateful Sessions

ถ้าแอปเก็บ Session ไว้ใน Memory (In-memory Session) เมื่อ Deploy และปิดเครื่องเก่า ผู้ใช้จะหลุดทันที (Session Drop)
- **วิธีแก้:** ใช้ **Distributed Session Cache** (เช่น Redis) ให้ทุกเวอร์ชันเข้าถึงข้อมูลเดียวกัน หรือใช้ **Graceful Shutdown** รอให้ Request ที่ค้างอยู่จบก่อนปิดเครื่อง

### Health Checks กับการ Deploy

- **Readiness Probe:** บอก Load Balancer ว่า "พร้อมรับ Traffic แล้ว" (Green ต้องผ่านอันนี้ก่อนที่ Blue จะถูกตัด)
- **Liveness Probe:** บอกระบบว่า "ยังไม่ตาย" (ถ้าพังให้รีสตาร์ท)

**ข้อแนะนำ:** อย่าตั้ง Readiness ให้ผ่านเร็วเกินไป เผื่อเวลาให้แอป Warm-up (เช่น อุ่น Cache หรือเชื่อมต่อ DB) ก่อนรับงานจริง

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าใช้ Blue-Green Deployment แต่ฐานข้อมูลมีตัวเดียว (Single Instance) ยังทำ Zero Downtime ได้ไหม
> 2. ระหว่างทำ Expand-Contract ช่วงไหนเสี่ยงสุดเรื่อง Data Consistency
> 3. ทำไมต้องรอสักพัก (เช่น 1-2 วัน) ก่อนรันขั้นตอน Contract (ลบคอลัมน์เก่า)

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **ได้** แต่ต้องใช้ท่า Expand-Contract เพราะโค้ดทั้ง Blue และ Green ต่อเข้า DB ตัวเดียวกัน
2. **ช่วง Backfill** เพราะข้อมูลอาจเปลี่ยนระหว่างที่สคริปต์รัน (ต้องใช้ Transaction หรือ Dual Write ให้ครอบคลุม)
3. **เพื่อ Rollback** ถ้าเวอร์ชันใหม่มี Bug ร้ายแรงและต้องสลับกลับไป Blue (เวอร์ชันเก่า) ต้องมั่นใจว่า Blue ยังทำงานได้ เพราะคอลัมน์เก่ายังอยู่

</details>

---

## สะท้อนคิด (Reflect)

> ลองนึกถึง Deploy ครั้งที่พังที่สุดของคุณ ปัญหานั้นเกิดจาก "ตัวโค้ด" หรือ "ความไม่เข้ากันของข้อมูลระหว่างเปลี่ยนผ่าน" ถ้าใช้ Expand-Contract จะป้องกันเหตุนั้นได้ไหม

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Networking/09-load-balancer|Load Balancer: ตัวจัดระเบียบ Traffic]]
- [[Distributed/01-self-recovery|Self-Recovery & Health Checks]]
- [[Postgres/11-transactions-isolation|Transactions & Concurrency]]
- [[Distributed/02-dual-write|Dual Write Problem]]

> **อ้างอิง:**
> - [Martin Fowler: Blue Green Deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)
> - [Parallel Change Pattern](https://martinfowler.com/bliki/ParallelChange.html)
> - [AWS Blog: Zero Downtime Database Migrations](https://aws.amazon.com/blogs/database/automating-zero-downtime-database-migrations/)
