---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [cloud, storage, gcp, gcs, cost-optimization]
---

# Cloud Storage: กลยุทธ์การเก็บข้อมูลระดับ Petabyte

---

## ปฐมนิเทศ (Orient)

*"ทำไมไม่เก็บรูปผู้ใช้ไว้ใน Hard Disk ของเซิร์ฟเวอร์เหมือนเดิม?"* เพราะ Local Storage สเกลไม่ได้ และข้อมูลหายถ้าเครื่องพัง **Cloud Storage (Object Storage)** แก้ปัญหานี้ด้วยความทนทาน 99.999999999% บทนี้สอนวิธีจัดการไฟล์จำนวนมากให้ประหยัดเงินและปลอดภัย

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณทำแอป Streaming วิดีโอที่มีไฟล์รวมกว่า **1 PB (1,000 TB)**
> - วิดีโอใหม่ถูกดูบ่อยมากใน 30 วันแรก
> - หลังจากนั้น 90% ของวิดีโอแทบไม่มีคนเปิดดู
> - ต้องการให้ User อัปโหลดไฟล์เข้า Storage ตรง ๆ โดยไม่ผ่านเซิร์ฟเวอร์ของคุณ (เพื่อประหยัด Bandwidth)
>
> **คำถาม:** คุณจะใช้ฟีเจอร์ไหนของ Cloud Storage เพื่อ 1) ลดค่าใช้จ่าย และ 2) ให้ User อัปโหลดไฟล์ได้อย่างปลอดภัย
>
> **หยุดตรงนี้ก่อน** ลองนึกถึงคำว่า **Lifecycle** และ **Signed URL**

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "เก็บไว้ใน Standard Class ตลอดไป" | [incorrect] **เปลืองงบ** ไฟล์ 1PB ที่ไม่มีคนดู ถ้าเก็บใน Standard Class จะจ่ายค่าเก็บแพงเกินจำเป็น |
| "ใช้ Lifecycle Management" | [correct] **ถูก** ย้ายไฟล์ที่ไม่มีคนดูไป Nearline, Coldline หรือ Archive อัตโนมัติ ค่าเก็บต่อ GB ถูกลงมาก แต่ต้องดูค่าดึงข้อมูลและระยะเก็บขั้นต่ำของแต่ละ Class ด้วย [source: Google Cloud: Cloud Storage pricing] |
| "ให้ User ส่งไฟล์ผ่าน API ของเรา" | [partial] **เป็นคอขวด** เซิร์ฟเวอร์จะรับโหลดไม่ไหว (Network IO) ให้ใช้ **Signed URLs** เพื่อให้ User คุยกับ Storage ตรง ๆ |

**ทำไมหลายคนพลาด** เพราะมองว่า Cloud Storage เป็นแค่ "ตู้เก็บของ" และลืมเรื่อง **Cost Tiering** กับ **Security Delegation** ซึ่งเป็นหัวใจของการจัดการข้อมูลขนาดใหญ่

---

## คำอธิบาย (Explain)

### 1. Storage Classes: ยิ่งเก็บนาน ยิ่งจ่ายถูก

เลือก "ชั้น" ของการเก็บข้อมูลให้ตรงกับความถี่ในการเข้าถึง

- **Standard:** ข้อมูลที่เข้าถึงบ่อย (Hot Data) ไม่มีระยะเก็บขั้นต่ำ
- **Nearline:** ข้อมูลที่อ่านหรือแก้โดยเฉลี่ยไม่เกินเดือนละครั้ง (Backup) เก็บขั้นต่ำ 30 วัน
- **Coldline:** ข้อมูลที่เข้าถึงไม่เกินไตรมาสละครั้ง เก็บขั้นต่ำ 90 วัน
- **Archive:** ข้อมูลที่เข้าถึงน้อยกว่าปีละครั้ง เช่น เก็บตามกฎหมาย (Compliance) เก็บขั้นต่ำ 365 วัน

Nearline, Coldline และ Archive มีค่าดึงข้อมูล (Retrieval fee) และถ้าลบหรือย้ายก่อนครบระยะขั้นต่ำจะถูกคิดค่าเก็บส่วนที่เหลือ ทุก Class ดึงข้อมูลได้ในระดับมิลลิวินาที [source: Google Cloud: Storage classes]

### 2. Object Lifecycle Management

อย่ารัน Script ลบไฟล์เอง ให้ใช้ระบบอัตโนมัติ

- **Rule:** "ถ้าไฟล์อายุเกิน 30 วัน ให้ย้ายจาก Standard ไป Nearline"
- **Rule:** "ถ้าไฟล์อายุเกิน 365 วัน ให้ลบทิ้ง"

