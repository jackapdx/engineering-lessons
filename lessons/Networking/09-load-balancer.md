---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, networking, load-balancing, high-availability]
prerequisites: []
---

# Load Balancer (ตัวจัดสมดุลภาระงาน)

---

## ปฐมนิเทศ (Orient)

เมื่อเซิร์ฟเวอร์เครื่องเดียวรับไม่ไหว (Vertical Scaling ถึงขีดจำกัด) ทางออกคือเพิ่มเซิร์ฟเวอร์หลายเครื่องมาช่วยกัน (Horizontal Scaling) แต่ต้องตอบให้ได้ว่า **"จะส่งผู้ใช้ไปเครื่องไหน"**

Load Balancer ไม่ได้แค่สลับคิว มันกำหนดความเร็ว (Latency) และความน่าเชื่อถือ (Availability) ของระบบ ถ้าเลือกกลยุทธ์ผิด เซิร์ฟเวอร์บางเครื่องจะโหลดหนักเกินไป ขณะที่บางเครื่องว่างงาน

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบประมวลผลวิดีโอ มีเซิร์ฟเวอร์ใน Pool 3 เครื่องที่สเปกต่างกัน:
> - **Server A:** High-spec (32 Cores, 128GB RAM)
> - **Server B:** Mid-spec (8 Cores, 32GB RAM)
> - **Server C:** Mid-spec (8 Cores, 32GB RAM)
>
> **งานที่เข้ามา:** หนักไม่เท่ากัน บางงานใช้ 1 วินาที บางงานใช้ 5 นาที (Long-running tasks)
>
> **คำถาม:** ตอนนี้ **Server A มี 5 connections** (งานหนัก), **Server B มี 2 connections** (งานเบา) และ **Server C มี 2 connections** (งานเบา) คุณจะเลือกอัลกอริทึมไหนเพื่อให้ Throughput สูงที่สุดและไม่เกิดคอขวด
>
> **หยุดตรงนี้ก่อน** อย่าเพิ่งตอบ "Least Connections" เพราะอาจเป็นกับดัก

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "Least Connections (ส่งไป B หรือ C)" | [partial] **เกือบถูก แต่พลาดจุดสำคัญ** B/C มี connection น้อยกว่า (2 vs 5) แต่ Server A แรงกว่าถึง 4 เท่า ถ้าส่งงานใหม่ไป B/C เครื่องสเปกต่ำอาจล้ม ขณะที่เครื่องแรงยังว่างอยู่มาก |
| "Weighted Least Connections" | [correct] **ถูก** ต้องคิด "จำนวนการเชื่อมต่อ" ร่วมกับ "ความสามารถของเซิร์ฟเวอร์" (Weight) อัลกอริทึมนี้ส่งงานให้ A มากกว่าแม้ connection เยอะกว่า เพราะ A จัดการได้เร็วกว่ามาก |
| "Round Robin" | [incorrect] **อันตราย** เมื่อเครื่องแรงไม่เท่ากันและงานหนักไม่เท่ากัน Round Robin ทำให้ระบบล้มต่อกันได้ง่าย (Cascading Failure) |

**ทำไมการให้เหตุผลแบบนี้สำคัญ** เพราะเซิร์ฟเวอร์ใน Cloud มักมีประสิทธิภาพไม่เท่ากัน (เช่น CPU Steal หรือสเปกต่างกัน) และงานแต่ละชิ้นใช้ทรัพยากรต่างกัน อย่าดูแค่ตัวเลข "จำนวน" ให้ดู "สัดส่วนภาระงานต่อขีดความสามารถ" (Capacity-to-Load Ratio)

---

## คำอธิบาย (Explain)

### Load Balancer คืออะไร

Load Balancer (LB) คืออุปกรณ์หรือซอฟต์แวร์ที่เป็น "ด่านหน้า" กระจาย Traffic ไปยังกลุ่มเซิร์ฟเวอร์ (Server Pool) เพื่อไม่ให้เครื่องใดรับภาระหนักเกินไป และให้ระบบทำงานต่อได้แม้บางเครื่องเสีย (High Availability)

### 1. อัลกอริทึมการกระจายโหลด (Load Balancing Algorithms)

แบ่งเป็น 2 ประเภท:

#### แบบคงที่ (Static Algorithms): ไม่ดูสถานะปัจจุบันของเซิร์ฟเวอร์

- **Round Robin:** วนคิวเรียงกันไป (A -> B -> C -> A...) เหมาะกับงานที่หนักเท่าๆ กัน
- **Weighted Round Robin:** เหมือน Round Robin แต่กำหนด "น้ำหนัก" ให้เครื่องที่แรงกว่ารับงานมากกว่า
- **IP Hash:** ใช้ IP ของ User หาค่า Hash เพื่อส่งไปเครื่องเดิม (ตราบใดที่ Pool ไม่เปลี่ยน และ User หลายคนหลัง NAT เดียวกันจะไปเครื่องเดียวกันหมด)

#### แบบแปรผัน (Dynamic Algorithms): ตัดสินใจจากข้อมูล Real-time

