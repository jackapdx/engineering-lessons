---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [networking, protocols, microservices, system-design]
---

# gRPC vs REST: เลือกภาษาที่ Microservices ใช้คุยกัน

---

## ปฐมนิเทศ (Orient)

ในยุค Microservices การที่ service คุยกันเอง (Internal Communication) เป็นเรื่องสำคัญ ถ้าคุณใช้ **REST (JSON)** คุยกันทุกที่เหมือนคุยกับ Browser คุณอาจจ่ายแพงเกินไปทั้งเรื่องความเร็วและทรัพยากรเครื่อง บทนี้แนะนำ **gRPC** ที่ถูกสร้างมาให้การคุยระหว่างเซิร์ฟเวอร์เร็วและเป็นระเบียบ

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ "Payment Gateway" ที่ Microservices ภายในคุยกันหนัก (High Volume)
> - **Order Service** ต้องเรียก **Payment Service** และ **Inventory Service** ทุก Request
> - ความเร็ว (Latency) สำคัญที่สุด และต้องการลดขนาดข้อมูลที่ส่ง (Payload) ให้น้อยที่สุด
>
> **คำถาม:** ระหว่าง **REST (JSON over HTTP/1.1)** กับ **gRPC (Protobuf over HTTP/2)** คุณจะเลือกอะไรสำหรับ Internal Communication นี้ และเพราะอะไร
>
> **หยุดคิดสักครู่** คำใบ้: JSON เป็นข้อความ (Text) ที่คนอ่านออก แต่เซิร์ฟเวอร์ต้องเสียเวลาถอดรหัส มีอะไรที่เบากว่าข้อความไหม

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "REST (JSON)" | [partial] **ใช้ได้ แต่ไม่ดีที่สุด** JSON มีขนาดใหญ่เพราะส่งชื่อ Field ไปด้วยทุกครั้ง (เช่น `"order_id": 123`) และการถอดรหัส Text ช้า |
| "gRPC (HTTP/2)" | [correct] **ถูก** gRPC ใช้ Binary Format (Protobuf) ที่โดยทั่วไปเล็กและเร็วกว่า JSON และใช้ HTTP/2 ที่ส่งข้อมูลหลายสายพร้อมกันได้ (Multiplexing) |
| "ใช้ GraphQL" | [incorrect] **ผิดจุดประสงค์** GraphQL เหมาะกับการคุยกับ Frontend (Client-Server) เพื่อลดการดึงข้อมูลเกินจำเป็น แต่ไม่นิยมใช้คุยกันเองภายใน Microservices |

**ทำไมหลายคนพลาด** เพราะเราคุ้นกับ REST จนลืมว่าคนอ่านออก (Human Readable) ไม่ได้แปลว่าเซิร์ฟเวอร์ประมวลผลเร็ว

---

### คำอธิบาย (Explain)

ความต่างระหว่าง gRPC กับ REST ไม่ได้อยู่ที่ความเร็วอย่างเดียว แต่คือการเปลี่ยนจากโมเดล "ข้อความ" (JSON) ไปเป็นโมเดล "สัญญา" (Protobuf) ที่เคร่งครัดและมีประสิทธิภาพสูง [source: Microsoft Documentation — gRPC services vs. HTTP APIs]

### 1. REST (Representational State Transfer)

- **Format:** ใช้ JSON (Text-based)
- **Protocol:** ส่วนใหญ่ใช้ HTTP/1.1
- **ข้อดี:** เข้าใจง่าย (คนอ่านออก), ทุกภาษารองรับ, Tooling เยอะมาก (Postman, Browser)
- **ข้อเสีย:** ข้อมูลใหญ่ (Payload overhead), Serialize/Deserialize ช้ากว่า, ไม่มีระบบบังคับ Schema (แก้ API แล้วเกิดบั๊กง่าย)

### 2. gRPC (Google Remote Procedure Call)

- **Format:** ใช้ **Protocol Buffers (Protobuf)** ซึ่งเป็น Binary
- **Protocol:** บังคับใช้ **HTTP/2** เท่านั้น
- **ข้อดี:** **ประสิทธิภาพดี (Performance)**, ข้อมูลเล็ก (Compact), มี **Strong Typing** (สร้างโค้ดอัตโนมัติจากไฟล์ `.proto`), รองรับ Streaming สองทาง
- **ข้อเสีย:** คนอ่านไม่ออก (ต้องมี Tool พิเศษ), ต้องใช้ HTTP/2 (Load Balancer เก่าอาจไม่รองรับ), ติดตั้งซับซ้อนกว่า REST

