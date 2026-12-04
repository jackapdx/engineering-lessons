---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, database, storage, performance]
prerequisites: [Chat/03-message-ordering-delivery]
---

# Chat Message Storage & Pagination (การจัดเก็บและเรียกดูประวัติข้อความ)

---

## ปฐมนิเทศ (Orient)

ข้อความในระบบแชทโตเร็วมาก (WhatsApp ส่งข้อความประมาณ 1 แสนล้านข้อความต่อวัน ตามที่ Meta แถลงในเดือนตุลาคม 2020 [source: TechCrunch: WhatsApp is now delivering roughly 100 billion messages a day]) SQL พื้นฐานจะกลายเป็นปัญหาเมื่อฐานข้อมูลโตขึ้น บทนี้สอนการจัดเก็บแบบ **Hot/Warm/Cold**, **Time-based Partitioning** และเหตุผลที่ **Cursor-based Pagination** มาแทน OFFSET

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีตาราง `messages` ที่มีข้อมูล 1 พันล้านแถว ผู้ใช้ต้องการ "เลื่อนดูข้อความเก่า" เมื่อ 2 เดือนที่แล้ว
>
> **คำถาม:** ถ้าใช้ Query แบบนี้
> `SELECT * FROM messages WHERE conversation_id = 123 ORDER BY created_at DESC LIMIT 50 OFFSET 1000000`
> ทำไมคำสั่งนี้ถึงเป็นแนวทางที่ไม่ควรใช้ และจะส่งผลอย่างไรต่อฐานข้อมูล

**หยุดตรงนี้ก่อน** ลองคิดสัก 30 วินาที (คำใบ้: Database ต้องทำอะไรเมื่อเจอ OFFSET)

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "แค่เพิ่ม Index ก็เร็วแล้ว" | [incorrect] **ไม่ช่วย** ต่อให้มี Index Database ก็ยังต้อง "อ่านและข้าม" (Read & Skip) 1 ล้านแถวแรกทิ้ง ก่อนจะได้ 50 แถวที่ต้องการ |
| "ใช้ Cursor-based Pagination" | [correct] **ถูก** ใช้ค่าของแถวสุดท้าย (เช่น Timestamp หรือ ID) เป็นจุดเริ่ม แทนการนับจำนวน (OFFSET) |
| "Cursor + Data Partitioning" | [correct] **ถูก และครบกว่า** เข้าใจทั้งการเร่ง Query และการจัดการขนาดไฟล์ข้อมูลทางกายภาพ |

**ประเด็นหลัก:** OFFSET ต้องอ่านและข้ามแถวตามค่า offset จึงมีต้นทุนเพิ่มตาม offset (ประมาณ O(offset + limit)) ยิ่งเลื่อนลึกยิ่งช้า ส่วน Cursor ใช้ Index ค้นหาจุดเริ่มด้วยต้นทุนประมาณ O(log N) แล้วอ่านต่ออีก limit แถว ต้นทุนจึงไม่ขึ้นกับว่าเลื่อนลึกแค่ไหน และโตช้ามากเมื่อข้อมูลรวมโตขึ้น

---

### คำอธิบาย (Explain)

ฐานข้อมูลสำหรับข้อความแชทต้องเขียนเร็ว (Write-heavy) และทำ Pagination ได้ดีในระดับพันล้านแถว [source: Discord Engineering — How Discord Stores Billions of Messages]

### 1. Cursor-based Pagination: วิธีที่ถูกต้อง

แทนที่จะบอกว่า "ข้ามไป 1 ล้านแถว" ให้บอกว่า **"เอาข้อความ 50 อันถัดไปที่เก่ากว่าข้อความ ID: 1000000"**

```sql
-- เร็วกว่ามาก
SELECT * FROM messages
WHERE conversation_id = 123 AND message_id < 1000000
ORDER BY message_id DESC
LIMIT 50;
```

Database ใช้ B-Tree Index (ในที่นี้คือ Index บน `(conversation_id, message_id)`) กระโดดไปที่ ID: 1000000 ทันที แล้วดึง 50 แถวออกมาโดยไม่ต้อง "ข้าม" แถวก่อนหน้า

### 2. Tiered Storage (Hot, Warm, Cold)

ไม่ควรเก็บข้อความทุกอย่างไว้ในที่ที่แพงที่สุด

