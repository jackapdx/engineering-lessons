---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [networking, load-balancing, system-design]
---

# Load Balancing (L4 vs L7): การจัดระเบียบ Traffic ขนาดใหญ่

---

## ปฐมนิเทศ (Orient)

ในระบบที่มีผู้ใช้นับล้าน Load Balancer ไม่ได้แค่สลับกันส่ง Request (Round Robin) แต่ต้องตัดสินใจว่า Request นี้ควรไปที่ไหนเพื่อให้ระบบเร็วและไม่พัง การเลือกระหว่าง **Layer 4** กับ **Layer 7** คือการเลือกระหว่างความเร็วดิบกับความฉลาดในการจัดการ บทนี้สอนเลือกตามสถานการณ์จริง

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ E-commerce ขนาดใหญ่ที่มี 3 บริการหลัก
> 1. **Order Service** (เน้นความปลอดภัย)
> 2. **Product Catalog** (อ่านข้อมูลปริมาณมาก)
> 3. **Image/Video Service** (ไฟล์ขนาดใหญ่)
>
> **โจทย์:** ต้องการให้ Traffic ที่ขอรูปภาพ (`/images/*`) ไปหาเซิร์ฟเวอร์ชุดที่ปรับแต่งมาสำหรับส่งไฟล์โดยเฉพาะ ส่วน Request อื่นให้กระจายตามความเหมาะสม
>
> **คำถาม:** คุณควรเลือก Load Balancer ระดับใด (L4 หรือ L7) และเพราะอะไร
>
> **หยุดคิดสักครู่** คำใบ้: Load Balancer ต้อง "แอบดู" อะไรใน Request ถึงจะรู้ว่าเป็นไฟล์รูปภาพ

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "Layer 4 (Transport)" | [incorrect] **ทำไม่ได้** L4 เห็นแค่ IP และ Port ไม่รู้ว่า URL คืออะไร จึงแยก `/images/*` ออกจาก `/api/*` ไม่ได้ |
| "Layer 7 (Application)" | [correct] **ถูก** L7 อ่าน HTTP Headers, URL Path และ Cookies ได้ จึงทำ Content-based Routing ได้แม่นยำ |
| "ใช้อันไหนก็ได้" | [partial] **ไม่จริง** แต่ละตัวมี Trade-off เรื่อง Latency และทรัพยากรที่ใช้ (CPU/Memory) ต่างกันมาก |

**ทำไมหลายคนพลาด** เพราะเรามักคิดว่า Load Balancer ทุกตัวทำงานเหมือนกัน แต่ L4 ทำงานที่ระดับ "ท่อ" (TCP/UDP) ส่วน L7 ทำงานที่ระดับ "เนื้อความ" (HTTP/HTTPS)

---

### คำอธิบาย (Explain)

การเลือกประเภท Load Balancer ขึ้นอยู่กับว่าต้องการความเร็ว (L4) หรือความฉลาด (L7) ในการจัดการ Traffic [source: NGINX Documentation — Layer 4 and Layer 7 Load Balancing]

### 1. Layer 4 Load Balancing (Transport Layer)

ทำงานที่ระดับโปรโตคอล TCP/UDP
- **มองเห็นอะไร:** Source IP, Destination IP, Port
- **ข้อดี:** **เร็วมาก (Low Latency)** เพราะไม่ต้องแกะ Packet HTTP มาอ่าน ใช้ทรัพยากรน้อย
- **ข้อเสีย:** ไม่รู้เนื้อหา (Content-blind) กระจายโหลดได้ตาม IP/Port เท่านั้น

### 2. Layer 7 Load Balancing (Application Layer)

ทำงานที่ระดับโปรโตคอล HTTP/HTTPS
- **มองเห็นอะไร:** URL Path, Headers, Cookies, Query Parameters
- **ข้อดี:** **รู้เนื้อหา (Content-aware)** ทำ Path-based routing, Header-based routing หรือ Session Persistence (Sticky Sessions) ได้
- **ข้อเสีย:** ช้ากว่า L4 เล็กน้อย (เพราะต้องแกะอ่านข้อมูล) และใช้ CPU/Memory ของ LB มากกว่า

### ตารางสรุปความต่าง

| คุณสมบัติ | Layer 4 (L4) | Layer 7 (L7) |
|:---|:---:|:---:|
| **ระดับการมองเห็น** | IP / Port | HTTP Headers / URL / Cookies |
| **ความเร็ว** | สูงที่สุด | สูง (แต่ช้ากว่า L4) |
| **ความฉลาด** | ต่ำ (Round Robin / Least Conn) | สูง (Path-based / Cookie-based) |
| **ความซับซ้อน** | ต่ำ | สูง |

---

## ขยายความ (Extend)

### เมื่อไหร่ควรใช้ L4 vs L7

**ใช้ Layer 4 เมื่อ**
- ต้องการความเร็วสูงสุด (High Throughput) เช่น ระบบฐานข้อมูลหรือ Streaming สด
- แอปไม่ได้ใช้ HTTP (เช่น ใช้โปรโตคอลของตัวเอง)

**ใช้ Layer 7 เมื่อ**
- ทำ Microservices โดยมีจุดรับ Traffic เดียว (API Gateway)
- ต้องการทำ A/B Testing หรือ Canary Deployment โดยแยกตาม User Header
- ต้องการทำ SSL/TLS Offloading (ให้ LB ถอดรหัส HTTPS แทน Server)

### L4 + L7 Hybrid

ในระบบขนาดใหญ่ มักใช้ทั้งสองตัวร่วมกัน

```text
[Internet] 
    │
    ▼
[L4 Load Balancer] (กระจายโหลดระดับภูมิภาค / IP)
    │
    ▼
[L7 Load Balancer] (กระจายโหลดตาม URL / Microservices)
    │
    ▼
[Application Servers]
```

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. ถ้าต้องการให้ User ที่ล็อกอินแล้วไปหาเซิร์ฟเวอร์เครื่องเดิมเสมอ (Sticky Session) โดยใช้ Session Cookie ต้องใช้ LB เลเยอร์ไหน
2. ระหว่าง L4 กับ L7 ตัวไหนมีโอกาสเป็นคอขวด (Bottleneck) เรื่อง CPU มากกว่า
3. ทำไม L4 ถึงเร็วกว่า L7

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**Layer 7** เพราะต้องอ่านค่าจาก Cookies

**Layer 7** เพราะต้อง "ถอดรหัส" (Decrypt HTTPS) และ "วิเคราะห์" เนื้อความ HTTP

เพราะ L4 **ไม่ต้องดูเนื้อหาข้างใน** (Data Payload) แค่ดูจ่าหน้าซอง (IP/Port) แล้วส่งต่อทันที

</details>

---

## สะท้อนคิด (Reflect)

ในระบบที่คุณใช้อยู่ จำเป็นต้องใช้ความสามารถของ Layer 7 ไหม หรือกำลังจ่าย Latency ให้กับความสามารถที่ไม่ได้ใช้ การเลือก Load Balancer ให้ถูกช่วยประหยัดทั้งค่าใช้จ่ายและเวลาแก้ปัญหา Performance ในระยะยาว

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[04-cdn-edge-computing|CDN & Edge: การกระจายโหลดในระดับโลก]]
- [[../Distributed/04-spof|SPOF: เมื่อ Load Balancer กลายเป็นจุดอ่อนเสียเอง]]
- [System Design Primer: Load Balancing Section](https://github.com/donnemartin/system-design-primer#load-balancer)
