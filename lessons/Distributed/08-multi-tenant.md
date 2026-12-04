---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, distributed-systems, saas, architecture]
---

# Multi-Tenant Architecture (การออกแบบระบบสำหรับลูกค้าหลายราย)

---

## ปฐมนิเทศ (Orient)

การเปลี่ยนจากระบบที่รันให้ลูกค้าคนเดียว (Single Tenant) เป็นระบบ SaaS ที่รองรับลูกค้าหมื่นราย (Multi-Tenant) บนโครงสร้างพื้นฐานเดียวกันไม่ง่าย บทนี้ดูวิธีจัดการความปลอดภัย ความเป็นส่วนตัวของข้อมูล และปัญหา "เพื่อนบ้านเสียงดัง" (Noisy Neighbor) ที่ทำให้ลูกค้ารายอื่นใช้งานไม่ได้

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณเป็น Lead Engineer ของระบบ CRM แบบ SaaS ตอนนี้มีลูกค้า 500 ราย ข้อมูลทั้งหมดอยู่ใน **ฐานข้อมูลตัวเดียวกัน** และแยกข้อมูลด้วยคอลัมน์ `tenant_id` วันหนึ่ง **ลูกค้า A** (บริษัทใหญ่) รัน Report หนักจนฐานข้อมูล CPU พุ่งไป 100% ทำให้ **ลูกค้า B, C, D** (บริษัทเล็ก) เข้าระบบไม่ได้เลย
>
> **ข้อจำกัด:**
> - งบจำกัด ซื้อ DB แยกให้ลูกค้าทุกรายไม่ได้
> - ลูกค้ารายใหญ่ที่สุดต้องการ SLA 99.99% และ Data Isolation สูงสุด
> - ทีม Ops มีแค่ 3 คน ต้องดูแลให้ง่ายที่สุด
>
> **คำถาม:** คุณจะออกแบบสถาปัตยกรรม Multi-Tenant อย่างไรให้สมดุลระหว่างต้นทุน (Cost), ความปลอดภัย (Isolation) และความง่ายในการดูแล (Operational Simplicity)

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ให้ทุกคนอยู่ Pool (Shared Table) เหมือนเดิม แล้วเพิ่ม CPU" | [incorrect] **ไม่ยั่งยืน** Vertical Scaling มีขีดจำกัด และไม่ได้แก้ต้นเหตุ Noisy Neighbor ลูกค้า A ยังทำให้ลูกค้า B, C, D ช้าอยู่ดี |
| "แยกทุกคนเป็น Silo (DB-per-Tenant)" | [partial] **ปลอดภัยแต่ไม่สมจริง** ได้ Isolation สูงสุด แต่ 500 Databases กับทีม Ops 3 คนดูแลไม่ไหว และต้นทุนเกินงบ |
| "ใช้ Hybrid: ลูกค้าใหญ่แยก Silo, ลูกค้าที่เหลืออยู่ Bridge (Schema-per-Tenant)" | [correct] **ถูก** จับคู่ระดับ Isolation กับ SLA และงบ ลูกค้า Premium ได้ความปลอดภัยสูงสุด ลูกค้าทั่วไปแชร์ทรัพยากร และทีม Ops ดูแลแค่ไม่กี่ Schema กับ Silo ของรายสำคัญ |

**ทำไมหลายคนพลาด** เพราะมอง Multi-Tenancy เป็นแบบใดแบบหนึ่ง (All-or-Nothing) แทนที่จะมองเป็น **Spectrum** ที่ผสมหลายโมเดลได้ตามความต้องการของลูกค้าแต่ละกลุ่ม

---

## คำอธิบาย (Explain)

การออกแบบระบบ Multi-tenant คือการหาสมดุลระหว่างประสิทธิภาพของทรัพยากร (Resource Efficiency) กับการแยกข้อมูล (Data Isolation) [source: AWS Whitepaper — SaaS Storage Strategies]

### 3 รูปแบบหลักของ Multi-Tenancy

**Silo (Database-per-Tenant):** แยกฐานข้อมูลให้ลูกค้าแต่ละราย
- **ข้อดี:** Isolation สูงสุด, ปรับแต่งให้แต่ละรายได้ง่าย, สบายใจเรื่องความปลอดภัย
- **ข้อเสีย:** แพง, ดูแลยาก (ต้องอัปเกรด 1,000 DB แทนที่จะเป็น 1)