- **Least Connections:** ส่งไปเครื่องที่มีการเชื่อมต่อค้างน้อยที่สุด (เหมาะกับงานที่ใช้เวลาต่างกันมาก)
- **Least Response Time:** ส่งไปเครื่องที่ตอบเร็วที่สุดในขณะนั้น
- **Resource-based:** เช็ค CPU/RAM ของเซิร์ฟเวอร์ก่อนส่งงาน (LB ใช้ทรัพยากรสูงขึ้น)

### 2. การตรวจสอบสถานะ (Health Checks)

LB ที่ดีต้องรู้ว่าเครื่องไหนตายแล้ว โดยทำ Health Checks:
- **Active Health Check:** LB ส่งคำขอ (เช่น HTTP GET /health) ไปหาเซิร์ฟเวอร์เป็นระยะ
- **Passive Health Check:** LB สังเกตจาก Traffic จริง ถ้าเซิร์ฟเวอร์ตอบ Error 5xx ถี่ จะหยุดส่งงานให้ชั่วคราว

---

## ขยายความ (Extend)

### รูปแบบการติดตั้ง (Deployment Strategies)

| รูปแบบ | ตัวอย่าง | ข้อดี | Trade-off |
|---|---|---|---|
| **Software-based** | Nginx, HAProxy | ยืดหยุ่น ราคาถูก ลงใน Cloud ได้ง่าย | กินทรัพยากร CPU ของเครื่องที่รัน |
| **Hardware-based** | F5 Big-IP | ประสิทธิภาพสูงมาก (ASIC chips) | ราคาแพงมาก ปรับแต่งยาก |
| **Cloud-native** | AWS ALB/NLB | Scale อัตโนมัติ ดูแลง่าย (Managed) | ติด Vendor (Vendor Lock-in) |

### Sticky Sessions (Session Persistence)

บางครั้งต้องส่งผู้ใช้คนเดิมไปเครื่องเดิมเสมอ (เช่น เก็บตะกร้าสินค้าไว้ใน Memory ของเครื่องนั้น)
- **ข้อดี:** เขียนโปรแกรมง่าย
- **สิ่งที่ต้องแลก:** ถ้าเครื่องนั้นตาย ผู้ใช้จะหลุดทันที และเกิด "Load Imbalance" ได้ถ้า Power Users มากระจุกอยู่เครื่องเดียวกัน

### High Availability สำหรับ Load Balancer

ถ้า Load Balancer มีตัวเดียวแล้วมันพังล่ะ (Single Point of Failure - SPOF)
- **Active-Passive:** มี LB ตัวสำรองรออยู่ ถ้าตัวหลักพัง ตัวสำรองเข้าแทนทันที
- **Active-Active:** ใช้ LB หลายตัวทำงานพร้อมกัน กระจายโหลดด้วย DNS (Round Robin DNS)

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าออกแบบระบบ **Database Read Replicas** จะใช้อัลกอริทึมไหนระหว่าง Round Robin และ Least Connections เพราะอะไร
> 2. ความต่างสำคัญที่สุดระหว่าง **Health Check** และ **Circuit Breaker** คืออะไร (ใบ้: ใครเป็นคนตัดสินใจตัดการเชื่อมต่อ)
> 3. ทำไมระบบขนาดใหญ่มักไม่ใช้ Sticky Sessions

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Least Connections** มักดีกว่า เพราะ Query ใน Database หนักไม่เท่ากัน (เช่น SELECT 1 row vs SELECT 1 million rows)
2. **Health Check** ทำโดยตัวกลาง (LB) เพื่อ "คัดเซิร์ฟเวอร์ออก" ส่วน **Circuit Breaker** มักทำโดยฝั่ง Client/Service เพื่อ "หยุดเรียก" ป้องกัน Cascading Failure
3. เพราะทำให้ **Scale Up/Down** และ **Zero Downtime Deployment** ยากขึ้นมาก (ต้องรอ User ออกจากเครื่องก่อน) ระบบสมัยใหม่จึงนิยมเก็บ Session ไว้ที่ส่วนกลาง เช่น Redis

</details>

---

## สะท้อนคิด (Reflect)

> ลองดูระบบที่คุณพัฒนาอยู่ Load Balancer ใช้อัลกอริทึมอะไร เป็นค่า Default หรือเปล่า และเหมาะกับพฤติกรรมของ Request จริงไหม

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[Networking/01-load-balancing-l4-l7|Load Balancing (L4 vs L7)]]
- [[Distributed/04-spof|SPOF: จุดอ่อนที่ต้องกำจัด]]
- [[Distributed/01-self-recovery|Resilience & Self-Recovery]]
- [[Distributed/11-distributed-rate-limiting|Distributed Rate Limiting: การควบคุมปริมาณ Request]]
- [[../Postgres/06-connection-pooling-replicas|Connection Pooling & Replicas]]

> **อ้างอิง:**
> - [Nginx Docs: Load Balancing Algorithms](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/#algorithms)
> - [AWS Documentation: What is an Elastic Load Balancer?](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
> - [Google Cloud: Load Balancing Overview](https://cloud.google.com/load-balancing/docs/load-balancing-overview)
