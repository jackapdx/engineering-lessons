---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, networking, api-gateway, microservices]
prerequisites: [networking/09-load-balancer, core/10-monolith-microservice-monorepo]
---

# API Gateway (Kong): ประตูหน้าของ Microservices

---

## ปฐมนิเทศ (Orient)

เมื่อย้ายจาก Monolith เป็น Microservices ปัญหาที่ตามมาทันทีคือ **งานส่วนกลางซ้ำซ้อน** เช่นทุกเซอร์วิสต้องทำ Auth, Rate Limiting และ Logging เอง

**API Gateway** (เช่น **Kong**) รวมงานส่วนกลาง (Cross-cutting Concerns) เหล่านี้ไว้ที่จุดเดียว ทีมเซอร์วิสจึงโฟกัสที่ Business Logic ได้เต็มที่ แต่การรวมทุกอย่างไว้ที่ประตูหน้าก็มีความเสี่ยงเรื่องคอขวด (Bottleneck) และความซับซ้อนในการจัดการ

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมี Microservices 20 ตัว และเลือกใช้ **Kong API Gateway** เป็นด่านหน้า
> - **โจทย์:** ต้องทำ **Rate Limiting** ไม่ให้ผู้ใช้คนเดียวส่ง Request ถี่จนระบบล่ม
> - **พฤติกรรมของ Kong:** Plugin `rate-limiting` เก็บ Counter ได้ 3 แบบ (`config.policy`): `local` (ในหน่วยความจำของ Kong Node นั้น), `cluster` (ใน Data Store ของ Kong เช่น Postgres) และ `redis` [source: Kong Docs: Rate Limiting plugin]
>
> **คำถาม:** ถ้า Kong รันอยู่ 5 Nodes (เพื่อ High Availability) และต้องการนับ Request ของผู้ใช้ให้แม่นที่สุด ควรเก็บ Counter ไว้ที่ไหน และ "สิ่งที่ต้องแลก (Trade-off)" ของตัวเลือกนั้นคืออะไร
>
> **หยุดตรงนี้ก่อน** อย่าเพิ่งตอบ Redis หรือ Cluster (Postgres) เพียงเพราะเป็น DB ลองนึกถึง Latency ที่เกิดในทุก Request

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "Local Memory" | [partial] **เร็วที่สุดแต่ไม่แม่น** แต่ละ Node นับแยกกัน ถ้า LB กระจายผู้ใช้ไปครบ 5 Nodes เขาอาจส่ง Request ได้มากกว่าที่กำหนดสูงสุดราว 5 เท่า (ลดได้ถ้าใช้ LB แบบ Consistent Hashing ให้ผู้ใช้คนเดิมไป Node เดิม) |
| "Cluster (Postgres)" | [incorrect] **ไม่เหมาะกับ Traffic สูง** แม่นยำได้ แต่ทุก Request ต้องอ่านและเขียน Data Store ของ Kong ทำให้ Gateway ช้าลงมากที่สุดใน 3 แบบ และเพิ่มภาระให้ DB (Kong Docs ว่าเริ่มด้วย `cluster` ได้ แล้วย้ายไป `redis` เมื่อประสิทธิภาพตก) |
| "Redis" | [correct] **ถูก** Redis ให้ความสมดุลระหว่างความเร็ว (In-memory) และสถานะส่วนกลาง (Global State) ทุก Kong Node นับร่วมกัน โดยแลกกับ Network Latency เล็กน้อยและต้องดูแล Redis เพิ่มอีกระบบ ความแม่นยำเต็มที่ต้องตั้ง `sync_rate` เป็น `0` (Sync ทุก Request) |

**ทำไมการให้เหตุผลแบบนี้สำคัญ** เพราะ API Gateway คือจุดที่ทุก Request ต้องผ่าน (The Critical Path) การเลือกที่เก็บสถานะ (State Storage) จึงกระทบ Performance ของทั้งระบบโดยตรง

---

## คำอธิบาย (Explain)

### 1. API Gateway คืออะไร

API Gateway ทำหน้าที่เป็น Reverse Proxy อยู่หน้าสุดของระบบ และจัดการเรื่อง:
- **Authentication/Authorization:** เช็คว่าใครเรียก และมีสิทธิ์ไหม
- **Rate Limiting:** จำกัดจำนวนการเรียกใช้งาน
- **Request/Response Transformation:** แก้ไข Header หรือแปลง JSON
- **Service Discovery:** รู้ว่าต้องส่ง Request ต่อไปเซอร์วิสไหน (IP/Port อะไร)

### 2. ทำไมต้อง Kong

Kong เป็น API Gateway ที่ได้รับความนิยมสูงตัวหนึ่ง เพราะสร้างบน **Nginx** และ **OpenResty** (Lua) จึงเร็วและขยายความสามารถด้วย Plugins ได้
- **DB-less Mode (Declarative Config):** เก็บการตั้งค่าในไฟล์ YAML (เหมาะกับ GitOps/K8s)
- **DB Mode:** เก็บการตั้งค่าใน Postgres (Kong รุ่นเก่ารองรับ Cassandra ด้วย แต่เอาออกตั้งแต่ Kong Gateway 3.0) เหมาะกับการเปลี่ยน Config ผ่าน Admin API แบบ Real-time

