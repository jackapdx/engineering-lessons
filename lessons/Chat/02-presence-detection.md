---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, redis, real-time, presence]
prerequisites: [Chat/01-websocket-realtime]
---

# Presence Detection (การออกแบบระบบสถานะ Online/Offline)

---

## ปฐมนิเทศ (Orient)

"จุดสีเขียว" ที่บอกว่าใครออนไลน์ ดูเหมือนง่าย แค่เก็บ `is_online` ไว้ในฐานข้อมูล แต่เมื่อมีผู้ใช้หลักล้านและสถานะเปลี่ยนทุกวินาที ฐานข้อมูลแบบเดิมจะกลายเป็นคอขวดทันที บทนี้ใช้ **Redis** กับ **Heartbeat Mechanisms** สร้าง Presence ที่เร็วและแม่น โดยคำนึงว่าแอปมักปิดตัวโดยไม่ได้บอกลา

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบฟีเจอร์ "Online Status" และ "Last Seen" ให้แอปแชทที่มีผู้ใช้ 10 ล้านคน เมื่อผู้ใช้เปิดแอปต้องขึ้น Online ทันที และเมื่อหายไปต้องแสดงเวลาล่าสุดที่ออนไลน์
>
> **ข้อจำกัด:**
> - ต้องรองรับการอัปเดตสถานะบ่อย ๆ (เช่น ทุก 30 วินาทีต่อคน)
> - ต้องแม่นยำแม้ผู้ใช้เน็ตหลุด (Unexpected Disconnection) ซึ่งแอปไม่มีโอกาสส่งสัญญาณ "Offline" มาบอก Server
> - ต้องลดภาระการเขียน (Write Load) ของฐานข้อมูลหลักให้มากที่สุด
>
> **คำถาม:** ถ้าใช้ SQL Database (เช่น PostgreSQL) `UPDATE status = 'online'` ทุกครั้งที่ผู้ใช้ขยับตัว จะเกิดอะไรขึ้นเมื่อมีผู้ใช้พร้อมกัน 1 ล้านคน และจะออกแบบกลไกให้สถานะกลายเป็น Offline เองโดยอัตโนมัติอย่างไร

**หยุดตรงนี้ก่อน** ลองนึกถึงความต่างระหว่างการ "จดลงกระดาษ (Disk)" กับการ "จำไว้ในหัว (RAM)"

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ใช้ SQL แล้วเพิ่ม Index" | [incorrect] **ไม่ไหว** 1 ล้าน Updates ต่อวินาทีทำให้ Database เกิด Lock Contention มหาศาล และ Disk I/O พุ่งจนระบบล่ม |
| "ใช้ Redis เก็บสถานะ" | [partial] **ใกล้เคียง** Redis เร็วพอจะรับโหลดได้ แต่ยังไม่ได้แก้ปัญหา "การไม่บอกลา" ถ้ารอให้ Client ส่ง "Offline" มาอย่างเดียว สถานะจะค้างเป็น Online เมื่อเน็ตหลุด |
| "ใช้ Redis + Heartbeat (TTL)" | [correct] **ถูก** เราเชื่อใจ Client ได้ไม่เต็มที่ การใช้ Heartbeat ร่วมกับคีย์ที่หมดอายุเองได้ (TTL) เป็นวิธีที่ใช้กันทั่วไปในระบบขนาดใหญ่ |

**ทำไมเหตุผลข้อนี้สำคัญ** เพราะระบบต้องทน Failure ได้ (Fault Tolerant) แอปที่ปิดตัวโดยไม่บอกเป็นเรื่องปกติ (Expected Failure) ที่ต้องรับมือให้ได้

---

## คำอธิบาย (Explain)

### กลยุทธ์ Heartbeat (Heartbeat Mechanism)

อย่าเก็บ Online/Offline เป็นค่าคงที่ ให้คิดจาก **ความสดใหม่ (Freshness)** ของข้อมูล

1. **Heartbeat:** เมื่อผู้ใช้ออนไลน์ แอปส่งสัญญาณเล็ก ๆ (Heartbeat) ไปที่ Server ทุก 30 วินาที
2. **Redis SET with TTL:** เมื่อได้รับสัญญาณ Server บันทึกลง Redis
   `SET user:presence:123 "online" EX 60` (ตั้งเวลาหมดอายุ 60 วินาที)
