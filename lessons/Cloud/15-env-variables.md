---
verified: false
contentType: learning-loop
level: beginner
status: polished
tags: [devops, security, configuration, 12-factor-app]
prerequisites: [core/10-monolith-microservice-monorepo]
---

# .env (การจัดการ Config ผ่าน Environment Variables)

---

## ปฐมนิเทศ (Orient)

แอปมักต้องใช้ข้อมูลที่เปลี่ยนตามสภาพแวดล้อม (Environment) เช่น URL ของ Database หรือความลับ (Secrets) อย่าง API Keys ถ้าเขียนค่าเหล่านี้ลงใน Code ตรงๆ (Hardcoding) จะย้ายแอปไปรันที่อื่น (เช่น Server จริง) ไม่สะดวก และที่ร้ายแรงที่สุดคือความลับอาจรั่วเมื่อนำโค้ดขึ้นระบบควบคุมเวอร์ชัน (Version Control) การจัดการค่าเหล่านี้อย่างปลอดภัยจึงเป็นรากฐานของสถาปัตยกรรมซอฟต์แวร์ที่แข็งแรง

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณพัฒนา Node.js App และต่อ Database ในเครื่องตัวเอง (Local) แต่ตอน Deploy ขึ้น Server จริง (Production) Database URL จะเปลี่ยน และคุณใช้ API Key สำคัญของ Stripe ตัดเงินลูกค้า
>
> **ข้อจำกัด:**
> - ห้ามนำ API Key และ Password ของ Production ใส่ในไฟล์ที่ Commit เข้า Git เด็ดขาด (ความลับรั่ว)
> - เพื่อนร่วมทีมต้องดึงโค้ดมารันในเครื่องตัวเองได้ และต้องรู้ว่าต้องตั้งค่าอะไรบ้าง
> - ต้อง Deploy ผ่าน Docker หรือ Cloud Provider (เช่น Vercel, Google Cloud Run) ได้ราบรื่น
>
> **คำถาม:** วิธีไหนสมดุลที่สุดในการจัดการ Database URL และ API Key ในโปรเจกต์นี้
> 1. สร้างไฟล์ `config.js` แยก ใส่ URL กับ Key ทุกสภาพแวดล้อมไว้ในนั้น แล้ว Commit เข้า Git เพื่อให้ทุกคนใช้เหมือนกัน
> 2. เขียนค่าเหล่านั้นลงใน Code ตรงๆ แต่ใช้ `if-else` เช็กว่ารันที่ไหน (เช่น `if (env === 'prod') { url = '...' }`)
> 3. ใช้ Environment Variables ระดับระบบปฏิบัติการ ดึงค่าจริงจากไฟล์ที่ถูก Ignore ใน Git และสร้างไฟล์แม่แบบไว้ใน Git
> 4. เก็บเฉพาะ Password ไว้ในไฟล์ `password.txt` ส่วน URL ปล่อยไว้ในโค้ด แล้วอ่านรหัสผ่านตอนโปรแกรมเริ่มทำงาน
>
> **หยุดตรงนี้ก่อน** ลองนึกถึงความเสี่ยงเมื่อ Source Code หลุด หรือเมื่อมีคนใหม่เข้าทีม เขาจะตั้งค่าโปรเจกต์ได้อย่างไร

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "config.js ใน Git" | [incorrect] **อันตราย** ความลับรั่วเข้า Git ทันที และตอน Deploy ต้องระวังไม่ให้ไฟล์นี้หลุดสู่สาธารณะ |
| "if-else ใน Code" | [partial] **ไม่ยืดหยุ่น** ความลับ (Secrets) ยังอยู่ใน Source Code แม้จะแยกเงื่อนไขแล้ว และดูแลยากขึ้นเมื่อมีหลายสภาพแวดล้อม (Dev/Staging/QA/Prod) |
| "Environment Variables" | [correct] **ถูก ตรงตามหลักปฏิบัติทั่วไป** แยก Config ออกจาก Code ชัด ไฟล์ความลับเก็บแยก และไฟล์แม่แบบเป็นเอกสารบอกทีมว่าต้องใช้ตัวแปรอะไร |
| "password.txt" | [partial] **จัดการยาก** ปลอดภัยกว่า Hardcode เล็กน้อย แต่ใช้งานยากใน Container และ Cloud ที่มักส่ง Config ผ่าน Environment ของระบบปฏิบัติการ |

**ทำไมการให้เหตุผลแบบนี้สำคัญ**
การแยก Config ออกจาก Code เป็นเรื่องของ **ความปลอดภัย (Security)** และ **ความสามารถในการย้ายที่รัน (Portability)** ซึ่งทำให้แอปพร้อมสำหรับ CI/CD และ Scale บน Cloud

### คำอธิบาย (Explain)

การแยก Config ออกจากโค้ดด้วย Environment Variables เป็นแกนของแอปที่ Scale ได้และปลอดภัย [source: The Twelve-Factor App: III. Config]

Environment Variables คือตัวแปรที่เก็บนอกโปรแกรม (ระดับ OS หรือ Container) โปรแกรมอ้างอิงค่าเหล่านี้ได้ตอนทำงาน

หลักการ **12-Factor App (หมวด Config)** ให้บททดสอบ (litmus test) ว่า ถ้าโค้ดทั้งก้อนถูกเปิดเป็น Open Source ได้ทุกเมื่อโดยไม่ทำให้ Credentials รั่ว แสดงว่าแยก Config ออกจากโค้ดถูกแล้ว นั่นหมายความว่า Config ไม่ใช่ส่วนหนึ่งของ Code

### การเปรียบเทียบวิธีจัดการ Config

