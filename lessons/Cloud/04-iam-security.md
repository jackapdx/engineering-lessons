---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [cloud, security, iam, gcp, compliance]
---

# IAM Security: ด่านแรกของการสเกลระบบอย่างปลอดภัย

---

## ปฐมนิเทศ (Orient)

*"ในระบบ Cloud ความผิดพลาดที่ร้ายแรงที่สุดไม่ใช่โค้ดบั๊ก แต่คือการเปิดสิทธิ์กว้างเกินไป"* กุญแจ (API Key) ชุดเดียวที่หลุดสู่สาธารณะ ก็สร้างความเสียหายใหญ่ให้บริษัทได้ **IAM (Identity and Access Management)** ไม่ใช่แค่ Password แต่คือการกำหนดว่า "ใคร" ทำ "อะไร" ได้ที่ "ไหน" บทนี้สอนใช้หลัก **Least Privilege** ปกป้องระบบ

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณสร้าง Microservice ชื่อ **"Log-Processor"**
> - หน้าที่คือดึงไฟล์จาก Cloud Storage มาประมวลผล แล้วเขียนสรุปลง BigQuery
> - วิศวกรคนหนึ่งเสนอให้สร้าง **Service Account** แล้วให้สิทธิ์ **"Owner"** เพื่อให้พัฒนาได้เร็ว
>
> **คำถาม:** ในฐานะ Senior Security Engineer คุณเห็นด้วยไหม ถ้าไม่ คุณจะจำกัดสิทธิ์ของ Log-Processor อย่างไรให้ปลอดภัยที่สุด
>
> **หยุดตรงนี้ก่อน** ลองนึกถึงคำว่า **Blast Radius** (ถ้าระบบนี้ถูกแฮก ความเสียหายจะไปถึงไหน)

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ใช้ Owner ไปก่อน เดี๋ยวค่อยแก้" | [incorrect] **อันตรายมาก** (Technical Debt) ถ้ากุญแจชุดนี้หลุด แฮกเกอร์ลบ Project ทิ้งหรือขโมยข้อมูลทั้งหมดได้ในคลิกเดียว |
| "ให้สิทธิ์ Editor เฉพาะสิ่งที่ใช้" | [partial] **ยังไม่พอ** สิทธิ์ Editor กว้างเกินจำเป็น (เช่น ลบข้อมูลได้) |
| "ใช้ Principle of Least Privilege" | [correct] **ถูก** ให้แค่ `Storage Object Viewer` (อ่านไฟล์) และ `BigQuery Data Editor` (เขียนผลลัพธ์) |

**ทำไมหลายคนพลาด** เพราะเราเลือกความสะดวก (Convenience) ก่อนความปลอดภัย (Security) จนวันที่ระบบเกิดปัญหาจริง

---

## คำอธิบาย (Explain)

### 1. Principle of Least Privilege (PoLP)

หัวใจของความปลอดภัยคือ **"ให้สิทธิ์น้อยที่สุดเท่าที่จำเป็น"**

- ถ้าแอปแค่ "ส่งอีเมล" อย่าให้สิทธิ์ "จัดการเซิร์ฟเวอร์"
- ถ้าแอปแค่ "อ่านข้อมูล" อย่าให้สิทธิ์ "ลบข้อมูล"

### 2. โครงสร้างของ IAM

- **Identity (Who):** มนุษย์ (User Account) หรือโปรแกรม (Service Account)
- **Role (What):** ชุดของสิทธิ์ มี 3 ชนิด คือ Basic Role (เช่น `Viewer`, `Editor`, `Owner`) ที่กว้างมาก, Predefined Role ที่ Google ดูแลให้ต่อ Service และ Custom Role ที่เราเลือก Permission เอง [source: Google Cloud: IAM roles overview]
- **Resource (Where):** สิทธิ์นี้มีผลที่ไหน (เช่น เฉพาะใน Bucket นี้ หรือทั้ง Project)

### 3. กับดักของ Long-lived Keys

