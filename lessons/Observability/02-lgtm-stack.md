---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [observability, grafana, prometheus, loki, tempo, lgtm]
---

# The LGTM Stack: มองระบบให้ทะลุด้วย Metrics, Logs และ Traces

---

## ปฐมนิเทศ (Orient)

ใน Distributed Systems เมื่อเกิดปัญหา เรามักถามตามลำดับว่า *"เกิดอะไรขึ้น?"* (Metrics), *"เกิดที่ไหน?"* (Traces) และ *"เกิดอะไรขึ้นอย่างละเอียด?"* (Logs) ถ้าเครื่องมือทั้ง 3 แยกกัน คุณจะเสียเวลา "กระโดดข้ามหน้าจอ" จนแก้ไม่ทัน บทนี้แนะนำ **LGTM Stack** ที่ทำให้ทั้ง 3 เสาหลักของ Observability ทำงานร่วมกันได้

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** ระบบ Checkout ของคุณมี Error พุ่งสูง (Spike) ใน Grafana
> - คุณเห็นกราฟสีแดงใน **Prometheus** (Metrics)
> - คุณอยากรู้ว่า Request ที่พัง "พ่น Error อะไรออกมา" และ "ติดที่เซอร์วิสไหน" (เช่น Payment หรือ Inventory)
>
> **คำถาม:** ถ้าต้องการไล่ Debug ให้เร็วที่สุด ควรใช้เครื่องมือไหนในกลุ่ม LGTM ต่อจาก Prometheus
> 1. ไปดู **Loki** (Logs) เพื่อหา Error Message
> 2. ไปดู **Tempo** (Traces) เพื่อดูเส้นทางการไหลของ Request
> 3. ดูอันไหนก่อนก็ได้ เพราะไม่เกี่ยวข้องกัน
>
> **หยุดคิดสักครู่** (คำใบ้: การรู้ว่า "พังเพราะอะไร" กับ "พังที่ไหนในเขาวงกต Microservices" อะไรควรมาก่อน)

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "ดู Logs (Loki) ก่อน" | [partial] **เกือบถูก** แต่ถ้ามี Microservices เป็นสิบตัว จะหา Log ของ Request นั้นยากมากถ้าไม่มี Trace ID นำทาง |
| "ดู Traces (Tempo) ก่อน" | [correct] **ถูก** Traces บอกทันทีว่า "Service A เรียก Service B แล้วพังที่นั่น" และกดดู Logs ที่จุดนั้นต่อได้เลย |
| "ดูอันไหนก็ได้" | [incorrect] **ผิด** การเชื่อมโยง (Correlation) ระหว่างเครื่องมือคือหัวใจของความเร็วในการแก้ปัญหา (MTTR) |

**ทำไมหลายคนพลาด** เพราะเราชินกับการขุด Log ด้วยมือ แต่ในยุค Microservices **Tracing** คือ "แผนที่" ที่พาเราไปหา Log ที่ถูกต้องในกองข้อมูล

---

## คำอธิบาย (Explain)

**LGTM Stack** คือ 4 เครื่องมือจาก Grafana Labs ที่ใช้ร่วมกัน

### 1. (L)oki: Logs (Like Prometheus, but for Logs)

- **Concept:** เก็บ Metadata (Labels) แทนการทำ Full-text index ของ Log ทุกบรรทัด
- **ข้อดี:** ประหยัดที่เก็บข้อมูล (Cost-efficient) และเร็วมากเมื่อค้นหาคู่กับ Metrics

### 2. (G)rafana: Visualization (The Single Pane of Glass)

- **Concept:** ตัวกลางที่ดึงข้อมูลจากทุกแหล่งมาแสดงในที่เดียว
- **หน้าที่:** สร้าง Dashboard และทำ **Data Correlation** (เช่น คลิกจุดบนกราฟ Metrics แล้วเด้งไปดู Traces ได้เลย)

### 3. (T)empo: Traces (Distributed Tracing)

- **Concept:** บันทึกเส้นทางของ 1 Request ตั้งแต่ต้นจนจบข้ามทุกเซอร์วิส
- **หน้าที่:** หาจุดที่ Latency สูง หรือจุดที่เกิด Error ในสายพาน Microservices

### 4. (M)imir / Prometheus: Metrics

- **Concept:** เก็บข้อมูลตัวเลขเชิงปริมาณ (เช่น CPU, Latency, Error Rate)
- **หน้าที่:** ตรวจจับอาการผิดปกติและส่ง Alert

---

## ขยายความ (Extend)

### Correlation is King

ต้องตั้งค่า **Correlation** ระหว่างเครื่องมือให้เชื่อมกัน

- **Exemplars:** เทคนิคที่แนบ "Trace ID" ไว้กับ Metric ที่แอปบันทึก (Prometheus เก็บ Exemplar ได้เมื่อเปิดใช้) ทำให้คลิกที่จุด Peak ของ Latency บนกราฟแล้วเปิดดู Trace นั้นได้ทันที
- **Derived Fields:** ตั้งค่าใน Loki ให้สกัด Trace ID ออกจาก Log และสร้างลิงก์ไปดูใน Tempo อัตโนมัติ

### 3 Pillars of Observability

| เสาหลัก | เครื่องมือ | ถามว่า... |
|:---|:---:|:---|
| **Metrics** | Prometheus | "ตอนนี้ระบบเราพังไหม? (Is it broken?)" |
| **Traces** | Tempo | "มันพังที่จุดไหนใน Microservices? (Where is it broken?)" |
| **Logs** | Loki | "มันพ่น Error อะไรออกมา? (What happened exactly?)" |

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. "Tracing" สำคัญอย่างไรในระบบ Microservices ที่เรียกต่อกันหลายทอด
> 2. ทำไม Loki ถึงถูกเรียกว่า "Prometheus for Logs"
> 3. ถ้าเห็น Latency สูงในกราฟ Metrics จะใช้เครื่องมือไหนหาว่า Service ไหนช้า

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. ช่วยให้เห็น **End-to-end Request Flow** และรู้ว่าคอขวดหรือ Error เกิดที่เซอร์วิสไหนกันแน่ (Visibility across boundaries)
2. เพราะใช้ **Label-based indexing** เหมือนกัน จึงใช้ Label ชุดเดิม (เช่น `app=payment`) ค้นได้ทั้ง Metrics และ Logs ใน Grafana
3. **Tempo (Traces)** เพื่อดูสัดส่วนเวลาที่ใช้ในแต่ละ "Span" (แต่ละขั้นตอนการเรียก)

</details>

---

## สะท้อนคิด (Reflect)

ทีมของคุณใช้เวลาเฉลี่ยเท่าไหร่ (MTTR) ในการหาต้นเหตุของบั๊กที่เกิดข้ามเซอร์วิส ถ้ายังต้องก๊อปปี้ ID จาก Log ไปค้นในเครื่องมืออื่นทีละอัน นั่นคือเวลาที่เสียไปเปล่า การรวม Stack เข้าด้วยกันไม่ใช่แค่เรื่องเทคโนโลยี แต่คือการซื้อเวลาคืนให้วิศวกร

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-monitoring-levels|Monitoring Levels: เลือกวัด Metrics ให้ถูกตัว]]
- [[../Networking/03-grpc-vs-rest|gRPC & Tracing: การส่ง Trace ID ผ่าน Header]]
- [Grafana Labs: The LGTM Stack Overview](https://grafana.com/oss/)