| Approach | สิ่งที่แก้ปัญหาได้ (Solves) | สิ่งที่ต้องแลก (What You Give Up) | เหมาะกับสถานการณ์ (Best When) |
|---|---|---|---|
| **Hardcoding / Config Files ใน Git** | ใช้งานง่ายที่สุดตอนแรก | **ความปลอดภัย** (Secrets รั่ว), ความสะดวกตอน Deploy ข้าม Env | โค้ดทดสอบสั้นๆ ที่ไม่มีความลับ |
| **Environment Variables (.env)** | แยก Config ชัด, ปลอดภัยบน Git | Type Safety (ตัวแปรเป็น String ทั้งหมด), ต้องกระจายไฟล์ .env เองในทีม | โปรเจกต์ทั่วไป ขนาดกลาง การพัฒนาบน Local |
| **Secret Management Service** | ศูนย์รวมความลับ, ทำ Rotation ง่าย, ปลอดภัยสูงสุด | ตั้งค่าเชื่อมต่อซับซ้อนช่วงแรก, อาจมีค่าใช้จ่าย (เช่น AWS Secrets Manager) | ระบบ Production สเกลใหญ่, สถาปัตยกรรม Microservices |

### แนวปฏิบัติกับไฟล์สภาพแวดล้อม

- **`.env`:** ไฟล์เก็บ Config จริง (ห้าม Commit ต้องระบุใน `.gitignore`)
- **`.env.example`:** ไฟล์แม่แบบที่มีแต่ชื่อคีย์ (Commit ได้) เป็นคู่มือให้ทีม

```bash
# .env (Local Only - ห้าม Commit เด็ดขาด)
DB_URL=postgresql://user:password@localhost:5432/mydb
STRIPE_API_KEY=sk_test_your_stripe_test_key_here

# .env.example (Safe to Commit)
DB_URL=postgresql://localhost:5432/mydb
STRIPE_API_KEY=
```

```javascript
// ตัวอย่าง Code (Node.js)
require('dotenv').config();

// Limitation: process.env เก็บค่าเป็น String เสมอ
// ไม่ควรเชื่อถือ Type และควรทำ Validation ก่อนใช้งาน (เช่น ด้วย Zod)
const port = parseInt(process.env.PORT || '3000', 10);
const dbUrl = process.env.DB_URL;

if (!dbUrl) {
  throw new Error('Missing DB_URL environment variable');
}
```

> **อ้างอิง:**
> - [The Twelve-Factor App: III. Config](https://12factor.net/config)
> - [Node.js Documentation: process.env](https://nodejs.org/api/process.html#processenv)

## ขยายความ (Extend)

### ควรใช้ Environment Variables เมื่อ...

- เก็บ Credentials และ Secrets (API Keys, Passwords, Access Tokens)
- เก็บค่า Endpoint ที่เปลี่ยนตาม Environment (URL ของ Database หรือ External API)
- ควบคุม Feature Flags เพื่อเปิด/ปิดฟีเจอร์โดยไม่ต้องแก้โค้ด (ต้อง Restart หรือ Redeploy เพื่อให้ค่าใหม่มีผล ถ้าต้องสลับแบบ Runtime ควรใช้ Feature Flag Service)

### ควรหลีกเลี่ยงการพึ่งแต่ไฟล์ .env เมื่อ...

- จำนวนตัวแปร Config เพิ่มเป็นหลักร้อย (ควรใช้ Config Server หรือ Consul)
- เป็นโครงสร้างพื้นฐานที่ต้องหมุนเวียน (Rotate) รหัสผ่านทุกวันโดยอัตโนมัติ (ควรใช้ Secret Manager แทน)

### สิ่งที่ต้องแลก (Trade-offs)

- **Validation Issues:** แอปอาจพังตอนทำงาน (Runtime Error) ถ้าลืมตั้งตัวแปรใน Production ควรใช้เครื่องมือเช็ก (Schema Validation) ตั้งแต่แอปเริ่มทำงาน
- **Secret Sprawl:** เมื่อมี Microservices หลายตัว การจัดการไฟล์เหล่านี้ของทุกตัวบนเครื่องนักพัฒนาจะสับสนขึ้น

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ทำไมต้องมีไฟล์ `.env.example` ควบคู่กับไฟล์ที่มีค่าจริง
> 2. สมมติเผลอ Push ไฟล์ความลับที่มี Database Password ของ Production ขึ้น GitHub สาธารณะ การลบไฟล์แล้ว Commit ทับใหม่ปลอดภัยพอไหม

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **เพื่อการสื่อสารในทีม** ไฟล์แม่แบบไม่เก็บความลับ แต่บอกเพื่อนร่วมทีมหรือผู้รับงานต่อว่า "แอปนี้ต้องใช้ตัวแปรอะไรบ้างถึงจะรันได้"
2. **ไม่พอและอันตรายมาก** เพราะ Git เก็บประวัติย้อนหลังทั้งหมด ใครก็ดู History แล้วเอา Password ไปใช้ได้ วิธีแก้ที่ถูกคือ **(1) เปลี่ยน Password นั้นทิ้งทันที** (Revoke/Rotate) และ (2) อาจลบประวัติ Git ด้วยเครื่องมืออย่าง BFG หรือ `git-filter-repo`

</details>

## สะท้อนคิด (Reflect)

> ในโปรเจกต์ปัจจุบันของคุณ มี API Key หรือ Token ที่ฮาร์ดโค้ดอยู่ในซอร์สโค้ดไหม ถ้าโค้ดโปรเจกต์นี้หลุดสู่สาธารณะวันนี้ ความเสียหายจะรุนแรงแค่ไหน

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[11-zero-downtime-deployment|Zero-downtime Deployment]]
- [[../Cloud/04-iam-security|Cloud/IAM Security]]
- [[../Postgres/06-connection-pooling-replicas|Postgres/Connection Pooling]]
