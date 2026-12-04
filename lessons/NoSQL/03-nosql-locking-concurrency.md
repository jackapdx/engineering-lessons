---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [nosql, mongodb, locking, performance, system-design]
---

# Locking & Bottlenecks: เมื่อการเพิ่ม CPU กลับทำให้ระบบช้าลง

---

## ปฐมนิเทศ (Orient)

*"เครื่อง 64 คอร์ แต่ Database รันคำสั่งได้ทีละอย่าง"* เรื่องนี้เกิดขึ้นจริงกับ **MongoDB** รุ่นเก่า และยังเป็นบทเรียนเรื่อง **Lock Granularity** (ระดับความละเอียดของการล็อก) บทนี้ดูเหตุการณ์ที่ **Foursquare** ล่มนานราว 11 ชั่วโมงในวันแรก เมื่อ Shard เดียวเต็ม RAM แล้ว Request ติดคิวสะสม

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณอัปเกรดเซิร์ฟเวอร์ Database เป็นเครื่องที่แรงที่สุดในตลาด (96 Cores, 512GB RAM)
> - คุณหวังว่า Write จะรองรับได้เพิ่ม 10 เท่า
> - แต่ตอนรันจริง Throughput เท่าเดิม และ CPU % System สูงมาก
> - ตรวจแล้วพบว่า Thread จำนวนมากติดสถานะ "Waiting for Lock"
>
> **คำถาม:** ในฐานะ Senior Engineer คุณจะอธิบายอาการนี้อย่างไร และทำไมการเพิ่ม CPU ถึงไม่ช่วย (หรืออาจแย่ลง)
>
> **หยุดตรงนี้ก่อน** คำใบ้: ลองนึกภาพคน 96 คนพยายามเขียนหนังสือเล่มเดียวกันพร้อมกัน โดยมีปากกาด้ามเดียว

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "Disk Write ไม่ทัน" | [partial] **เกือบใช่** แต่อาจไม่ใช่สาเหตุหลักที่ทำให้ CPU รอ Lock นานขนาดนั้น |
| "เกิด Global Write Lock" | [correct] **ใช่** นี่คือ Lock Contention ถ้า Database ใช้ Lock ระดับ Process-wide ต่อให้มีกี่คอร์ ทุกคนก็ต้องต่อคิวใช้ Lock เดียวกัน |
| "RAM ไม่พอ" | [partial] **เป็นตัวกระตุ้น** RAM ไม่พอทำให้เกิด Page Fault ตัวที่ถือ Lock ต้องรอ Disk นานขึ้น และขวางคนอื่นนานขึ้นตามไปด้วย |

**ทำไมหลายคนพลาด** เพราะเรามักเชื่อว่าซอฟต์แวร์สมัยใหม่ใช้ Multi-core ได้เต็มที่เสมอ แต่ความจริง **Locking Strategy** คือตัวกำหนดขีดจำกัด

---

## คำอธิบาย (Explain)

### 1. ลำดับขั้นของ Lock (Lock Granularity)

ยิ่ง Lock ละเอียด ระบบยิ่งทำงานขนาน (Parallel) ได้ดี
- **Global Lock:** ล็อกทั้ง Database (คนหนึ่งเขียน ที่เหลือหยุดรอ) แย่ที่สุด
- **Database Lock:** ล็อกเฉพาะ DB นั้น (DB อื่นยังทำงานได้)
- **Collection/Table Lock:** ล็อกเฉพาะตาราง
- **Document/Row Lock:** ล็อกเฉพาะแถวที่กำลังแก้ ดีที่สุด

### 2. บทเรียนจาก Foursquare (The Page Fault Death Spiral)

ในเดือนตุลาคม 2010 Foursquare ล่ม เมื่อข้อมูลใน Shard เดียวของ MongoDB โตเกิน RAM 66GB เพราะข้อมูลกระจายไม่เท่ากัน [source: MongoDB mailing list: Foursquare outage post mortem]
- เมื่อข้อมูลเกิน RAM ต้องอ่านเขียนดิสก์ ซึ่งช้ากว่า RAM หลายระดับขนาด (เกิด **Page Fault**)
- Query ช้าลง คำขอที่ค้างสะสมเป็น **Backlog** จนทั้งไซต์ล่ม
- การเพิ่ม Shard ที่สามไม่ช่วยทันที เพราะข้อมูลที่ย้ายออกยังทิ้งหน้าข้อมูลที่ใช้ RAM เท่าเดิม (Fragmentation) ต้อง Compact แบบ Offline ราว 4 ชั่วโมง
- สาเหตุหลักคือหน่วยความจำและการกระจายข้อมูล ไม่ใช่ Global Lock โดยตรง แต่ Lock ที่กว้างมักทำให้ Operation ที่ช้าบล็อกคนอื่นและเกิดคิวยาวได้ง่ายขึ้น