**Bridge (Schema-per-Tenant):** ใช้ฐานข้อมูลเดียว แต่แยก Schema
- **ข้อดี:** สมดุลระหว่างราคากับการจัดการ, แยกข้อมูลชัดในระดับโครงสร้าง
- **ข้อเสีย:** ยังมีปัญหา Noisy Neighbor ในระดับทรัพยากรเครื่อง

**Pool (Shared Table):** ทุกคนอยู่ในตารางเดียวกัน แยกด้วย `tenant_id`
- **ข้อดี:** ประหยัดที่สุด, ดูแลง่ายที่สุด (อัปเดตจุดเดียว)
- **ข้อเสีย:** ข้อมูลรั่วได้ง่ายถ้าเขียนโค้ดพลาด, เกิด Noisy Neighbor ง่ายที่สุด

### ตารางเปรียบเทียบ

| คุณสมบัติ | Silo | Bridge | Pool |
|:---|:---|:---|:---|
| **ความคุ้มค่า (Cost)** | ต่ำ (แพง) | ปานกลาง | สูง (ประหยัด) |
| **การแยกข้อมูล (Isolation)** | สูงสุด | ปานกลาง | ต่ำ |
| **ความง่ายในการ Scale** | ยาก (ติดเรื่องจำนวน DB) | ปานกลาง | ง่ายที่สุด |
| **ความปลอดภัย** | ดีมาก | ดี | ต้องระวังเป็นพิเศษ |

---

## ขยายความ (Extend)

### Row-Level Security (RLS) ใน PostgreSQL

ถ้าเลือกแบบ **Pool** (Shared Table) ให้ใช้ RLS กันกรณีที่ Dev เขียน Query ลืม `WHERE tenant_id = ...`:

```sql
-- สร้างนโยบายความปลอดภัย
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_order_isolation ON orders
FOR ALL TO authenticated
USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

ด้วยวิธีนี้ แม้เขียน `SELECT * FROM orders` แอปก็เห็นแค่ข้อมูลของลูกค้าที่ล็อกอินอยู่

### การรับมือ Noisy Neighbor

- **Throttling / Rate Limiting:** จำกัดจำนวน Request ต่อวินาทีของแต่ละ Tenant
- **Tiered Hosting:** ลูกค้าจ่ายถูกอยู่ Pool, ลูกค้าจ่ายแพงอยู่ Silo
- **Resource Quotas:** ใช้ Database ที่จำกัดทรัพยากรราย User/Schema ได้

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**

1. ถ้าลูกค้าเป็นธนาคารที่ซีเรียสเรื่อง Data Privacy มาก ควรแนะนำโมเดลไหน
2. ข้อดีที่สุดของโมเดล Shared Table (Pool) คืออะไร
3. ปัญหา "Noisy Neighbor" มักเกิดกับโมเดลไหนบ่อยที่สุด

<details>
<summary>คลิกเพื่อดูคำตอบ</summary>

1. **Silo (Database-per-Tenant)** เพื่อให้มั่นใจสูงสุดว่าข้อมูลไม่ปนกับใครในระดับกายภาพ
2. **Operational Efficiency (ประหยัดและดูแลง่าย)** อัปเกรดโครงสร้างตารางหรือทำ Backup ได้ที่เดียวสำหรับลูกค้าทุกคน
3. **Pool (Shared Table)** เพราะทุกคนแย่ง CPU, Memory และ Disk IO ชุดเดียวกันบนฐานข้อมูลตัวเดียว

</details>

---

## สะท้อนคิด (Reflect)

"Multi-tenancy is a spectrum, not a binary choice." ตอนนี้ระบบของคุณเอียงไปทางประหยัดหรือปลอดภัย และถ้าพรุ่งนี้มีลูกค้ายักษ์ใหญ่เข้ามา สถาปัตยกรรมของคุณจะรับไหวไหม

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Core/04-database-sharding|Database Sharding: เมื่อ Multi-tenant เริ่มใหญ่เกินหนึ่งเครื่อง]]
- [[../Postgres/11-transactions-isolation|Transaction Isolation: ความลับของความปลอดภัยใน DB]]
- [Whitepaper: SaaS Storage Strategies on AWS](https://aws.amazon.com/blogs/apn/calculating-tenant-costs-in-a-saas-environment/)
