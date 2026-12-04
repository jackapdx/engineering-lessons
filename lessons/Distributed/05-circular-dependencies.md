---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [distributed-systems, reliability, infrastructure]
---

# วงจรประตูปิดตาย: ปัญหา Circular Dependencies ในระดับ Infra

---

## ปฐมนิเทศ (Orient)

*"คุณจะเข้าบ้านได้อย่างไร ถ้ากุญแจบ้านถูกเก็บไว้ในตู้เซฟที่เปิดได้ด้วยรีโมทซึ่งต้องใช้ Wi-Fi ในบ้านเท่านั้น?"* โจทย์นี้เกิดขึ้นจริงกับ **Meta (Facebook)** ในปี 2021 ระบบล่มจนวิศวกรเข้าออฟฟิศไม่ได้ และแก้อะไรไม่ได้ เพราะ "ทางแก้" ต้องพึ่งพา "ระบบที่พังอยู่" บทนี้สอนวิธีออกแบบระบบให้พ้นจากวงจรประตูปิดตาย (Circular Dependency)

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบ "Self-healing Infrastructure" ที่ใช้ AI ตรวจจับบั๊กและ Restart เซอร์วิสอัตโนมัติ
> - เซอร์วิส **AI-Monitor** คอยสั่ง Restart เซอร์วิสอื่น ๆ
> - เซอร์วิส **API-Gateway** เป็นทางผ่านเดียวที่ใช้สั่งการเซิร์ฟเวอร์ได้
> - **AI-Monitor** ต้องรันอยู่บน Infrastructure ที่จัดการโดย **API-Gateway**
>
> **คำถาม:** จะเกิดอะไรขึ้นถ้า **API-Gateway** พัง และจะกู้ระบบกลับมาได้อย่างไรถ้า AI-Monitor พังตามไปด้วย
>
> **หยุดตรงนี้ก่อน** ลองวาดแผนผังความสัมพันธ์ในหัวดู

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ก็แค่ไป Restart API-Gateway แมนนวล" | [partial] **ยากกว่าที่คิด** ถ้าคำสั่งแมนนวลต้องผ่าน API-Gateway หรือต้องใช้ระบบ Auth ที่พังอยู่ ก็เข้าถึงไม่ได้เลย |
| "ทำระบบสำรอง (Redundancy)" | [partial] **ยังไม่พอ** ถ้าตัวสำรองพึ่ง Dependency ชุดเดียวกัน (เช่น DNS เดียวกัน) ก็จะพังตามกันหมด |
| "ออกแบบ Level 0 Service" | [correct] **ถูก** ต้องมีเซอร์วิสที่ "ไม่พึ่งพาใครเลย" และสั่งการได้ผ่านทางลับ (Out-of-band) |

**หลายคนพลาดเพราะ** มองระบบเป็นชั้น ๆ (Layered) แต่ลืมว่าบางครั้งชั้นล่างสุดกลับไปพึ่งสิ่งที่อยู่ชั้นบนสุด (Circular)

---

### คำอธิบาย (Explain)

Circular Dependency คือสถานการณ์ที่ระบบสองส่วนขึ้นไปพึ่งพากันเอง จนกู้ระบบกลับมาไม่ได้เมื่อเกิดความผิดพลาดพร้อมกัน [source: Meta Engineering — Understanding the 2021 Service Outage]

### 1. วงจรหายนะ (The Deadlock Cycle)

ในเหตุการณ์ของ Meta
- **BGP (Network)** พัง ทำให้เข้าถึง Data Center ไม่ได้
- **DNS** อยู่ใน Data Center นั้น เมื่อ Network พัง DNS ก็หาไม่เจอ
- **Internal Tools** (Slack, Workplace) พึ่งพา DNS เมื่อ DNS พัง วิศวกรก็คุยกันไม่ได้
- **Door Badges** (บัตรพนักงาน) พึ่งพา Network วิศวกรจึงเข้า Data Center ไปแก้ Router ไม่ได้

นี่คือ **Circular Dependency** แบบสมบูรณ์ คือต้องมี Network เพื่อแก้ Network

### 2. วิธีแก้: Level 0 Architecture

ในระบบที่ซับซ้อน ให้แบ่ง Priority ของ Dependency
- **Level 0 (Bootstrap):** เซอร์วิสที่ต้องทำงานได้โดยไม่พึ่งใคร (เช่น Local Auth, Hard-coded IPs)
- **Level 1 (Core):** เซอร์วิสพื้นฐาน (DNS, Database, Network)
- **Level 2 (Application):** เซอร์วิสของผู้ใช้งาน

**กฎ:** Level 0 ห้ามพึ่งพา Level 1 และ Level 1 ห้ามพึ่งพา Level 2

---

## ขยายความ (Extend)

### Out-of-band Management: ทางลับสำหรับ Engineer

อย่าให้ "ทางเข้าหลัก" เป็นทางเดียวที่เข้าถึงระบบได้
- **Serial Console / IPMI:** เข้าถึง Server ผ่านสายแลนแยก ไม่ผ่าน Network หลัก
- **Static Configurations:** มีไฟล์คอนฟิกที่รันได้ทันที ไม่ต้องดึงจาก Cloud หรือ Database
- **Emergency Access:** ระบบกุญแจแมนนวล หรือบัตรพนักงานที่ใช้ได้แม้ Offline

### การทำ Dependency Mapping

ใช้เครื่องมือหรือวาด Diagram เพื่อหา **"Hidden Circles"**
- **Auth Cycle:** App เรียก Auth Service แต่ Auth Service ต้องรันบน App Engine ที่ต้องใช้ Auth เพื่อ Start
- **Logging Cycle:** ระบบเขียน Error ลง Kafka แต่ Kafka ล่มเพราะ Disk เต็ม จาก Log Error ของระบบเอง

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. ในเหตุการณ์ Meta อะไรทำให้วิศวกร "เข้าบ้านไม่ได้" (เข้า Data Center ไม่ได้)
2. "Out-of-band Management" หมายถึงอะไรในบริบทของ Reliability
3. ทำไมการมี Backup หลายตัว (Redundancy) ถึงไม่ช่วยแก้ Circular Dependency

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **ระบบบัตรพนักงาน (Badge Reader)** พึ่งพา Network หลักที่ล่มอยู่ ระบบยืนยันตัวตนจึงใช้งานไม่ได้
2. **ช่องทางสื่อสารหรือสั่งการที่แยกขาด** จากระบบหลัก (เช่น Network พิเศษสำหรับจัดการ Server โดยเฉพาะ)
3. ถ้าทุกตัว (รวมถึงตัว Backup) **ติดอยู่ในวงจร Dependency เดียวกัน** ก็จะพังพร้อมกันทั้งหมด

</details>

---

## สะท้อนคิด (Reflect)

> ในโปรเจกต์ของคุณ มีระบบไหนที่ "เข้าไม่ถึง" ถ้า Domain Name (DNS) พังไหม ถ้า Database Start ไม่ได้ คุณมีทางแก้โดยไม่ใช้ Tool ที่พึ่ง Database นั้นหรือเปล่า ระบบที่กู้คืนได้ (Recoverable) สำคัญพอ ๆ กับระบบที่ไม่พัง

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[04-spof\|Single Point of Failure: จุดอ่อนเดียวที่ทำลายทั้งระบบ]]
- [[../Postgres/06-connection-pooling-replicas\|การจัดการ Database ในสภาวะวิกฤต]]