- **Hot (Redis):** ข้อความ 7 วันล่าสุด (เข้าถึงบ่อยและเร็วที่สุด)
- **Warm (MongoDB/Postgres):** ข้อความย้อนหลัง 1-6 เดือน (เก็บใน Disk ที่เร็วพอสมควร)
- **Cold (S3/GCS):** ข้อความเก่ากว่า 6 เดือน (บีบอัดและเก็บในที่ราคาถูกที่สุดเพื่อลด Cost)

### 3. Time-based Partitioning

แทนที่จะมีตารางเดียว 1 พันล้านแถว ให้แบ่งตารางตามเดือน

- `messages_2026_04`
- `messages_2026_05`

เมื่อค้นข้อความเดือนเมษายน Database จะไปที่ตารางเมษายนตารางเดียว และข้ามตารางอื่นทั้งหมด (Partition Pruning)

---

## ขยายความ (Extend)

### การจัดการไฟล์แนบ (Media Storage Strategy)

ห้ามเก็บรูปหรือวิดีโอ (Binary Data) ลง Database โดยตรง

- **วิธีที่ถูก:** อัปโหลดไฟล์ไปที่ **Object Storage** (เช่น AWS S3 หรือ Google Cloud Storage) แล้วเก็บแค่ **URL** และ Metadata (ขนาดไฟล์, ประเภทไฟล์) ลงฐานข้อมูล
- **CDN:** ใช้ Content Delivery Network ให้ผู้ใช้โหลดรูปจาก Server ที่ใกล้ที่สุด

### กรณีศึกษา: สถาปัตยกรรมจัดเก็บข้อมูลระบบแชทจริง

ในสถาปัตยกรรมตัวอย่าง

- **MongoDB** เป็น Warm Storage หลักที่เก็บข้อความ เพราะ Sharding ได้ง่าย
- **Cursor Pagination:** ทุก API ที่ดึงประวัติแชทบังคับใช้ Cursor
- **Attachment Logic:** เมื่อลูกค้าส่งรูปผ่าน LINE/Facebook ระบบโหลดรูปมาฝากไว้ที่ Google Cloud Storage ก่อน แล้วค่อยส่ง URL ให้เจ้าหน้าที่ดู เพื่อความเร็วและความมั่นคงของข้อมูล

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไม OFFSET 1,000,000 ทำให้ Database ทำงานหนัก
> 2. Table Partitioning ให้ประโยชน์อะไร
> 3. ถ้าต้องการดึงข้อความ "ถัดไป" ใน Cursor Pagination ต้องส่งค่าอะไรกลับให้ Client

<details>
<summary>คลิกเพื่อดูคำตอบ</summary>

1. เพราะ Database ต้องอ่านและข้ามข้อมูล 1 ล้านแถวเพื่อหาจุดเริ่มต้น ทั้งที่สุดท้ายไม่ได้ใช้ข้อมูลเหล่านั้น
2. ลดปริมาณข้อมูลที่ต้อง Scan (Search Space) และทำให้ Maintenance (เช่น ลบข้อมูลเก่า) ง่ายและเร็วขึ้น
3. ต้องส่ง **ID หรือ Timestamp** ของข้อความ "สุดท้าย" ในหน้าปัจจุบัน เพื่อให้ Client ใช้เป็นจุดเริ่มของคำขอหน้าถัดไป

</details>

---

## สะท้อนคิด (Reflect)

ลองนึกถึงวันที่ต้องดูแลฐานข้อมูลที่มีข้อความไหลเข้าวันละล้านแถว ถ้าวันนี้ยังออกแบบด้วย OFFSET คุณจะรับมือกับบิล Cloud และเสียงบ่นจากผู้ใช้ที่โหลดช้าอย่างไร Pagination Style ที่เลือกวันนี้จะกำหนดว่าระบบจะเป็นอย่างไรในอีก 1 ปี

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Postgres/01-table-partitioning|เจาะลึกการทำ Table Partitioning ใน PostgreSQL]]
- [[../Core/04-database-sharding|เมื่อฐานข้อมูลใหญ่เกิน 1 เครื่อง: การทำ Sharding]]
- [Whitepaper: Why you should never use OFFSET for pagination](../../Research/cursor-vs-offset.md)