3. **Automatic Offline:** ถ้าผู้ใช้เน็ตหลุด สัญญาณจะหาย และคีย์ใน Redis จะ **Expire** เอง นี่คือการเปลี่ยนเป็น Offline ที่แม่นและเบาที่สุด

### การแสดงสถานะ "Last Seen"

ต้องรู้ว่าเขาหายไปนานแค่ไหน โดยไม่เพิ่มภาระให้ DB

- **Online:** ตรวจว่าคีย์ `user:presence:123` ยังอยู่ใน Redis หรือไม่
- **Last Seen:** บันทึก `last_active_at` ลง DB หลักเฉพาะตอนที่ผู้ใช้เริ่มหายไป (Detect ผ่าน Redis Expire Event) หรือใช้ Batch Update ทุก 5-10 นาทีเพื่อลด Write Load [source: Slack Engineering - Scaling Presence]

---

## ขยายความ (Extend)

### การกระจายสถานะ (Presence Broadcasting)

เมื่อ A ออนไลน์ เพื่อน ๆ จะรู้ได้อย่างไร

- **Approach 1: Pull (ช้า):** แอปของเพื่อนเรียก API มาเช็คเอง เปลืองทรัพยากรและ Latency สูง
- **Approach 2: Push via Redis Pub/Sub (เร็ว):** เมื่อ A ส่ง Heartbeat Server ประกาศผ่าน Redis Pub/Sub ไปยัง WebSocket Server ทุกตัวที่มีเพื่อนของ A เชื่อมต่ออยู่

### ปัญหาของ "คนดัง" (The Celebrity Problem)

ถ้าคนที่มี Follower 10 ล้านคนออนไลน์ แล้ว Push หาทุกคนพร้อมกัน จะเกิด **Fan-out Explosion**

- **วิธีแก้:** ไม่ Push สถานะของคนดังหาทุกคน แต่ใช้ **Lazy Loading** ให้แอปเช็คสถานะเฉพาะตอนเปิดหน้าโปรไฟล์หรือหน้าแชทกับคนนั้นจริง ๆ

### กรณีศึกษา: สถาปัตยกรรมสถานะในระบบแชทจริง

ในระบบของเราที่รองรับ Agent หลายช่องทาง

- ใช้ **Firebase Realtime DB** เป็นสถานะหลัก เพราะมี `onDisconnect` ที่เปลี่ยนสถานะใน DB ทันทีเมื่อการเชื่อมต่อ WebSocket หลุด
- **Trade-off:** ค่าใช้จ่ายสูงกว่า Redis แต่ลดความซับซ้อนของ Backend Logic ที่ต้องเขียนเองได้มาก

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไมควรตั้ง TTL ใน Redis ให้ยาวกว่าความถี่ของ Heartbeat (เช่น ส่งทุก 30 วิ แต่ TTL 60 วิ)
> 2. "Fan-out" ในระบบ Presence คืออะไร และทำไมอันตรายเมื่อมีผู้ใช้ระดับล้านคน

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **เพื่อเผื่อเวลา (Buffer)** ถ้าเครือข่ายกระตุกเล็กน้อยหรือแอปช้าลงชั่วคราว สถานะจะไม่กะพริบ (Flapping) ไปมาระหว่าง Online/Offline
2. **การกระจายข้อมูลจาก 1 ไปหา N** เมื่อคน 1 คนเปลี่ยนสถานะ ต้องส่งข้อมูลหาเพื่อน N คน ถ้า N ใหญ่มาก (เช่นคนดัง) โหลดการส่งจะสูงจน Server รับไม่ไหว

</details>

---

## สะท้อนคิด (Reflect)

ลองสังเกตแอปที่คุณใช้ มีตอนไหนที่สถานะ "Online" ไม่ตรงกับความจริงไหม หลังเรียนบทนี้ คุณคิดว่าเกิดจาก Trade-off หรือข้อจำกัดทางเทคนิคตรงไหน

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-websocket-realtime|WebSocket: ท่อส่งสัญญาณสำหรับ Heartbeat]]
- [[04-push-notifications|การส่ง Push เมื่อสถานะ Presence กลายเป็น Offline]]
- [Deep Dive: การจัดการ Redis Expire Events สำหรับระบบ Presence](../../Architecture/redis-expire-logic.md)
