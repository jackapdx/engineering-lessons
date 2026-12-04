---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, distributed, database, optimization, algorithms]
prerequisites: [docs/Learn/Lessons/Distributed/00-overview.md, docs/Learn/Lessons/03-cache-invalidation.md]
---

# Probabilistic Data Structures (โครงสร้างข้อมูลเชิงสถิติ: Bloom Filters & HyperLogLog)

---

## ปฐมนิเทศ (Orient)

เมื่อระบบโตถึงร้อยล้านหรือพันล้านผู้ใช้ (Google, Meta, Netflix Scale) คำถามง่ายๆ อย่าง "User คนนี้เคยดูวิดีโอนี้หรือยัง" หรือ "วันนี้มีคนเข้าเว็บไม่ซ้ำกัน (Unique Visitors) กี่คน" จะกิน RAM มหาศาลจนระบบแบกไม่ไหว **Probabilistic Data Structures** ตอบคำถามเหล่านี้ได้ด้วยหน่วยความจำไม่กี่ KB โดยแลกกับ **ความแม่นยำที่ลดลงเล็กน้อย**

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ "Anti-Spam" ของอีเมลที่มีผู้ใช้ 1,000 ล้านคน
>
> **โจทย์:**
> 1. เมื่อมีอีเมลเข้ามา ต้องเช็คว่า URL ในอีเมลอยู่ในรายชื่อ "Phishing Site" หรือไม่ (มีรายชื่อ 1,000 ล้าน URL)
> 2. การเช็คต้องเร็วมาก (ระดับ Microseconds) และไม่ควรรัน SQL ทุกครั้ง
> 3. RAM บน Edge Server มีให้แค่ 100MB สำหรับงานนี้
>
> **คำถาม:** คุณจะเก็บ URL พันล้านรายการนี้อย่างไรให้เช็คได้เร็วและใช้ RAM น้อยที่สุด และ "สิ่งที่ต้องแลก (Trade-off)" คืออะไร
>
> **หยุดตรงนี้ก่อน** ลองคำนวณว่า Hash Set ปกติจะใช้ RAM เท่าไหร่ (สมมติ URL ละ 50 bytes) และทำไมจึงเป็นไปไม่ได้ในโจทย์นี้

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ใช้ Redis Hash Set" | [incorrect] **RAM ไม่พอ** 1,000 ล้าน URL x 50 bytes = อย่างน้อย 50GB เกินโควต้า 100MB ไปมาก |
| "ใช้ Bloom Filter" | [correct] **ถูก** Bloom Filter เก็บข้อมูลพันล้านรายการได้ในหลัก MB โดยไม่มีวันบอกว่า "ไม่มี" ถ้ามีอยู่จริง (Zero False Negatives) แต่ "อาจ" บอกว่ามีทั้งที่ไม่มีจริง (False Positives) |
| "ใช้ HyperLogLog" | [partial] **ผิดจุดประสงค์** HyperLogLog ใช้นับจำนวนที่ไม่ซ้ำ (Cardinality) แต่บอกไม่ได้ว่าสมาชิกตัวไหนอยู่ใน Set หรือไม่ |

**ทำไมเหตุผลนี้สำคัญ** เพราะในระบบขนาดใหญ่ เรายอมรับ **"ความไม่แน่นอนที่ควบคุมได้"** เพื่อแลกกับ **Scalability** การรู้ว่าเครื่องมือไหนยอมรับ Error แบบไหนคือหัวใจของ System Design [source: Burton H. Bloom — Space/Time Trade-offs in Hash Coding with Allowable Errors]

---

## คำอธิบาย (Explain)

### 1. Bloom Filter: เช็คว่า "มีอยู่หรือไม่"

Bloom Filter คือ Bit Array ขนาดใหญ่ที่ใช้ร่วมกับหลาย Hash Functions:

- **การเพิ่มข้อมูล:** Hash ข้อมูลแล้วเปลี่ยน Bit ในตำแหน่งนั้นเป็น 1
- **การเช็คข้อมูล:** Hash ข้อมูลแล้วดูว่า Bit ทุกตำแหน่งเป็น 1 หรือไม่

| คุณสมบัติ | คำอธิบาย |
|---|---|
| **False Positive** | มีโอกาสบอกว่า "มี" ทั้งที่ไม่มี (เพราะ Hash ชนกัน) |
| **False Negative** | **ไม่มีทางเกิดขึ้น** ถ้า Bloom Filter บอกว่า "ไม่มี" คือไม่มีแน่นอน 100% |
| **การลบข้อมูล** | ลบไม่ได้ (เพราะการลบ Bit หนึ่งอาจกระทบข้อมูลตัวอื่น) |

### 2. HyperLogLog: นับจำนวนที่ไม่ซ้ำ (Unique Count)

