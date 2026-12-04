---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, caching, redis, performance, reliability]
prerequisites: [distributed/02-consistency-vs-availability]
---

# Cache Invalidation (ยุทธศาสตร์การจัดการข้อมูลในแคช)

---

## ปฐมนิเทศ (Orient)

มีคำพูดในวงการว่า *"มีเพียง 2 เรื่องที่ยากที่สุด คือการตั้งชื่อตัวแปร และการทำให้ข้อมูลในแคชเป็นปัจจุบัน (Cache Invalidation)"* การ "ใส่ Redis" ยังไม่จบเรื่อง ต้องรู้ด้วยว่าจะรับมืออย่างไรเมื่อข้อมูลต้นทางเปลี่ยน และจัดการแคชที่หมดอายุอย่างไรไม่ให้ระบบล่ม

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมี API ที่ถูกเรียก 10,000 ครั้งต่อวินาทีเพื่อดึงโปรไฟล์ผู้ใช้ จึงใช้ **Redis Cache** และตั้ง **TTL (Time-To-Live)** ไว้ 5 นาที ทุกอย่างทำงานได้ดี จนถึงช่วง **Black Friday** ที่ Traffic พุ่งเป็น 100,000 ครั้งต่อวินาที และแคชของผู้ใช้จำนวนมากหมดอายุ "พร้อมกัน" ในวินาทีเดียว
>
> **ข้อจำกัด:**
> - Database รองรับได้สูงสุด 5,000 TPS (Transactions Per Second)
> - เพิ่มงบขยาย Database (Vertical Scaling) ทันทีไม่ได้
>
> **คำถาม:** Database จะเกิดอะไรขึ้น และคุณจะปรับกลยุทธ์ TTL หรือการดึงข้อมูลอย่างไรเพื่อป้องกันเหตุนี้
>
> **หยุดตรงนี้ก่อน** ลองนึกภาพ Request แสนตัวพุ่งเข้าฐานข้อมูลที่รับได้ห้าพัน

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "ตั้ง TTL ให้นานขึ้น" | [partial] **แค่เลื่อนปัญหา** ข้อมูลจะเก่า (Stale) และปัญหาเดิมกลับมาเมื่อ TTL หมดในช่วง Peak Traffic |
| "ทำ Cache Warm-up ก่อนหมดอายุ" | [partial] **ดีแต่ซับซ้อน** ต้องใช้ทรัพยากรเพิ่มเพื่อทำนายว่าคีย์ไหนหมดอายุเมื่อไหร่ ซึ่งอาจไม่คุ้มในระบบที่ข้อมูลหลากหลาย |
| "ใช้ Jitter (สุ่มเวลาหมดอายุ) + Mutex Lock" | [correct] **ถูก** Jitter ช่วยกระจายโหลด ส่วน Mutex Lock ทำให้มี Request เดียวที่ไปดึงข้อมูลจาก DB ลดภาระตอนแคชหมดพร้อมกัน |

**ทำไมการให้เหตุผลแบบนี้สำคัญ** เพราะการหมดอายุของแคชคือความเสี่ยง (Risk) ไม่ใช่แค่การลบข้อมูลทิ้ง ระบบต้องทนต่อสภาวะ Peak ได้

---

## คำอธิบาย (Explain)

### 3 ปัญหาที่เกิดกับระบบแคช

| ปรากฏการณ์ | อาการ | สาเหตุ/ผลกระทบ |
|:---:|---|---|
| **Cache Stampede** | แคชยอดนิยมหมดอายุพร้อมกัน | Request จำนวนมากทะลักเข้า DB โดยตรง DB ล้มและระบบล่มต่อกัน (Cascading Failure) |
| **Cache Penetration** | ค้นหาข้อมูลที่ "ไม่มีอยู่จริง" ซ้ำๆ | Request ทะลุแคชไปถึง DB ทุกครั้ง เพราะข้อมูลไม่มีในแคช มักเกิดจากการยิงด้วย ID ที่สุ่มขึ้นมา |
| **Cache Avalanche** | แคชจำนวนมากพังหรือหมดอายุพร้อมกัน | เกิดจาก Redis Server ล่ม หรือตั้ง TTL เท่ากันหมด ทำให้ DB รับโหลดไม่ไหว |

### กลยุทธ์การอัปเดตข้อมูล (Update Strategies)