### 3. Signed URLs (กุญแจชั่วคราว)

อย่าเปิด Bucket เป็น Public (อันตรายมาก) และอย่ารับไฟล์ผ่าน API (ช้า) ให้ทำตามนี้

1. User ขอสิทธิ์อัปโหลดจาก Backend
2. Backend สร้าง **Signed URL** (กุญแจอายุสั้น เช่น 5 นาที) ส่งให้ User
3. User ใช้กุญแจนี้อัปโหลดไฟล์เข้า Storage ตรง ๆ

---

## ขยายความ (Extend)

### การตั้งชื่อไฟล์เพื่อ Performance

Cloud Storage เก็บ Index ของชื่อ Object เรียงตามตัวอักษร ถ้าชื่อเรียงลำดับ (เช่น `image_001.jpg`, `image_002.jpg` หรือชื่อที่ขึ้นต้นด้วย Timestamp) แล้วเขียนเร็วมาก ๆ คำขอจะกองอยู่ช่วงเดียวของ Index และ Auto-scaling ปรับตามไม่ทัน ทำให้ Latency และ Error ชั่วคราวสูงขึ้น

- *เทคนิค:* ถ้าต้องรองรับอัตรา Request สูงมาก (เกินประมาณ 1,000 write/s หรือ 5,000 read/s ต่อ Bucket) ให้ใส่ **Hash Prefix** (เช่น `a1b2_image_001.jpg`) หรือทยอยเพิ่มโหลดทีละน้อย ส่วนงานทั่วไปที่ Request ไม่สูงขนาดนั้นไม่ต้องทำ [source: Google Cloud: Request rate and access distribution guidelines]
- Amazon S3 ปัจจุบันแบ่งขยายตาม Prefix อัตโนมัติ จึงไม่จำเป็นต้องสุ่ม Prefix เหมือนคำแนะนำยุคก่อน [source: AWS: Best practices design patterns, optimizing Amazon S3 performance]

### ความต่างระหว่าง Object กับ Block

| ประเภท | Cloud Storage (Object) | Persistent Disk (Block) |
|:---|:---:|:---:|
| **ความจุ** | ไม่จำกัด (Unlimited) | จำกัดตามขนาดที่ซื้อ |
| **การดึงข้อมูล** | ผ่าน HTTP API | ต้อง Mount เข้ากับเครื่อง |
| **ความเร็ว** | Latency สูงกว่า | Latency ต่ำมาก (เหมาะกับ DB) |

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าต้องเก็บ Log ย้อนหลัง 5 ปีที่แทบไม่เคยเปิดดู Class ไหนถูกที่สุด
> 2. Signed URL ช่วยลดโหลดของ Backend ได้อย่างไร
> 3. ทำไมไม่ควรใช้ Cloud Storage ติดตั้ง OS หรือรัน Database

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Archive Storage** (ถูกที่สุดต่อ GB แต่ค่าดึงข้อมูลแพง และต้องเก็บขั้นต่ำ 365 วัน ข้อมูลยังดึงได้ในระดับมิลลิวินาที)
2. ให้ User **รับส่งข้อมูลกับ Storage ได้โดยตรง** ไม่ต้องผ่าน Bandwidth และ CPU ของ Backend
3. เพราะ Cloud Storage คือ **Object Storage** ที่เข้าถึงข้อมูลทีละชิ้นใหญ่ ๆ ผ่าน HTTP ไม่ได้ออกแบบให้อ่าน/เขียนระดับ Byte (Random Access) ได้เร็วแบบ Hard Disk (Block Storage)

</details>

---

## สะท้อนคิด (Reflect)

ในระบบของคุณ มีไฟล์ชุดไหนที่ตั้งเป็น Public เพียงเพราะขี้เกียจทำระบบยืนยันตัวตนไหม หรือมีข้อมูลชุดไหนที่จ่ายค่าเก็บแพงทั้งที่ไม่มีใครเปิดดูมาเป็นปีแล้ว การจัดการข้อมูลก็คือการจัดการต้นทุนของบริษัท

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Networking/04-cdn-edge-computing|CDN: การนำไฟล์จาก Cloud Storage ไปวางไว้ที่ Edge]]
- [[../Postgres/07-json-jsonb|เมื่อไหร่ควรเก็บข้อมูลใน JSONB และเมื่อไหร่ควรเก็บเป็นไฟล์ใน Storage]]
- [GCP: Best practices for Cloud Storage](https://cloud.google.com/storage/docs/best-practices)
