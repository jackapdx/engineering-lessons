---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [observability, sre, monitoring, metrics]
---

# Levels of Monitoring: วัดอะไรให้รู้จริง (Golden Signals, RED, USE)

---

## ปฐมนิเทศ (Orient)

*"มี Dashboard เป็นร้อยอัน แต่พอระบบล่มกลับหาต้นเหตุไม่เจอ"* นี่คือปัญหา Metric Bloat คือวัดทุกอย่างแต่ไม่รู้อะไรเลย Senior จะไม่เสียเวลาสร้างกราฟที่ไม่บอกสุขภาพของระบบ บทนี้สอน 3 กรอบแนวคิด (Frameworks) ที่ช่วยเลือกวัดสิ่งที่สำคัญจริง

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณเป็น SRE ที่ดูแลระบบ **Microservices** ขนาดใหญ่
> - ผู้ใช้เริ่มบ่นว่า "แอปช้า" (Slowness)
> - Dashboard แสดง CPU Usage ของเซิร์ฟเวอร์ทุกตัวอยู่ที่ 20% (ต่ำมาก)
> - แต่ Error Rate ค่อย ๆ สูงขึ้น
>
> **คำถาม:** ถ้าต้องเลือก Metrics 3 ตัวเพื่อหาคอขวดจริง คุณจะเลือกอะไร
> 1. CPU, RAM, Disk Space
> 2. Requests per second, Error Rate, Average Latency
> 3. Database Connection Count, Thread Pool Queue, Disk I/O Wait
>
> **หยุดตรงนี้ก่อน** (คำใบ้: ระบบช้าทั้งที่ CPU ว่าง แปลว่ามันกำลัง "รอ" อะไรบางอย่างหรือเปล่า)

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "CPU, RAM, Disk" | [incorrect] **ติดกับดัก** นี่คือการวัด Resource ซึ่งบอกแค่ว่าเครื่องยังไม่ตาย ไม่ได้บอกว่า "ผู้ใช้เจออะไร" (User Experience) |
| "Req/s, Error, Latency" | [partial] **เกือบถูก** (RED Method) บอกอาการของเซอร์วิสได้ดี แต่ในเคสนี้ยังไม่บอกว่า "ทำไมถึงช้า" |
| "Connections, Queue, Wait" | [correct] **ถูก** (Saturation) คุณมองหาสิ่งที่ "เต็ม" หรือเป็น "คอขวด" ที่ซ่อนอยู่ แม้ CPU จะว่าง |

**ทำไมหลายคนพลาด** เพราะเรามักยึดกับ Resource Metrics (CPU/RAM) และลืมมอง **Saturation** (ทรัพยากรที่เต็มโดยไม่เห็นชัด เช่น Thread Pool หรือ Database Connections)

---

## คำอธิบาย (Explain)

ในงาน SRE มี 3 แนวทางหลักในการเลือก Metrics

### 1. The Four Golden Signals (โดย Google)

ชุดตัวชี้วัดหลัก 4 ตัวสำหรับระบบที่ผู้ใช้ใช้งาน (User-facing) ใน Google SRE Book แนะนำให้วัดครบทั้ง 4 ตัวแล้วตั้ง Alert จากอาการที่ผู้ใช้เจอ [source: Google SRE Book: Monitoring Distributed Systems]

- **Latency:** เวลาที่ใช้ตอบ Request (ต้องแยก Request ที่สำเร็จกับที่ Error เพราะ Error ที่ตอบเร็วทำให้ค่าเฉลี่ยหลอกตา)
- **Traffic:** ปริมาณความต้องการที่เข้าระบบ (เช่น HTTP Requests/s)
- **Errors:** อัตรา Request ที่ล้มเหลว ทั้งแบบชัดเจน (เช่น HTTP 500) และแบบแฝง (เช่น 200 แต่เนื้อหาผิด)
- **Saturation:** ระบบ "เต็ม" แค่ไหน โดยดูทรัพยากรที่ตึงที่สุด (เช่น Queue ที่รอประมวลผล) ระบบมักช้าลงก่อนจะแตะ 100%

