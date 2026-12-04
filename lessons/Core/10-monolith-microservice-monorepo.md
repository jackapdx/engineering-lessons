---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, architecture, microservices, monorepo]
prerequisites: []
---

# Monolith, Microservices & Monorepo: การจัดระเบียบโค้ดและระบบ

---

## ปฐมนิเทศ (Orient)

ความเข้าใจผิดที่พบบ่อยในการออกแบบระบบคือสับสนระหว่าง **"วิธีเก็บโค้ด" (Code Organization)** กับ **"วิธีรันระบบ" (Runtime Architecture)**

หลายทีมเลือก **Microservices** เพราะหวังแก้ปัญหาโค้ดยุ่ง แต่กลับได้ความยุ่งบนเครือข่ายแทน บางทีมทำ **Monorepo** แต่เผลอได้ **Distributed Monolith** ที่รวมจุดอ่อนของทั้งสองแบบ บทนี้ช่วยแยกสองเรื่องนี้ แล้วเลือกโครงสร้างให้เหมาะกับ "ขนาดทีม" และ "ความซับซ้อนของธุรกิจ"

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณคุมทีมวิศวกร 20 คน (3 ทีมย่อย) สร้างแอปพลิเคชัน E-commerce
> - **ปัญหาปัจจุบัน:** โค้ดปนกันมั่ว (Spaghetti Code) แก้จุดเดียวกระทบส่วนอื่นแบบคาดเดาไม่ได้
> - **โจทย์:** ต้องการ Deploy เร็ว (Agility) และความเป็นเจ้าของโค้ดที่ชัด (Code Ownership)
> - **ข้อจำกัด:** ทีม DevOps มี 1 คน และยังไม่มีระบบ Automated Monitoring/Tracing ที่แข็งแรง
>
> **คำถาม:** คุณจะเลือกแนวทางไหนเพื่อให้ทีมส่งฟีเจอร์ได้เร็วที่สุด โดยไม่เพิ่มภาระดูแลระบบเกินตัว
> 1. แตกเป็น **Microservices** แยก Repo ตามทีม (Polyrepo)
> 2. ออกแบบเป็น **Modular Monolith** ใน Monorepo
> 3. ทำ **Microservices** ทั้งหมดใน Monorepo เดียวกัน
>
> **หยุดตรงนี้ก่อน** อย่าเพิ่งเลือก "Microservices" เพียงเพราะฟังดูทันสมัย

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "Microservices (ทั้ง Polyrepo หรือ Monorepo)" | [partial] **ระวัง เสี่ยง Over-engineering** ทีม 20 คนกับ DevOps 1 คน การจัดการ Network Latency, Distributed Auth และ Transaction Consistency จะกินเวลาทีมไปมาก (สัดส่วนที่แน่นอนขึ้นกับทีม) คุณมักจะ Deploy ช้ากว่าเดิมเพราะต้องแบก "Distributed Tax" |
| "Modular Monolith ใน Monorepo" | [correct] **ถูก** แยกโค้ดเป็นสัดส่วน (Logical Isolation) ทำให้ Code Ownership ชัด แต่ยังรันเป็นก้อนเดียว (Monolith) ลดภาระ DevOps และเลี่ยงความซับซ้อนของเครือข่ายไปจนกว่าจะจำเป็นจริง |
| "Monolith แบบดั้งเดิม" | [incorrect] **ไม่ตอบโจทย์** ปัญหา Spaghetti Code จะยังอยู่ถ้าไม่บังคับโครงสร้าง (Modularization) ให้ชัด |

**ทำไมการให้เหตุผลแบบนี้สำคัญ** เพราะเลือกตาม **"ขีดความสามารถในการปฏิบัติงาน (Operational Capacity)"** ของทีม ไม่ใช่ตามกระแส ถ้าใช้ Microservices ทั้งที่ Infra ไม่พร้อม ทีมจะเสียเวลาไปกับการดูแลระบบมากกว่าการทำฟีเจอร์

---

## คำอธิบาย (Explain)

### 1. Runtime Architecture: Monolith vs. Microservices

คือการตัดสินใจว่า **"ตอนรันระบบ อยู่ใน Process เดียวกันหรือไม่"**

- **Monolith:** ทุกฟังก์ชันรันใน Binary/Container เดียวกัน
  - **ข้อดี:** พัฒนา ทดสอบ และ Debug ง่าย, Latency ต่ำ (Function Call), Data Integrity สูง (ACID Transactions)
  - **ข้อเสีย:** Scalability ต่ำ (ต้อง Scale ทั้งก้อน), Deployment นาน, ผูกกับเทคโนโลยีเดียว (Lock-in)
- **Microservices:** แยกฟังก์ชันเป็นเซอร์วิสเล็กๆ คุยกันผ่าน Network (HTTP/gRPC/Messaging)
  - **ข้อดี:** Scale แยกส่วนได้, Deploy แยกส่วนได้ (Agility), เลือกเทคโนโลยีที่เหมาะกับงานได้
  - **ข้อเสีย:** **Operational Complexity สูงมาก**, Network Latency, จัดการ Distributed Transactions และ Consistency ยาก

### 2. Code Organization: Monorepo vs. Polyrepo

คือการตัดสินใจว่า **"โค้ดทั้งหมดอยู่ที่ไหน"**

- **Polyrepo (Multi-repo):** 1 เซอร์วิส = 1 Repo
  - **ข้อดี:** สิทธิการเข้าถึงชัด (Isolation), Tooling ต่อ Repo เบาและเร็ว
  - **ข้อเสีย:** แชร์โค้ดยาก (ต้องทำ Private NPM/NuGet), จัดการ Version ของ Library ข้ามระบบยาก