การสร้างไฟล์ `.json` (Service Account Key) ไว้ในเครื่องอันตรายมาก

- *ทางออก:* ใช้ **Workload Identity** หรือ **Metadata Server** ให้แอปขอสิทธิ์ชั่วคราวได้ โดยไม่ต้องใช้ไฟล์กุญแจถาวร

---

## ขยายความ (Extend)

### การลดพื้นผิวการโจมตี (Attack Surface)

- **IAM Conditions:** ตั้งให้สิทธิ์มีผลเฉพาะเมื่อตรงเงื่อนไข เช่น ช่วงเวลา (เช่น "ให้สิทธิ์ Admin ได้แค่ช่วงเวลาทำงาน 09:00 - 18:00") หรือ Resource ที่กำหนด
- **Custom Roles:** ถ้า Predefined Role กว้างเกินไป ให้สร้าง Role เองที่เลือกเฉพาะ Permission ที่ต้องใช้จริง แต่ต้องดูแลเอง เพราะ Google ไม่อัปเดต Permission ให้เมื่อมีฟีเจอร์ใหม่ และมีเพดาน 300 Role ต่อ Project หรือ Organization [source: Google Cloud: IAM roles overview]
- **Auditing:** ตรวจ **Audit Logs** สม่ำเสมอว่ามีใครพยายามทำสิ่งที่ไม่มีสิทธิ์ (Access Denied) บ่อยผิดปกติหรือไม่

### ตารางเปรียบเทียบสิทธิ์

| ประเภท | ความเสี่ยง | การใช้งานที่เหมาะสม |
|:---|:---:|:---|
| **Owner** | สูงสุด | เฉพาะแอดมินระบบ (1-2 คน) |
| **Editor** | สูง | การทดสอบใน Sandbox |
| **Viewer** | ต่ำ | คนที่มาดู Monitor หรือ Report |
| **Custom Role** | ต่ำ (ถ้าเลือก Permission พอดีกับงาน) | เมื่อ Predefined Role กว้างเกินไป ให้เริ่มจาก Predefined Role ที่แคบที่สุดก่อน แล้วค่อยทำ Custom Role เมื่อจำเป็น |

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. "Service Account" ต่างจาก "User Account" อย่างไร
> 2. ถ้าไฟล์กุญแจ JSON ของ Service Account หลุดไปที่ GitHub ควรทำอะไรเป็นอย่างแรก
> 3. ทำไมไม่ควรใช้สิทธิ์ "Owner" กับแอปที่รันบน Production

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **User Account** ใช้โดยมนุษย์ (Password/MFA) ส่วน **Service Account** ใช้โดยโปรแกรม/เซิร์ฟเวอร์ (Keys/OIDC)
2. **Revoke (ลบ)** กุญแจชุดนั้นทันทีใน Console เพื่อไม่ให้ใช้งานได้อีก แล้วเริ่มเปลี่ยนกุญแจใหม่ (Key Rotation)
3. เพราะสิทธิ์ Owner **จัดการค่าใช้จ่าย ลบโปรเจกต์ และเข้าถึงข้อมูลทุกอย่างได้** ถ้าแอปถูกเจาะ (Exploited) แฮกเกอร์จะคุมทุกอย่างใน Cloud ได้ทันที

</details>

---

## สะท้อนคิด (Reflect)

ในทีมของคุณตอนนี้ ใครมีสิทธิ์ "Owner" บ้าง และจำเป็นต้องใช้จริงหรือไม่ การล้างสิทธิ์ (IAM Cleanup) เป็นงานที่คุ้มที่สุดอย่างหนึ่งของ SRE เพราะลดความเสี่ยงที่ประเมินค่าไม่ได้

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-cloud-run-functions|การตั้งค่าสิทธิ์ให้ Cloud Run Functions รันอย่างปลอดภัย]]
- [[../Distributed/04-spof|IAM เป็น Single Point of Failure ได้อย่างไร?]]
- [GCP: Best practices for using service accounts](https://cloud.google.com/iam/docs/best-practices-service-accounts)
