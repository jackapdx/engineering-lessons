---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [cloud, databases, gcp, cloud-sql, firestore, high-availability]
---

# Managed Databases: สถาปัตยกรรมฐานข้อมูลที่ไม่ต้องดูแลเอง

---

## ปฐมนิเทศ (Orient)

*"การรัน PostgreSQL บน Virtual Machine (VM) คือการหาเรื่องใส่ตัว"* Senior มักเตือนน้อง ๆ แบบนี้ เพราะการดูแล Database ไม่ใช่แค่รันให้ขึ้น แต่ต้องจัดการ **Backup, Patching, Replication และ High Availability (HA)** ซึ่งน่าเบื่อและเสี่ยงสูง **Managed Databases** ทำสิ่งเหล่านี้ให้อัตโนมัติ คุณจึงไปโฟกัสที่การออกแบบ Schema และประสิทธิภาพของ Query ได้

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ "Banking Application" ที่ต้องแม่นยำสูง (ACID) และ "E-commerce Product Catalog" ที่ต้องสเกลระดับโลก
> - **Banking:** ต้องการ Transaction ที่เป๊ะที่สุด ข้อมูลห้ามพัง
> - **Catalog:** ข้อมูลสินค้าหลากหลาย (Attributes เยอะ) และต้องรองรับผู้เข้าชมหลักล้าน
>
> **คำถาม:** ในฐานะ Senior Architect คุณจะเลือกบริการไหนของ Google Cloud สำหรับสองงานนี้
> 1. **Cloud SQL (PostgreSQL)** สำหรับ Banking และ **Firestore** สำหรับ Catalog
> 2. **Firestore** สำหรับ Banking และ **Cloud SQL** สำหรับ Catalog
>
> **หยุดตรงนี้ก่อน** (คำใบ้: ลองนึกถึงความต่างระหว่างความเป๊ะกับความยืดหยุ่น)

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "เลือกข้อ 1" | [correct] **ถูก** SQL เด่นเรื่องความเป๊ะ (ACID) ส่วน Firestore (NoSQL) เด่นเรื่องการสเกลและความยืดหยุ่นของข้อมูลที่ไม่แน่นอน |
| "เลือกข้อ 2" | [incorrect] **เสี่ยงมาก** ทำระบบบัญชีที่ซับซ้อนบน NoSQL ต้องเขียนโค้ดดูแลความถูกต้อง (Integrity) เองเยอะ และ Cloud SQL ก็ไม่ยืดหยุ่นพอสำหรับ Catalog ที่เปลี่ยนฟิลด์บ่อย |

**ทำไมหลายคนพลาด** เพราะเรามักใช้ "เครื่องมือเดียวแก้ทุกปัญหา" (One-size-fits-all) ในระบบขนาดใหญ่ ต้องเลือก DB ให้ตรงกับ **Access Pattern**

---

## คำอธิบาย (Explain)

ใน Google Cloud (GCP) มี 3 ตัวเลือกหลักที่ควรรู้

### 1. Cloud SQL (Relational - PostgreSQL/MySQL)

- **จุดเด่น:** รองรับ SQL เต็มรูปแบบ, ACID สูง, Join ซับซ้อนได้
- **High Availability (HA):** GCP รันเครื่องสำรอง (Standby) ไว้ในอีก Zone ให้อัตโนมัติ ถ้าเครื่องหลักล่ม จะสลับไปใช้ Standby เอง (มีช่วงที่เชื่อมต่อไม่ได้ชั่วคราวระหว่าง Failover)

### 2. Firestore (NoSQL - Document)

- **จุดเด่น:** **Serverless 100%**, สเกลตามการใช้งานจริง (Pay-per-use), Schema ยืดหยุ่น (JSON-like)
- **เหมาะสำหรับ:** Mobile Backends, User Profiles, Product Catalogs

### 3. Bigtable (NoSQL - Wide Column)

- **จุดเด่น:** รองรับข้อมูลระดับ Petabytes และ Low Latency สูงมาก
- **เหมาะสำหรับ:** Time-series, Ad-tech และงาน Write หนักระดับล้านรายการต่อวินาที

---

## ขยายความ (Extend)

### การบริหารจัดการราคาและประสิทธิภาพ

- **Read Replicas:** เมื่อ Database หลักทำงานหนักเกิน (CPU พุ่ง) เพราะมีคน "อ่าน" เยอะ ให้เปิด Read Replicas แยกออกมาเพื่อกระจายโหลด
- **Point-in-Time Recovery (PITR):** Managed DB ให้ "ย้อนเวลา" กลับไปวินาทีไหนก็ได้ภายในช่วงที่เก็บ Log ไว้ (ค่าเริ่มต้นของ Cloud SQL คือ 7 วัน ตั้งค่าได้ตามบริการ) เช่นกรณีมีคนเผลอรัน `DROP TABLE`
- **Automatic Scaling:** ใน Cloud SQL ตั้งให้ **"เพิ่ม Disk อัตโนมัติ"** ได้เมื่อพื้นที่ใกล้เต็ม เพื่อไม่ให้ระบบล่มกะทันหัน

### ตารางตัดสินใจ (Decision Matrix)

| โจทย์ | ตัวเลือกที่แนะนำ |
|:---|:---|
| ข้อมูลซับซ้อน ต้อง Join เยอะ | **Cloud SQL** |
| ต้องการประหยัดที่สุด (งานน้อยจ่ายน้อย) | **Firestore** |
| ข้อมูลใหญ่มากและ Write หนัก | **Bigtable** |

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. "High Availability" ใน Cloud SQL ทำงานอย่างไร
> 2. ถ้าต้องสร้างแอปแชทที่มีคนใช้พร้อมกัน 1 ล้านคน ตัวเลือกไหนประหยัดและสเกลง่ายที่สุด
> 3. Managed Database ช่วยลดภาระของทีม Engineer ในเรื่องใดบ้าง

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. GCP รัน **Standby Instance** ไว้ในอีก Zone (พื้นที่แยกกัน) และซิงค์ข้อมูลตลอดเวลา ถ้าเครื่องหลักพัง ระบบจะเปลี่ยน IP ไปหาเครื่องสำรองให้อัตโนมัติ (Failover)
2. **Firestore** เพราะเป็น Serverless และสเกลตาม Request ที่เข้ามาจริง โดยไม่ต้องจองเซิร์ฟเวอร์ทิ้งไว้
3. **Backups, OS/DB Patching, Replication, Storage Scaling และ Hardware Monitoring**

</details>

---

## สะท้อนคิด (Reflect)

คุณยังจ่ายค่า Engineer ให้นั่งทำ Backup DB และลง Patch Security ด้วยมืออยู่หรือเปล่า Managed Database อาจดูแพงกว่าเช่าเครื่องเปล่า แต่ค่าเสียโอกาสและความเสี่ยงตอนระบบล่มแพงกว่าหลายเท่า

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Postgres/00-overview|เจาะลึก PostgreSQL แบบมือโปร]]
- [[../NoSQL/01-sql-vs-nosql-tradeoffs|NoSQL Patterns: เมื่อไหร่ควรเปลี่ยนมาใช้]]
- [GCP: Cloud SQL High Availability explained](https://cloud.google.com/sql/docs/postgres/high-availability)