1. **Cache-aside (Lazy Loading):** แอปอ่านจากแคชก่อน ถ้าไม่มี (Cache Miss) ค่อยอ่านจาก DB แล้วเขียนกลับลงแคช
   - *สิ่งที่ต้องแลก:* ข้อมูลอาจเก่า (Stale) ถ้าไม่ลบแคชเมื่อ DB อัปเดต
2. **Write-through:** เขียนผ่านแคช ให้แคชเขียนลง DB แบบ Synchronous ก่อนตอบกลับ
   - *สิ่งที่ต้องแลก:* เขียนช้าลง (Latency เพิ่ม) แต่แคชกับ DB ตรงกันมากขึ้น (ไม่ใช่ Transaction เดียวกัน ถ้าฝั่งใดเขียนพลาดก็ยังเหลือช่องว่างได้)
3. **Write-behind (Write-back):** เขียนลงแคชทันที แล้ว Sync ลง DB แบบ Asynchronous
   - *สิ่งที่ต้องแลก:* ข้อมูลอาจหายถ้าแคชล่มก่อน Sync ลง DB (เหมาะกับ Log หรือ Metric)

---

## ขยายความ (Extend)

### เทคนิคเพิ่มเติม

**1. Jitter (Randomized TTL):**
แทนที่จะตั้ง `TTL = 300` วินาทีเป๊ะๆ ให้สุ่มช่วงเวลา เพื่อให้แคชทยอยหมดอายุ:

```python
# ดีกว่า: กระจายโหลดการ Rebuild แคช
base_ttl = 300
jitter = random.randint(-30, 30) 
set_cache(key, value, base_ttl + jitter)
```

**2. Mutex Lock (SET NX):**
ใช้เทคนิค "Single Flight" ให้ Request แรกที่เจอ Cache Miss จอง Lock เพื่อไปดึง DB ส่วน Request อื่นที่ตามมาให้รอ หรือใช้ข้อมูลเก่าไปก่อน:

```redis
# ใช้ SET with NX (Not Exists) เพื่อจองสิทธิ์ดึงข้อมูล
SET lock:profile:123 "locked" NX EX 5
```

**3. Bloom Filter:**
แก้ปัญหา **Cache Penetration** (ข้อมูลที่ไม่มีจริง) โดยใช้ Bloom Filter ตรวจก่อนว่า ID นั้น "น่าจะมี" ใน DB ไหม ก่อนส่ง Request ไปที่ DB [source: Redis Documentation - Bloom Filters]

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไมการใช้ `FlushAll` ใน Redis บน Production ถึงห้ามทำในช่วงที่มี Traffic สูง
> 2. ถ้าระบบต้องการความถูกต้องของข้อมูล 100% (เช่น ยอดเงิน) ควรใช้กลยุทธ์อัปเดตแคชแบบใด

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **เพราะจะทำให้เกิด Cache Avalanche** ข้อมูลทั้งหมดหายทันที ทุก Request วิ่งตรงไปหา Database พร้อมกันจน DB ล่ม
2. **อ่านจาก DB เป็นแหล่งความจริง (Source of Truth) สำหรับยอดเงิน** ส่วนแคชใช้ Write-through หรือ Cache-aside พร้อมลบแคชทันทีเมื่ออัปเดต DB เพื่อลดโอกาสเห็นข้อมูลเก่า (ลดได้ แต่ไม่ถึง 100% เพราะมี Race Condition) และต้องแลกด้วย Latency ที่สูงขึ้นตอนเขียน

</details>

---

## สะท้อนคิด (Reflect)

> ในระบบที่คุณทำอยู่ ถ้า Redis ล่มกะทันหัน Database จะยังรับโหลดไหวไหม คุณมีแผนสำรอง (Fallback Strategy) อย่างไรไม่ให้ระบบล่มตามกัน

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Distributed/02-consistency-vs-availability|CAP Theorem และ Reliability]]
- [[04-database-sharding|Database Sharding: เมื่อฐานข้อมูลตัวเดียวรับโหลดไม่ไหว]]
- [[Distributed/13-probabilistic-data-structures|Probabilistic Data Structures: การใช้ Bloom Filters ป้องกัน Cache Penetration]]
- [[Chat/06-chat-message-storage|ยุทธศาสตร์การเก็บข้อความแชทและชั้นของแคช]]
