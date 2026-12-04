---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, database, nosql, big-data]
---

# OLTP vs OLAP (ความแตกต่างระหว่างฐานข้อมูลแบบ Transactional และ Analytical)

---

## ปฐมนิเทศ (Orient)

"ทำไมแค่รัน Report ยอดขายย้อนหลัง 1 ปี เว็บถึงล่ม" คำถามนี้เจอบ่อยเมื่อใช้ฐานข้อมูลตัวเดียวทำทุกอย่าง บทนี้อธิบายความต่างระหว่างงานแบบ **Transactional (เน้นความเร็วรายบรรทัด)** กับ **Analytical (เน้นประมวลผลข้อมูลปริมาณมาก)** ซึ่งเป็นพื้นฐานของการออกแบบ Data Architecture

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีฐานข้อมูล PostgreSQL ที่เก็บข้อมูลการสั่งซื้อ (Orders) จำนวน **1 พันล้านแถว** (1 Billion rows)
> 1. **งาน A:** ลูกค้ากดสั่งซื้อสินค้า และระบบต้องบันทึก 1 Order ใหม่ทันที
> 2. **งาน B:** ผู้บริหารต้องการดู "ยอดขายรวมรายหมวดหมู่สินค้าในรอบ 3 ปีที่ผ่านมา" เพื่อวางแผนการตลาด
>
> **คำถาม:** ถ้ารัน "งาน B" บนฐานข้อมูลเดียวกับ "งาน A" ในช่วงที่ Traffic หนาแน่น จะเกิดอะไรขึ้น และสถาปัตยกรรมแบบไหนช่วยให้ทั้งสองงานรันได้โดยไม่รบกวนกัน

**หยุดตรงนี้ก่อน** ลองคิดว่าการอ่านพันล้านบรรทัดกับการเขียนหนึ่งบรรทัดใช้ทรัพยากรเครื่องต่างกันแค่ไหน

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "สร้าง Index เพิ่ม" | [partial] **เกือบใช่** Index ช่วยให้หาข้อมูลเร็วขึ้น แต่ถ้า Sum ข้อมูลพันล้านแถว Index มักเอาไม่อยู่ และยังทำให้การเขียน (Write) ช้าลงด้วย |
| "รันตอนเที่ยงคืน" | [incorrect] **เสี่ยง** เป็นแค่การแก้เฉพาะหน้า ระบบสมัยใหม่ต้องรัน Analytics ได้เกือบ Real-time และข้อมูลอาจใหญ่เกินกว่าจะรันเสร็จในคืนเดียว |
| "แยก OLTP และ OLAP ออกจากกัน" | [correct] **ถูก** ใช้ DB หนึ่งตัวทำ Transaction (OLTP) และใช้ Data Warehouse หรือ Columnar DB ทำรายงาน (OLAP) |

**ทำไมหลายคนพลาด** เพราะคิดว่าฐานข้อมูลก็เหมือนกันหมด แต่โครงสร้างการจัดเก็บเบื้องหลัง (Row vs Column) ส่งผลต่อประสิทธิภาพมาก

---

## คำอธิบาย (Explain)

### 1. OLTP (Online Transactional Processing)

ระบบที่ออกแบบมาเพื่อ **จัดการธุรกรรม** ในชีวิตประจำวัน
- **ลักษณะงาน:** เขียนบ่อย, อ่านรายบรรทัด (Primary Key), เน้นความเร็ว (Low Latency), รองรับ User จำนวนมากพร้อมกัน
- **การจัดเก็บ:** **Row-oriented** (เก็บข้อมูลเรียงตามแถว) เหมาะกับการดึงข้อมูลของ "หนึ่งคน" ครบทุกคอลัมน์
- **ตัวอย่าง:** PostgreSQL, MySQL, Oracle, MongoDB

### 2. OLAP (Online Analytical Processing)

ระบบที่ออกแบบมาเพื่อ **วิเคราะห์ข้อมูล**
- **ลักษณะงาน:** อ่านทีละมาก ๆ (Bulk Read), คำนวณ Aggregation (Sum, Avg), เขียนแบบ Batch (เช่น ทุกชั่วโมงหรือทุกวัน)
- **การจัดเก็บ:** **Column-oriented** (เก็บข้อมูลเรียงตามคอลัมน์) เหมาะกับการ Sum ข้อมูล "หนึ่งคอลัมน์" จากหมื่นล้านแถว
- **ตัวอย่าง:** ClickHouse, Google BigQuery, Snowflake, Amazon Redshift

