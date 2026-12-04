---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [nosql, sharding, hotspots, cassandra, dynamodb, system-design]
---

# Hotspots & Sharding Keys: เมื่อข้อมูลพังเพราะจุดเดียว

---

## ปฐมนิเทศ (Orient)

*"Sharding คือการกระจายภาระงาน แต่ถ้าแบ่งไม่ดี งานทั้งหมดจะไปตกที่เซิร์ฟเวอร์เครื่องเดียว"* ปัญหานี้เรียกว่า **Hotspot** ต่อให้มีเซิร์ฟเวอร์ 100 เครื่อง ถ้าเครื่องเดียวรับงานหนักเกินจนระบบล่ม (Hot Partition) ก็ถือว่าล้มเหลว บทนี้สอนวิธีเลือก Sharding Key เพื่อหลีกเลี่ยงปัญหานี้

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณใช้ **Cassandra** เก็บข้อมูล Followers ของ Twitter
> - คุณเลือก `user_id` เป็น Partition Key เพื่อแยกข้อมูลของแต่ละ User
> - ทุกอย่างปกติจนกระทั่ง **ลิซ่า (Lisa BLACKPINK)** โพสต์รูปใหม่
> - แฟนคลับนับล้านคนเข้ามาดูลิสต์ผู้ติดตามของลิซ่าพร้อมกัน
>
> **คำถาม:** ในฐานะ Senior Architect คุณคิดว่า Cluster จะเกิดอะไรขึ้น และคุณจะกระจายโหลดนี้อย่างไร
>
> **หยุดคิดสักครู่** คำใบ้: ข้อมูลของลิซ่าอยู่ที่ "เครื่องเดียว" หรือ "ทุกเครื่อง"

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "เพิ่มเครื่องให้ Cluster" | [partial] **ไม่ช่วย** ข้อมูลของลิซ่าผูกกับ `user_id` เดียว ซึ่งจะอยู่ที่โหนดเดียวเสมอ การเพิ่มเครื่องอื่นจึงไม่มีประโยชน์ |
| "ใช้ Salted Key (เติมเลขสุ่ม)" | [correct] **ถูกทาง** การเติมเลขสุ่มต่อท้าย Key (เช่น `lisa_1`, `lisa_2`) ช่วยกระจายข้อมูลชุดเดียวกันไปหลายโหนด |
| "ทำ Request Coalescing" | [correct] **ดีมาก** แทนที่จะให้ 1 ล้านคนถาม DB ตรง ๆ ให้มี service ตรงกลางรวม Request ที่เหมือนกัน แล้วถาม DB แค่ครั้งเดียว |

**ทำไมหลายคนพลาด** เพราะเรามักคิดว่า Sharding ช่วยกระจายให้เองอัตโนมัติ แต่ NoSQL จะวางข้อมูลที่มี **Key เดียวกัน** ไว้ใน **เครื่องเดียวกัน** เสมอ

---

## คำอธิบาย (Explain)

### 1. Hot Partition คืออะไร

คือภาวะที่โหนดหนึ่งใน Cluster รับโหลด (Read/Write) หนักกว่าโหนดอื่นมาก เพราะ Sharding Key ที่เลือกเป็นข้อมูลยอดนิยม (Hot Key)

### 2. หลักเลือก Sharding Key

- **High Cardinality:** เลือก Key ที่มีค่าหลากหลายมาก (เช่น `uuid`, `order_id`) หลีกเลี่ยง Key ที่ค่าซ้ำเยอะ (เช่น `country`, `gender`)
- **Uniform Distribution:** เลือก Key ที่เมื่อ Hash แล้วกระจายลงทุกโหนดเท่า ๆ กัน
- **Avoid Time-based Keys:** ห้ามใช้ `timestamp` เป็น Partition Key ตรง ๆ เพราะข้อมูลใหม่จะไปกองที่เครื่องล่าสุดเครื่องเดียวเสมอ (Append-only Hotspot)

### 3. วิธีแก้ Hot Key