ถ้าต้องนับ Unique Users รายวันของ Facebook (3,000 ล้านคน) การใช้ Set จะกิน RAM หลาย GB แต่ HyperLogLog ใน Redis ใช้หน่วยความจำไม่เกิน **12 KB** โดยมี Standard Error **0.81%** [source: Redis: HyperLogLog]

### ตารางเปรียบเทียบ

| เครื่องมือ | ปัญหาที่แก้ | พื้นที่ที่ใช้ | ความแม่นยำ |
|---|---|---|---|
| **Set / Hash Table** | เก็บข้อมูลจริง | มหาศาล (Linear) | 100% |
| **Bloom Filter** | เช็คการเป็นสมาชิก | น้อยมาก (Fixed) | อาจมีเกิน (False Positive) |
| **HyperLogLog** | นับจำนวนไม่ซ้ำ | น้อยที่สุด (Fixed) | คลาดเคลื่อนเล็กน้อย (~1%) |

---

## ขยายความ (Extend)

### การนำไปใช้ในระบบกระจายจริง (Production Use Cases)

1. **Cassandra / BigTable:** ใช้ Bloom Filter เช็คในหน่วยความจำก่อนว่า Key นี้อยู่ในไฟล์ข้อมูลบน Disk (SSTable) หรือไม่ ถ้า "ไม่มีแน่ๆ" ก็ไม่ต้องเปิดไฟล์ (Reduce Disk I/O)
2. **Google Safe Browsing:** Chrome ใช้ Bloom Filter เก็บรายชื่อเว็บอันตรายไว้ในเครื่องผู้ใช้ เช็คเบื้องต้นได้ทันทีโดยไม่ต้องถาม Server ทุกครั้ง
3. **Medium:** ใช้ Bloom Filter เช็คว่า User เคยอ่านบทความนี้แล้วหรือยัง เพื่อไม่แนะนำซ้ำ [source: The Medium Blog: What are Bloom filters?]

### ข้อควรระวัง

1. **The Size Problem:** Bloom Filter ต้องกำหนดขนาดล่วงหน้า ถ้าข้อมูลเยอะเกิน Bit จะเต็มและ False Positive Rate จะพุ่งสูง (ต้องทำ Dynamic Bloom Filter หรือสร้างอันใหม่)
2. **Hashing Overhead:** Hash Function เยอะช่วยลด Error แต่กิน CPU มากขึ้น ต้องบาลานซ์ให้ดี
3. **JS/API Limits:** เมื่อส่ง HyperLogLog หรือ Bloom Filter (Binary Data) ผ่าน API ต้องจัดการ Serialization ให้มีประสิทธิภาพ

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้า Bloom Filter บอกว่า "ไม่มีข้อมูลนี้" (Not Found) เชื่อถือได้กี่เปอร์เซ็นต์
> 2. ถ้าต้องการนับว่า "มี User ที่ไม่ซ้ำกันกี่คนมาดูไลฟ์สด" โดยยอมให้ผิดพลาดได้บ้าง ควรเลือกอะไร
> 3. ทำไม Bloom Filter ถึงลด Disk I/O ได้มากในฐานข้อมูลประเภท NoSQL

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **100%** เพราะ Bloom Filter ไม่มี False Negative ถ้าผลบอกว่าไม่มี คือไม่มีแน่นอน
2. **HyperLogLog** เพราะโจทย์ต้องการ "นับจำนวนไม่ซ้ำ" (Cardinality estimation) ไม่ใช่เช็คสมาชิกรายตัว
3. **เพราะเป็น "ด่านหน้า" ใน RAM** กรอง Request ที่หาข้อมูลซึ่ง "ไม่มีอยู่จริง" ออกได้ทันที ฐานข้อมูลจึงไม่ต้องไปค้นไฟล์บน Disk ซึ่งช้ากว่า RAM มาก

</details>

---

## สะท้อนคิด (Reflect)

ลองนึกถึงฟีเจอร์ "Already Read" หรือ "Unique Views" ในระบบของคุณ ตอนนี้ใช้ SQL `COUNT(DISTINCT ...)` หรือ `WHERE NOT IN (...)` อยู่หรือเปล่า ถ้าข้อมูลโตขึ้นหมื่นเท่า ระบบจะยังรันไหวไหม และคุณยอมแลก Error 1% กับ RAM ที่ลดลง 99% ไหม

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../NoSQL/02-nosql-hotspots-sharding|NoSQL Architecture และการเก็บข้อมูลใน Disk]]
- [[../Postgres/02-index-types|Index Types: เมื่อไหร่ที่ Index แบบปกติเริ่มไม่พอ]]
- [[../Core/03-cache-invalidation|Cache Efficiency และการป้องกัน Cache Misses]]
- [[../Core/04-database-sharding|Database Sharding: การกระจายข้อมูลเมื่อขนาดใหญ่เกินหนึ่งเครื่อง]]