### ตารางเปรียบเทียบ

| คุณสมบัติ | OLTP (Transactional) | OLAP (Analytical) |
|:---|:---|:---|
| **เป้าหมาย** | จัดการ Data Entry/Update | วิเคราะห์ข้อมูลเพื่อตัดสินใจ |
| **ความเร็ว (Latency)** | มิลลิวินาที (ms) | วินาที ถึง นาที |
| **ปริมาณข้อมูล** | GB ถึง TB | TB ถึง PB (Petabytes) |
| **โครงสร้างข้อมูล** | Normalized (ลดความซ้ำซ้อน) | Denormalized (เน้นอ่านเร็ว) |
| **Backup** | ต้องทำตลอดเวลา (Critical) | เน้น Re-sync จากต้นทาง |

---

## ขยายความ (Extend)

### ทำไม Columnar Storage เร็วกว่าในงาน Analytics

ใน OLTP (Row-oriented) ถ้าต้องการแค่ `SUM(price)` DB ต้องอ่านข้อมูลทุกคอลัมน์ (ชื่อ, ที่อยู่, วันที่) ขึ้น Memory ก่อน แล้วค่อยทิ้งคอลัมน์ที่ไม่ใช้

แต่ใน **OLAP (Columnar)** DB อ่าน **เฉพาะไฟล์คอลัมน์ price** เท่านั้น จึงอ่าน Disk IO น้อยลงมาก ขึ้นกับสัดส่วนคอลัมน์ที่ Query ใช้และการบีบอัด (เช่น สมมติตารางมี 50 คอลัมน์ขนาดใกล้กัน ถ้าอ่านแค่ 1 คอลัมน์ก็อ่านราว 2% ของข้อมูลดิบ ก่อนนับผลจากการบีบอัด) [source: AWS: What is a columnar database]

### ETL vs ELT: สะพานเชื่อมสองโลก

เพื่อให้ OLAP มีข้อมูลใช้ ต้องย้ายข้อมูลจาก OLTP ไป
- **ETL (Extract, Transform, Load):** ปรับแต่งข้อมูลให้เรียบร้อยก่อนใส่ลง OLAP
- **ELT (Extract, Load, Transform):** โยนข้อมูลดิบลง OLAP (เช่น BigQuery) แล้วสั่ง Transform ในนั้นด้วยพลังประมวลผลของมัน

### HTAP (Hybrid Transactional/Analytical Processing)

ฐานข้อมูลยุคใหม่บางตัวพยายามทำทั้งสองอย่างในตัวเดียว (เช่น TiDB) แต่ส่วนใหญ่ยังแนะนำให้แยก เพื่อป้องกัน Resource Contention

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. ถ้าจะทำระบบ "ประวัติการแชทย้อนหลัง" ของแอป Messaging ควรใช้ DB ประเภทไหน
2. Column-oriented Storage มีประโยชน์สูงสุดในงานลักษณะใด
3. ทำไมไม่ควรทำ OLAP บน Production Database โดยตรง

<details>
<summary>คลิกเพื่อดูคำตอบ</summary>

**OLTP** เพราะเน้นอ่าน/เขียนข้อมูลรายบรรทัด (Message by Message) และต้องการ Latency ต่ำมาก

**งาน Aggregation (Sum, Avg, Max/Min)** บนข้อมูลขนาดใหญ่ เพราะอ่านเฉพาะคอลัมน์ที่จำเป็นได้โดยไม่ต้องอ่านทั้งแถว

**Resource Contention:** Query ข้อมูลขนาดใหญ่อาจแย่ง CPU, Memory และ Disk IO จน Transaction ปกติของลูกค้าช้าหรือ Time out

</details>

---

## สะท้อนคิด (Reflect)

"Don't use a hammer when you need a saw." ระบบที่คุณดูแลอยู่ตอนนี้ถูก Report หนัก ๆ ดึงให้ช้าอยู่หรือเปล่า การแยกฐานข้อมูลสำหรับวิเคราะห์ข้อมูล (Analytical DB) อาจคุ้มที่สุดในปีนี้

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-sql-vs-nosql-tradeoffs|SQL vs NoSQL: พื้นฐานการเลือกฐานข้อมูล]]
- [[../Postgres/02-index-types|Index Types: กุญแจสู่ความเร็วใน OLTP]]
- [Deep Dive: Columnar storage vs Row storage](https://aws.amazon.com/nosql/columnar/)