- **Salting:** เติมเลขสุ่ม (0-9) ต่อท้าย Key ตอนเขียน ตอนอ่านต้องอ่านจากทุก Key แล้วรวมผล
- **Read-Through Cache:** ใส่ Redis หน้า NoSQL เพื่อรับโหลดอ่านของข้อมูลที่ฮิตที่สุด
- **Request Coalescing:** (เหมือนที่ Discord ใช้) ให้ service ตรงกลางรวม Request ที่ขอข้อมูลชิ้นเดียวกัน แล้วส่งไป DB แค่ครั้งเดียว

---

## ขยายความ (Extend)

### กรณีศึกษา: Discord's Data Service (Rust)

Discord ใช้ Data Service ที่เขียนด้วย **Rust** คั่นระหว่าง API กับฐานข้อมูล เพื่อรวม (Coalesce) Request ที่ซ้ำกันและปกป้อง Hot Partition ตัวอย่างต่อไปนี้เป็นสถานการณ์สมมติเพื่ออธิบายหลักการ [source: Discord Engineering: How Discord Stores Trillions of Messages]
- คน 10,000 คนในเซิร์ฟเวอร์เดียวกันขออ่านประกาศ (Announcement) พร้อมกัน
- service Rust รู้ว่าทุกคนขอสิ่งเดียวกัน
- ส่งคำสั่งไป Cassandra แค่ **1 ครั้ง**
- แล้วกระจายผลลัพธ์ (Broadcast) ให้ทั้ง 10,000 คน

*ผลลัพธ์ในสถานการณ์สมมตินี้:* คำสั่งที่ถึง DB เหลือ 1 ต่อ 10,000 Request (ลดลง 10,000 เท่า) ตัวเลขจริงขึ้นกับว่ามี Request ซ้ำกันและมาพร้อมกันมากแค่ไหน

### Cassandra Tombstones (กับดักของการลบ)

ใน NoSQL แบบ Wide Column การลบข้อมูลไม่ได้ลบทิ้งทันที แต่สร้างป้าย **Tombstone** ไว้
- ถ้าลบข้อมูลบ่อยใน Partition เดียวกัน การอ่านจะช้าลงมาก เพราะ DB ต้องสแกนผ่าน Tombstones เพื่อหาข้อมูลที่ยังอยู่

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. Cardinality ต่ำส่งผลเสียต่อการทำ Sharding อย่างไร
2. ทำไมการใช้ `created_at` (Timestamp) เป็น Sharding Key ถึงไม่ดี
3. Request Coalescing ช่วยปกป้อง Database ได้อย่างไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

ข้อมูลจะ **กระจุกอยู่ไม่กี่เครื่อง** เช่น ถ้าแบ่งตามเพศ ข้อมูลจะกองอยู่แค่ 2 เครื่อง

เกิด **Write Hotspot** เพราะข้อมูลใหม่ที่สร้าง ณ เวลาปัจจุบันถูกส่งไปที่เครื่องเดียวเสมอ (เครื่องที่รับผิดชอบช่วงเวลาล่าสุด)

ช่วย **ยุบคำสั่งที่ซ้ำกัน** ให้เหลือคำสั่งเดียว ทำให้งานที่ Database ต้องทำจริงลดลงมาก

</details>

---

## สะท้อนคิด (Reflect)

ในแอปของคุณ ใครคือ "ซูเปอร์สตาร์" หรือข้อมูลชุดไหนถูกเข้าถึงบ่อยที่สุด ถ้าข้อมูลชิ้นนั้นทำให้เซิร์ฟเวอร์ตัวเดียวพัง คุณมีแผนรองรับยังไง ระบบควรทนต่อกระแสไวรัล (Viral Resistance) ได้

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-sql-vs-nosql-tradeoffs|SQL vs NoSQL: พื้นฐานและการตัดสินใจเลือก]]
- [[../Networking/04-cdn-edge-computing|CDN: การกระจายโหลดการอ่านในระดับ Global Edge]]
- [Deep Dive: How Discord moved from Cassandra to ScyllaDB](https://discord.com/blog/how-discord-stores-trillions-of-messages)
