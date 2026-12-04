---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [distributed-systems, devops, reliability]
---

# พลังทำลายล้าง (Blast Radius) และรั้วกั้นอัตโนมัติ (Guardrails)

---

## ปฐมนิเทศ (Orient)

*"การลบข้อมูล 5 เครื่อง กับการลบข้อมูล 5,000 เครื่อง ใช้เวลาในคำสั่ง (Enter) เท่ากัน"* นี่คือความเสี่ยงของระบบอัตโนมัติ (Automation) ในยุค Cloud ถ้าไม่จำกัด **Blast Radius** (รัศมีทำลายล้าง) ความผิดพลาดเล็ก ๆ ของวิศวกรคนเดียวอาจทำให้ล่มทั้งภูมิภาค เหมือนเหตุการณ์ AWS S3 ในปี 2017 บทนี้สอนวิธี "สร้างกรง" ขังความผิดพลาดไม่ให้ลุกลาม

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณต้องอัปเดต Configuration ของ Database ทั้ง 100 Cluster ทั่วโลกเพื่อเพิ่มประสิทธิภาพ วิศวกรในทีมเขียน Script เสร็จและทดสอบใน Staging ผ่านแล้ว
>
> **Script:** `update_config.sh --all-regions --force`
>
> **คำถาม:** ในฐานะ Senior Engineer คุณจะให้รัน Script นี้หรือไม่ ถ้าไม่ คุณมีกลยุทธ์ Rollout อย่างไรเพื่อลดความเสี่ยง
>
> **หยุดตรงนี้ก่อน** ลองนึกถึงคำว่า "Blast Radius"

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "รันเลย เพราะทดสอบใน Staging แล้ว" | [incorrect] **อันตราย** Staging ไม่เคยเหมือน Production 100% ความผิดพลาดจะกระจายไปทั่วโลกทันที |
| "รันทีละ Region" | [partial] **ดีขึ้น แต่ยังไม่พอ** Region เดียว (เช่น us-east-1) อาจมีลูกค้าครึ่งบริษัท ถ้าล่มก็ยังหนักอยู่ดี |
| "ใช้ Cell-based และ Canary Rollout" | [correct] **ถูก** แบ่งระบบเป็นหน่วยย่อย (Cells) แล้วปล่อยทีละน้อย พร้อมระบบตรวจสอบอัตโนมัติ |

**หลายคนพลาดเพราะ** ให้ความสำคัญกับ "ความเร็ว" ในการ Deploy มากกว่า "ความปลอดภัย" ในการ Rollback

---

### คำอธิบาย (Explain)

ในระบบขนาดใหญ่ ความผิดพลาดหลีกเลี่ยงไม่ได้ แต่เราควบคุมขอบเขตความเสียหาย (Blast Radius) ไม่ให้กระทบผู้ใช้ทั้งหมดได้ [source: Google SRE Book — Release Engineering]

### 1. Blast Radius คืออะไร

คือขอบเขตสูงสุดที่จะได้รับผลกระทบเมื่อส่วนประกอบหนึ่งพัง
- **Bad Design:** ความผิดพลาดหนึ่งครั้งทำให้ระบบล่ม 100% (Blast Radius = Global)
- **Good Design:** ความผิดพลาดหนึ่งครั้งทำให้ระบบล่ม 1% (Blast Radius = Cell/Partition)

### 2. กลยุทธ์การจำกัด Blast Radius

- **Cell-based Architecture:** แบ่ง Infrastructure เป็น "กรง" (Cells) ที่แยกขาดจากกัน ถ้า Cell A พัง ลูกค้าใน Cell B จะไม่ได้รับผลกระทบ
- **Regional Isolation:** ห้าม Service ใน Region หนึ่งพึ่งพา Service ในอีก Region ระดับ Runtime
- **Control Plane vs. Data Plane:** แยกส่วนที่ใช้ "สั่งการ" ออกจากส่วนที่ใช้ "รับส่งข้อมูล" เพื่อไม่ให้ระบบจัดการพังแล้วลากระบบข้อมูลพังไปด้วย

---

## ขยายความ (Extend)

### Automation Guardrails: รั้วกั้นมนุษย์

อย่าพึ่งแค่สติของวิศวกร ให้ระบบช่วยกั้น
- **Rate Limiting Deployments:** ไม่ให้ Deploy เกิน n% ของ Fleet พร้อมกัน
- **Semantic Validation:** ก่อน Apply Config ใหม่ ระบบต้องเช็คว่าค่าใหม่สมเหตุสมผลไหม (เช่น ค่าเดิมคือ 10 แต่ค่าใหม่คือ 10,000 ให้บล็อกทันที)
- **Automatic Rollback:** ถ้า Error Rate พุ่งหลัง Deploy ให้ระบบ Rollback กลับเวอร์ชันเก่าทันที ไม่ต้องรอคนกด

### กรณีศึกษา: CrowdStrike (2024)

```text
เหตุการณ์ที่คอมพิวเตอร์ Windows ล่มทั่วโลกเกิดจาก **Global Deployment** ที่ไม่มี Guardrail:
- ไฟล์คอนฟิกที่ผิดพลาดถูกส่งไปยังคอมพิวเตอร์ "ทุกเครื่อง" พร้อมกัน
- **บทเรียน:** แม้แต่ไฟล์ข้อมูล (Content Update) ก็ต้องทำ Canary Rollout เหมือนโค้ด
```

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. การแบ่งระบบเป็น "Cells" ช่วยลด Blast Radius ได้อย่างไร
2. "Canary Deployment" ต่างจาก "Blue-Green Deployment" อย่างไรในแง่ความปลอดภัย
3. ยกตัวอย่าง "Guardrail" ที่ควรมีใน Script สำหรับลบทรัพยากร (Delete Script)

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. ช่วยให้ **ความเสียหายถูกจำกัดอยู่ในวงแคบ** (เฉพาะใน Cell นั้น) และไม่ลามไปส่วนอื่นของระบบ
2. **Canary** ปล่อยให้ผู้ใช้ "ส่วนน้อย" ลองใช้ก่อนเพื่อดูผลกระทบ ส่วน Blue-Green มักสลับทั้งหมดในครั้งเดียว (All-or-nothing) จึงมี Blast Radius ใหญ่กว่าถ้ามีบั๊ก
3. ตัวอย่าง Guardrail: **"ห้ามลบเกิน 5% ของจำนวนทั้งหมดต่อครั้ง"** หรือ **"ต้องระบุ Environment ชัดเจน (ห้ามใช้ wildcard)"**

</details>

---

## สะท้อนคิด (Reflect)

> ในงานของคุณ มีจุดไหนที่ "Enter ครั้งเดียวแล้วพังทั้งบริษัท" ได้ไหม ถ้ามี จุดนั้นต้องมี Guardrail หรือแบ่ง Cell เพิ่ม ความเก่งของวิศวกรไม่ได้วัดที่ไม่เคยพลาด แต่วัดที่ "เมื่อพลาดแล้ว ผลกระทบเล็กแค่ไหน"

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-self-recovery\|การออกแบบระบบให้กู้คืนตัวเองได้]]
- [[../Postgres/01-table-partitioning\|Partitioning: การจำกัด Blast Radius ในระดับ Database]]