- **Monorepo:** ทุกเซอร์วิสและ Library อยู่ใน Repo เดียวกัน
  - **ข้อดี:** แชร์โค้ดง่าย, ทำ Atomic Changes ได้ (แก้ที่เดียว อัปเดตทุกเซอร์วิส), Tooling สอดคล้องกันทั้งบริษัท
  - **ข้อเสีย:** ต้องใช้ Tooling เฉพาะทาง (เช่น Nx, Turbo, Bazel), คุมสิทธิการเข้าถึงยาก (ทุกคนเห็นโค้ดหมด)

### 3. ตารางสรุปการตัดสินใจ

| มิติ | Monolith | Microservices |
|---|---|---|
| **ขนาดทีมที่แนะนำ** | 1 - 15 คน | 20 คนขึ้นไป (แยกทีมชัดเจน) |
| **ความเร็วในการเริ่ม** | สูงมาก | ต่ำ (ต้องวาง Infra เยอะ) |
| **การจัดการข้อมูล** | ง่าย (Centralized DB) | ยาก (Decentralized/Eventual Consistency) |
| **Infrastructure** | ง่าย | ซับซ้อน (K8s, Service Mesh, Logging) |

---

## ขยายความ (Extend)

### กับดักที่พบบ่อย: Distributed Monolith

คุณแยกเป็น Microservices แต่ทุกเซอร์วิสต้อง **Deploy พร้อมกัน** เสมอ เพราะโค้ดผูกกันแน่น (Tight Coupling) ผ่าน API ที่เปลี่ยนบ่อยเกินไป
- **ผลลัพธ์:** ได้ความช้าของ Monolith บวกความซับซ้อนของ Microservices โดยไม่ได้ข้อดีของทั้งสองอย่าง

### ทางเลือกที่สาม: Modular Monolith

Monolith ที่มีวินัย แยก Module ชัดผ่าน Interface และห้ามเรียกข้ามกันมั่ว
- **เป้าหมาย:** ได้ระเบียบแบบ Microservices แต่รันใน Process เดียวเพื่อความง่ายและเร็ว เหมาะกับทีมขนาดกลางที่ต้องการ Agility แต่ไม่อยากจ่าย "Distributed Tax"

### เมื่อไหร่ควรเปลี่ยน (The Tipping Point)

อย่าใช้ Microservices จนกว่า **"ความเจ็บปวดจากการรอคิว Deploy ใน Monolith จะมากกว่าความเจ็บปวดจากการจัดการ Microservices"**

Segment เล่าว่าแยกแต่ละ Destination เป็น Service และ Repo ของตัวเอง จนมี Service เกิน 140 ตัว ภาระดูแลเพิ่มขึ้นตามจำนวน Destination วิศวกร 3 คนใช้เวลาส่วนใหญ่ไปกับการดูแลระบบให้รอด ทีมจึงรวมกลับเป็น Service เดียวและ Repo เดียว โดยยอมรับ Trade-off เช่น Fault Isolation ยากขึ้น [source: Twilio Segment Blog: Goodbye Microservices]

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าทีมมี 5 คน และต้องสร้าง MVP ที่ออกฟีเจอร์ใหม่ทุกสัปดาห์ ควรใช้แบบไหน
> 2. **Microservices** ต่างจาก **SOA (Service-Oriented Architecture)** อย่างไร (ใบ้: ขนาดและความเป็นเจ้าของข้อมูล)
> 3. การทำ **Monorepo** จำเป็นต้องใช้สถาปัตยกรรมแบบ **Monolith** เสมอไหม

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Monolith** (หรือ Modular Monolith) เพราะช่วงเริ่มต้น ความเร็วในการแก้ไขและทดสอบสำคัญกว่าการ Scale แยกส่วน
2. **Microservices** เน้นความเป็นเจ้าของข้อมูลเต็มที่ (Database per Service) และความอิสระ ส่วน **SOA** มักแชร์ Database ร่วมกันและมีความเป็นองค์กร (Enterprise) สูงกว่า
3. **ไม่จำเป็น** Monorepo เป็นแค่วิธีเก็บโค้ด จะเก็บ Microservices หลายตัวไว้ใน Monorepo เดียวก็ได้ Google เก็บโค้ดส่วนใหญ่ไว้ใน Repository เดียว (ราว 2 พันล้านบรรทัดตามบทความปี 2016) และ Uber เขียนว่าใช้ Monorepo กับ Microservices จำนวนหลักพัน [source: CACM: Why Google Stores Billions of Lines of Code in a Single Repository] [source: Uber Engineering Blog: Controlling the Rollout of Large-Scale Monorepo Changes]

</details>

---

## สะท้อนคิด (Reflect)

> ระบบของคุณเป็น "Microservices จริงๆ" หรือเป็นแค่ "Monolith ที่ถูกหั่นเป็นชิ้นแล้วคุยกันผ่าน Network" ลองดูว่าถ้าต้องแก้ฟีเจอร์หนึ่ง ต้องแก้กี่เซอร์วิส และต้อง Deploy พร้อมกันกี่ตัว

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[Distributed/04-spof|SPOF: ความเสี่ยงในระบบกระจาย]]
- [[Distributed/02-dual-write|Dual Write: เมื่อข้อมูลกระจายอยู่หลายที่]]
- [[01-trade-off-articulation|Trade-off Articulation: การให้เหตุผลเชิงสถาปัตยกรรม]]
- [[../Networking/09-load-balancer|Load Balancer: ประตูหน้าของ Microservices]]