### ตารางเปรียบเทียบ

| คุณสมบัติ | REST | gRPC |
|:---|:---:|:---:|
| **รูปแบบข้อมูล** | JSON (Text) | Protobuf (Binary) |
| **ความเร็ว** | ปานกลาง | สูงกว่า (มักเห็นผลชัดเมื่อ Payload ใหญ่หรือ Request ถี่) |
| **Schema** | มักไม่มี (หรือใช้ OpenAPI/Swagger) | บังคับ (ไฟล์ .proto) |
| **การใช้งาน** | Client-Server (Web, Mobile) | **Internal Microservices** |

---

## ขยายความ (Extend)

### ทำไม Protobuf เร็วกว่า JSON

JSON ส่งชื่อ Field ไปทุกครั้ง

```json
{"user_id": 123,"name":"John"}
```

Protobuf ส่งแค่ตัวเลขลำดับ (Field Number) และข้อมูล

```text
1: 123, 2:"John"  (ในรูปแบบ Binary ที่คนอ่านไม่ออก)
```

*ผลลัพธ์:* ขนาดมักเล็กลงเมื่อเทียบกับ JSON (สัดส่วนที่ได้ขึ้นกับรูปแบบข้อมูล ควรวัดกับ Payload จริงของคุณ) และ CPU ถอดรหัสได้เร็วกว่าโดยทั่วไป [source: Microsoft Learn: Compare gRPC services with HTTP APIs]

### HTTP/2: ท่อส่งข้อมูลยุคใหม่

gRPC ได้ประโยชน์จาก HTTP/2
- **Multiplexing:** ส่งหลาย Request/Response ในสาย (TCP) เดียวพร้อมกัน ไม่ต้องรอคิวในระดับ HTTP (ระดับ TCP ยังมี Head-of-line blocking ได้ถ้าแพ็กเก็ตหาย)
- **Streaming:** แต่ละ RPC เป็น HTTP/2 Stream จึงทำ Streaming สองทางบนการเชื่อมต่อเดียวได้ (gRPC ไม่ใช้ Server Push ของ HTTP/2) [source: gRPC: gRPC over HTTP2]
- **Header Compression:** บีบอัดส่วนหัว (Header) ให้เล็กลง

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. ถ้าต้องทำ Public API ให้คนทั่วโลกมาเชื่อมต่อ ควรเลือกตัวไหน
2. Strong Typing ใน gRPC มีประโยชน์อย่างไรต่อทีม Developer
3. ทำไม gRPC ถึงไม่เหมาะกับการเรียกจาก Browser โดยตรง (Directly from JS)

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**REST** เพราะเข้าถึงง่ายที่สุดและนักพัฒนาทุกคนรู้จัก ไม่ต้องติดตั้งเครื่องมือพิเศษ

ช่วยให้ **ทั้งสองฝั่ง (Client/Server) เข้าใจตรงกันเสมอ** ผ่านไฟล์ `.proto` ถ้าแก้โครงสร้างข้อมูล คอมไพเลอร์จะแจ้งเตือนทันที (ป้องกัน Runtime Error)

เพราะ Browser ส่วนใหญ่ยังไม่รองรับฟีเจอร์บางอย่างของ HTTP/2 ที่ gRPC ต้องการ และการจัดการข้อมูล Binary ใน JS ทำได้ยากกว่า JSON

</details>

---

## สะท้อนคิด (Reflect)

ในระบบของคุณ มี Microservices ที่คุยกันเองด้วย JSON กี่จุด ถ้าเปลี่ยนเป็น gRPC จะประหยัดค่า Compute (CPU) และค่า Data Transfer (Network) ได้เท่าไหร่ การเลือก Protocol ที่ถูกคือการคุมต้นทุนและประสิทธิภาพของระบบ

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-tcp-vs-udp|TCP vs UDP: รากฐานของ HTTP/1 และ HTTP/2]]
- [[../Chat/00-overview|Real-time Communication ในระบบ Chat]]
- [System Design Primer: gRPC Section](https://github.com/donnemartin/system-design-primer#grpc)