### 3. ตารางเปรียบเทียบกลยุทธ์ Rate Limiting ใน Gateway

| Strategy | Accuracy | Performance | Operational Cost |
|---|---|---|---|
| **Local** | ต่ำ (นับแยก Node) | สูงที่สุด (No Network) | ต่ำ |
| **Redis** | สูง (Shared State ถ้า `sync_rate = 0`) | สูง (In-memory) | ปานกลาง (ต้องรัน Redis) |
| **Cluster (Postgres)** | สูง (Shared State ถ้า `sync_rate = 0`) | ต่ำที่สุด (อ่านและเขียน DB ทุก Request) | ปานกลาง (ไม่ต้องมี Redis แต่ใช้ไม่ได้ใน Hybrid Mode) |

---

## ขยายความ (Extend)

### Gateway vs. Sidecar (Service Mesh)

ในระบบขนาดใหญ่มาก Gateway ตัวเดียวอาจไม่พอ (Gateway becomes a Bottleneck)
- **API Gateway (North-South):** จัดการ Traffic จากภายนอกเข้าระบบ เน้นความปลอดภัยและการจัดการลูกค้า
- **Service Mesh (East-West):** ใช้ Sidecar (เช่น Envoy) ติดกับทุกเซอร์วิส เพื่อจัดการการคุยกันภายในระบบ (เช่น mTLS, Retries, Circuit Breaking)

### ความเสี่ยง: The Fat Gateway Anti-pattern

อย่าใส่ Business Logic ลงใน Gateway (เช่น Join ข้อมูลจาก 2 เซอร์วิสใน Gateway)
- **ผลเสีย:** Gateway ซับซ้อน ทดสอบยาก และถ้าพัง ทุกเซอร์วิสพังตามกัน
- **ทางแก้:** ให้ Gateway เป็น "ท่อที่ฉลาด" เท่านั้น ถ้าต้องมี Logic ซับซ้อน ให้สร้าง **BFF (Backend For Frontend)** คั่นกลางแทน

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ถ้าใช้ Kong ในโหมด DB-less จะเปลี่ยนการตั้งค่า Rate Limiting โดยไม่ต้องรีสตาร์ทเครื่องได้อย่างไร
> 2. ทำไมการทำ SSL Termination ที่ API Gateway ถึงช่วยลดภาระของ Microservices
> 3. ในระบบที่เน้น Low Latency สุดๆ (เช่น High-frequency Trading) ควรใช้ API Gateway หรือไม่

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. ส่งสัญญาณผ่าน **Admin API** หรือทำ **Config Reload** (ใน K8s ทำผ่าน Ingress Controller อัตโนมัติ)
2. เพราะ Gateway ถอดรหัส HTTPS ให้เสร็จ แล้วส่งต่อให้เซอร์วิสด้านหลังเป็น HTTP ธรรมดา (ใน Network ปิดที่ปลอดภัย) เซอร์วิสจึงไม่ต้องเสีย CPU ทำ Cryptography เอง
3. **ไม่ควร** ทุก Layer ที่เพิ่มเข้ามาเพิ่ม Latency เสมอ ในระบบที่ต้องการความเร็วระดับ Microseconds ควรให้ Client คุยกับ Server โดยตรง หรือใช้ L4 Load Balancer ที่บางที่สุดเท่าที่เป็นไปได้

</details>

---

## สะท้อนคิด (Reflect)

> งานส่วนกลางในระบบของคุณกระจายอยู่ตามเซอร์วิสมากเกินไปหรือเปล่า การนำ API Gateway มาใช้จะลดความซ้ำซ้อนนั้นได้ หรือจะกลายเป็นจุดที่อาจพัง (SPOF) เพิ่มอีกหนึ่งจุด

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[09-load-balancer|Load Balancer: L4 vs L7]]
- [[Distributed/04-spof|SPOF: เมื่อ Gateway กลายเป็นจุดตาย]]
- [[Distributed/11-distributed-rate-limiting|Distributed Rate Limiting: การควบคุมปริมาณ Request]]
- [[../Core/10-monolith-microservice-monorepo|Monolith vs Microservices]]
- [[../Core/01-trade-off-articulation|Trade-off Articulation: การให้เหตุผลเชิงสถาปัตยกรรม]]

> **อ้างอิง:**
> - [Kong Documentation: What is an API Gateway?](https://docs.konghq.com/gateway/latest/introduction/)
> - [Nginx Blog: API Gateway vs Service Mesh](https://www.nginx.com/blog/what-is-an-api-gateway/)
> - [Microservices.io: API Gateway Pattern](https://microservices.io/patterns/apigateway.html)
