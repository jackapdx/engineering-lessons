---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, distributed, database, performance]
prerequisites: [docs/Learn/Lessons/Distributed/00-overview.md]
---

# การสร้าง ID ในระบบกระจาย (Distributed ID Generation: UUID vs Snowflake)

---

## ปฐมนิเทศ (Orient)

ฐานข้อมูลตัวเดียวใช้ `AUTO_INCREMENT` หรือ `SERIAL` สร้าง ID ได้ แต่พอเป็น **Distributed Systems** ที่มีฐานข้อมูลหลายตัว (Sharding) หรือมี Write Node จำนวนมาก ตัวนับแบบรวมศูนย์ (Centralized Sequence) จะกลายเป็น **Bottleneck** และ **SPOF (Single Point of Failure)** ทันที บทนี้ดูวิธีสร้าง ID ที่ไม่ซ้ำและมีประสิทธิภาพที่ Scale สูง โดยไม่ต้องพึ่งตัวนับตัวเดียว

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ Chat ที่ต้องรองรับ 1 ล้านข้อความต่อวินาที (1M msgs/sec) โดยข้อมูลกระจายอยู่ในฐานข้อมูล 10 ตัว (Shards) ทั่วโลก
>
> **โจทย์:**
> 1. ทุกข้อความต้องมี Unique ID ที่ไม่ซ้ำเด็ดขาด
> 2. ID ต้องเรียงตามเวลาได้คร่าวๆ (K-ordered) เพื่อดึงข้อความล่าสุดได้เร็ว
> 3. รองรับการเขียนสูงโดยไม่มีคอขวดที่ตัวสร้าง ID กลาง
>
> **คำถาม:** คุณจะเลือกกลยุทธ์สร้าง ID แบบไหน และยอมแลก (Trade-off) อะไรกับตัวเลือกอื่น
>
> **หยุดตรงนี้ก่อน** ลองคิดว่า UUID v4, UUID v7 หรือ Snowflake ID แบบไหนตอบโจทย์ที่สุดในแง่ประสิทธิภาพ Index และพื้นที่จัดเก็บ

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ใช้ UUID v4 (Random)" | [partial] **ระวังเรื่อง Performance** ไม่มี Collision แต่ความสุ่มทำให้เกิด **B-tree Index Fragmentation** อย่างหนัก ประสิทธิภาพการเขียนตกเมื่อข้อมูลโต |
| "ใช้ UUID v7" | [correct] **สมดุลดี** UUID v7 เรียงตามเวลา (Time-ordered) ทำให้ Insert ต่อท้าย Index ได้เป็นส่วนใหญ่ จึงใกล้เคียง Auto-increment มากกว่า UUID v4 มาก แต่ยังใช้พื้นที่ 128-bit ซึ่งอาจ "เปลือง" ไปหน่อยถ้าต้องการประหยัดสุดๆ [source: IETF: RFC 9562] |
| "ใช้ Snowflake ID" | [correct] **เน้นประสิทธิภาพสูงสุด** ขนาดแค่ 64-bit (ครึ่งหนึ่งของ UUID) และมี Timestamp ในตัว ประหยัดพื้นที่และ Index เร็วมาก แต่ต้องจัดการ Machine ID ของแต่ละ Node ซึ่งซับซ้อนขึ้น |

**ทำไมเหตุผลนี้สำคัญ** เพราะการเลือก ID ไม่ใช่แค่เรื่องไม่ซ้ำ แต่เป็นเรื่อง **Storage Efficiency** และ **Write Throughput** ID ที่เลือกผิดชนิดอาจทำให้ฐานข้อมูล "ค้าง" เพราะต้องย้ายข้อมูลใน Index ทุกครั้งที่ Insert [source: Postgres docs — Indexing non-sequential keys]

---

## คำอธิบาย (Explain)

### 1. UUID (Universally Unique Identifier)

มาตรฐาน 128-bit ที่ใช้กันมากที่สุด แต่ละเวอร์ชันต่างกัน:

| เวอร์ชัน | โครงสร้างหลัก | ข้อดี | สิ่งที่ต้องแลก (Trade-off) |
|---|---|---|---|
| **v4 (Random)** | สุ่มล้วนๆ | ง่ายที่สุด ไม่ต้องมีสถานะ | **Index Fragmentation**: แย่ต่อ B-tree Index มาก |
| **v7 (Time-ordered)** | Timestamp + Random | **Sortable**, Index-friendly | ขนาด 128-bit (16 bytes) ใหญ่กว่า Integer |

> **Tip:** ถ้าใช้ UUID กับฐานข้อมูล แนะนำให้เริ่มที่ **UUID v7** [source: RFC 9562]

### 2. Snowflake ID (Twitter's approach)

โครงสร้าง 64-bit ที่ออกแบบมาเพื่อความเร็วและประหยัดพื้นที่:

- **1-bit:** Unused (Sign bit)
- **41-bit:** Timestamp (มิลลิวินาที)
- **10-bit:** Machine ID (Worker Node)
- **12-bit:** Sequence (กัน ID ซ้ำในมิลลิวินาทีเดียวกัน)

### ตารางเปรียบเทียบ ID ประเภทต่างๆ

| คุณสมบัติ | Auto Increment | UUID v4 | UUID v7 | Snowflake |
|---|---|---|---|---|
| **ขนาด (Storage)** | 4-8 Bytes | 16 Bytes | 16 Bytes | 8 Bytes |
| **Sortable** | ใช่ | ไม่ใช่ | ใช่ (K-ordered) | ใช่ |
| **Distributed Safe** | ไม่ใช่ | ใช่ | ใช่ | ใช่ |
| **Index Performance** | ดีมาก | แย่มาก | ดี | ดีมาก |

---

## ขยายความ (Extend)

### การเลือก ID ตามบริบท (Decision Framework)

### ควรใช้ UUID v7 เมื่อ...

- ต้องการความง่าย (Decentralized) โดยไม่ต้องรัน ID Generator Service แยก
- ระบบไม่ซีเรียสเรื่องพื้นที่ 16 Bytes (เช่น App ทั่วไป, Web Services)
- ฐานข้อมูลรองรับ UUID เป็น Native Type (เช่น PostgreSQL)

### ควรใช้ Snowflake ID เมื่อ...

- ต้องการ **Maximum Throughput** และประหยัดพื้นที่ (เช่น ระบบ Log, ระบบ Chat ขนาดใหญ่)
- จัดการ **Machine ID Allocation** ได้ (เช่น ใช้ Zookeeper หรือ Etcd ช่วย)
- ต้องการ ID เป็นตัวเลขล้วนเพื่อส่งผ่าน API หรือเก็บใน JavaScript (ใช้ BigInt)

### กับดักที่ต้องระวัง (Production Gotchas)

1. **Clock Skew:** Snowflake พึ่งเวลาเครื่อง ถ้าเวลาในเครื่อง Generator ถอยหลัง (NTP sync) อาจเกิด ID ซ้ำ ต้องมีกลไกป้องกัน
2. **JS Precision:** Snowflake ID ที่ใช้งานจริงมีค่าเกิน `Number.MAX_SAFE_INTEGER` (2^53 - 1) ของ JavaScript ได้เร็วมาก เพราะ Timestamp อยู่ใน bit บน (ID ≈ มิลลิวินาที × 2^22) เมื่อผ่านไปราว 25 วันจาก Epoch ที่ตั้งไว้ ค่าก็เกินแล้ว จึงควรส่งเป็น String หรือใช้ BigInt
3. **Information Leakage:** ID ที่มี Timestamp เปิดเผยเวลาที่ข้อมูลถูกสร้าง ซึ่งบางกรณีเป็นความลับทางธุรกิจ

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไม UUID v4 ถึงทำให้ฐานข้อมูลช้าลงเมื่อมีข้อมูลจำนวนมาก (ล้านแถวขึ้นไป)
> 2. ถ้าต้องการ ID ที่สั้นที่สุดแต่ยัง Scale ได้ในระบบกระจาย ควรเลือกอะไร
> 3. UUID v7 แก้ปัญหาหลักอะไรของ UUID v4

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **เพราะเกิด Page Splits ใน Index** UUID v4 สุ่มกระจายไปทั่ว ฐานข้อมูลจึงต้องโหลดและเขียน Disk Pages ที่ไม่ต่อเนื่องกัน (Random I/O) แทนที่จะเขียนต่อท้ายเหมือน Sequential ID
2. **Snowflake ID** เพราะใช้พื้นที่แค่ 8 Bytes (64-bit) ประหยัดกว่า UUID (16 Bytes) เท่าตัว
3. **แก้ปัญหาเรื่องลำดับ (Orderability)** โดยเอา Timestamp ไว้ข้างหน้า ID ที่สร้างทีหลังจึงมีค่ามากกว่าเสมอ และ Index ทำงานเบาลง

</details>

---

## สะท้อนคิด (Reflect)

ระบบที่คุณดูแลอยู่ใช้ ID แบบไหน ถ้า Traffic โตขึ้น 100 เท่า ID นั้นจะยังทำงานได้ไหม คุณยอมแลกความง่ายของ UUID v4 กับความเร็วของ Snowflake หรือเปล่า

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Core/04-database-sharding|Database Sharding: การแบ่งข้อมูลเมื่อตัวเดียวไม่พอ]]
- [[../Postgres/02-index-types|PostgreSQL Index Types และประสิทธิภาพ]]
- [[../General/16-global-vs-local-index|Global vs Local Index ในระบบกระจาย]]
