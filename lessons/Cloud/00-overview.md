---
verified: false
contentType: overview
level: senior
status: polished
tags: [chat-exp, system-design, cloud, gcp, serverless]
---

# Cloud Infrastructure: สถาปัตยกรรมคลาวด์ยุคใหม่

> [!info] ปฐมนิเทศ
> ย้ายระบบขึ้นคลาวด์แล้วงานยังไม่จบ สิ่งที่ต้องเลือกต่อคือจะ "รันงานที่ไหน" ให้คุ้มและสเกลได้ดี
>
> ซีรีส์นี้พาดูองค์ประกอบหลักของ Modern Cloud ตั้งแต่ Serverless Computing ไปจนถึง Network และความปลอดภัยระดับ Infrastructure

Each lesson takes **5-10 minutes** based on the **Learning Loop** principle.

## แผนผังการเรียนรู้ (Roadmap)

### Path A: Serverless Computing & Storage → #1, 2

[[01-cloud-run-functions|Cloud Run Functions]] (Compute) + [[02-cloud-storage|Cloud Storage]] (Object Store) เรียนวิธีรันโค้ดและเก็บไฟล์ให้สเกลได้

### Path B: Managed Resources & Security → #3, 4

[[03-managed-databases|Managed Databases]] ลดภาระการดูแล DB ด้วย Cloud SQL/Firestore

[[04-iam-security|IAM Security]] ปกป้องระบบด้วยการจัดการสิทธิ์แบบเข้มงวด

## รายชื่อบทเรียนทั้งหมด (Lesson List)

| # | บทเรียน | คำถามสัมภาษณ์ |
|---|---|---|
| 1 | [[01-cloud-run-functions\|Cloud Run Functions]] |"Cloud Functions ต่างจาก Cloud Run อย่างไร? และวิธีแก้ปัญหา Cold Start" |
| 2 | [[02-cloud-storage\|Cloud Storage]] |"จะเก็บไฟล์ 1PB อย่างไรให้ประหยัดเงินที่สุด? และ Signed URLs ทำงานอย่างไร" |
| 3 | [[03-managed-databases\|Managed Databases]] |"เมื่อไหร่ควรใช้ Cloud SQL และเมื่อไหร่ควรไป Firestore? ดู High Availability ให้ละเอียด" |
| 4 | [[04-iam-security\|IAM Security]] |"Principle of Least Privilege คืออะไร? และทำไมการใช้ Root Key ถึงอันตรายมาก" |

> [!question] ลองทำก่อน
> สมมติงานของคุณ "รันแค่นาทีละครั้ง" และแต่ละครั้งใช้เวลาทำงานแค่ 2 วินาที
> 1. จะเปิด Virtual Machine (VM) ทิ้งไว้ 24 ชม. หรือใช้ Serverless
> 2. ถ้างานนี้ใช้ Memory มาก แต่รันแค่แป๊บเดียว ตัวเลือกไหนถูกที่สุด
>
> หยุดคิด 30 วินาที แล้วเริ่มเรียนบทที่ 1