### 2. The RED Method (สำหรับ Services)

วัดสุขภาพของ Service แบบ Request-driven Tom Wilkie สรุปมาจาก Golden Signals โดยตัด Saturation ออก [source: Grafana Labs: The RED Method]

- **(R)ate:** จำนวน Request ต่อวินาที
- **(E)rrors:** จำนวน Request ที่พัง
- **(D)uration:** เวลาที่ใช้ (Latency)

### 3. The USE Method (สำหรับ Resources/Hardware)

วิเคราะห์คอขวดของ **ทุกทรัพยากร** (CPU, Disk, Network, Connection Pool) โดย Brendan Gregg เสนอให้ตรวจ U, S, E ของแต่ละทรัพยากรก่อน [source: Brendan Gregg: The USE Method]

- **(U)tilization:** เวลาเฉลี่ยที่ทรัพยากรไม่ว่าง หรือสัดส่วนความจุที่ถูกใช้ (เช่น CPU 80%)
- **(S)aturation:** ทรัพยากรมีงานค้างที่ยังรับไม่ไหวจนต้อง "รอคิว" ไหม (เช่น ความยาวคิว Disk I/O)
- **(E)rrors:** ทรัพยากรนั้นพ่น Error ออกมาไหม

---

## ขยายความ (Extend)

### การวัด Saturation ที่มองไม่เห็น

Saturation คือส่วนที่คนมักมองข้าม

- **Database Connections:** ถ้า App เชื่อมต่อ DB ได้สูงสุด 100 แล้วตอนนี้ใช้ไป 99 นี่คือ Saturation แม้ CPU ของ DB จะอยู่ที่ 10%
- **Thread Pool:** ถ้าแอปมี 10 Thread และทุกตัวกำลังทำงาน งานที่ 11 ต้องรอคิว นี่คือสาเหตุของ "แอปช้าทั้งที่ CPU ว่าง"

### สรุปการเลือกใช้

| สถานการณ์ | Framework ที่ควรใช้ |
|:---|:---|
| **Dashboard และ Alert ของระบบที่ผู้ใช้เจอ (User-facing)** | Golden Signals |
| **ติดตามสุขภาพของแต่ละ Microservice แบบ Request-driven** | RED Method |
| **Debug เมื่อระบบพัง (หาคอขวดของทรัพยากร)** | USE Method |

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. "P99 Latency" คืออะไร และทำไมสำคัญกว่า "Average Latency"
> 2. ถ้า Disk Utilization อยู่ที่ 50% แต่ Disk Saturation (Wait Time) สูงมาก ระบบจะช้าไหม
> 3. RED Method ย่อมาจากอะไรบ้าง

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **P99 Latency** คือเวลาที่ครอบคลุมผู้ใช้ 99% (มีแค่ 1% ที่ช้ากว่านี้) สำคัญเพราะค่าเฉลี่ย (Average) มักหลอกตา และซ่อนผู้ใช้ส่วนน้อยที่เจอความช้ามากไว้
2. **ช้าแน่นอน** เพราะ Saturation บอกว่างานกำลัง "รอคิว" แม้ทรัพยากรจะยังไม่เต็ม 100%
3. **(R)ate, (E)rrors, (D)uration**

</details>

---

## สะท้อนคิด (Reflect)

ในระบบที่คุณดูแลอยู่ มี Alert เรื่อง **Saturation** ไหม หรือคุณรู้ว่าระบบเต็มก็ต่อเมื่อ CPU แตะ 100% ไปแล้ว การวัด Saturation คือการรู้ล่วงหน้าว่าปัญหากำลังจะมา ก่อนที่มันจะมาถึงจริง

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-lgtm-stack|The LGTM Stack: เครื่องมือสำหรับเก็บ Metrics เหล่านี้]]
- [[../Distributed/01-self-recovery|Self-Recovery: การแก้ปัญหาอัตโนมัติจาก Metrics]]
- [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