### 3. วิวัฒนาการสู่ WiredTiger

MongoDB ลดปัญหา Lock กว้างนี้ด้วย Lock ที่ละเอียดขึ้นเรื่อย ๆ และ Storage Engine **WiredTiger** (เป็นค่าเริ่มต้นตั้งแต่ 3.2) ซึ่งใช้
- **Document-level Locking:** ให้คนเขียนคนละเอกสารพร้อมกันได้
- **Optimistic Concurrency:** สมมติว่าไม่มีใครแก้ข้อมูลชนกัน แล้วเช็คตอนจบ ถ้าชนค่อยทำใหม่

---

## ขยายความ (Extend)

### หา Serial Bottleneck ด้วย Amdahl's Law

ความเร็วของระบบถูกจำกัดด้วยส่วนที่ **รันขนานไม่ได้** (Sequential part)
- ถ้ามี Lock ที่เป็นคอขวด ต่อให้เพิ่มเซิร์ฟเวอร์หรือ CPU เท่าไหร่ ประสิทธิภาพก็ไม่เพิ่มแบบ Linear

### สังเกตอาการติด Lock ใน Production

- **High CPU Wait / System CPU:** คอร์ใช้เวลากับการจัดการคิว ไม่ใช่งานจริง
- **Lock Percentage > 50%:** (ในเครื่องมือ Monitor) Database ใช้เวลาส่วนใหญ่ถือ Lock ค้างไว้
- **Thread State "Locked":** รันคำสั่ง `db.currentOp()` แล้วเจอ `waitingForLock: true` จำนวนมาก

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. ทำไม Page Fault ถึงทำให้อาการ Global Lock แย่ลง
2. Optimistic Concurrency ต่างจาก Pessimistic Locking อย่างไร
3. ระหว่าง Query ข้อมูล (Read) กับ Update ข้อมูล (Write) ตัวไหนมักสร้างปัญหา Lock มากกว่า

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

เพราะ Page Fault ทำให้เครื่องต้อง **รอ Disk I/O** ซึ่งช้ากว่า RAM หลายระดับขนาด (ตัวเลขประมาณ: RAM ราว 100ns, SSD ราว 100µs, HDD ราว 10ms หรือช้ากว่าราว 1,000 ถึง 100,000 เท่า) ถ้าถือ Lock ค้างไว้ระหว่างรอดิสก์ ทุกคนในระบบจะถูกบล็อกนานขึ้นตามไปด้วย [source: Colin Scott: Latency Numbers Every Programmer Should Know]

**Optimistic** จะ "ลองทำไปก่อน" แล้วเช็คว่าชนไหม (เหมาะกับงานที่ชนกันน้อย) ส่วน **Pessimistic** จะ "ขอล็อกก่อนทำ" (ชัวร์กว่าแต่ช้ากว่า)

**Write** มักสร้างปัญหามากกว่า เพราะต้องขอ Lock แบบ Exclusive (ห้ามคนอื่นอ่าน/เขียน) ส่วน Read มักใช้ Shared Lock (อ่านพร้อมกันได้หลายคน)

</details>

---

## สะท้อนคิด (Reflect)

คุณเคยตรวจ Locking Strategy ของเครื่องมือที่ใช้ไหม ไม่ว่าจะเป็น Database, Message Broker หรือโค้ดในภาษาที่เขียน (เช่น `synchronized` ใน Java หรือ `lock` ใน C#) ระบบที่สเกลได้จริงควร Lock ให้น้อยที่สุดและสั้นที่สุด

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Postgres/09-locking-concurrency|Locking ใน PostgreSQL: ความต่างจาก NoSQL]]
- [[../Observability/01-monitoring-levels|การวัด Saturation และการรอทรัพยากร]]
- [Foursquare Post-mortem: The 11-hour Outage](http://highscalability.com/blog/2010/10/15/foursquare-outage-post-mortem.html)
