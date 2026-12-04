---
verified: false
contentType: overview
level: senior
status: polished
tags: [testing, api-testing, service-virtualization, mountebank, load-testing, performance]
---

# Testing: ทดสอบก่อนที่ผู้ใช้จะทดสอบให้

> [!info] ปฐมนิเทศ
> "It works on my machine" เป็นประโยคที่อยู่เบื้องหลัง incident บน Production มาหลายครั้ง ปัญหามักไม่ใช่โค้ดเขียนไม่ดี แต่โค้ดไม่เคยเจอสภาพจริง เช่น API ที่ล่ม, Network Latency ที่แกว่ง หรือ Load ที่พุ่งมาโดยไม่ทันตั้งตัว ซีรีส์นี้สอนจำลองสภาพเหล่านี้ใน Test Environment ด้วย **Service Virtualization (Mountebank)** และ **Load Testing**
>
> แต่ละบทใช้เวลาประมาณ **5-10 นาที** ตามหลัก **Learning Loop**

## แผนผังการเรียนรู้ (Roadmap)

### Path A: API Testing & Service Virtualization → #1

[[01-api-testing-mountebank|API Testing with Mountebank]] จำลอง API ของ Third-Party และ Dependency เพื่อทดสอบระบบแบบแยกส่วน โดยไม่ต้องรอให้ Dependency พร้อม

### Path B: Load Testing → #2

[[02-load-testing|Load Testing]] ใส่ Traffic ให้ระบบเพื่อหาจุดที่พัง ก่อนที่ผู้ใช้จริงจะเจอ

```mermaid
graph TD
  T01[API Testing with Mountebank] -.-> D02[Distributed/02-dual-write]
  T01 -.-> N03[Networking/03-grpc-vs-rest]
  T02[Load Testing] --> T01
  T02 -.-> O01[Observability/01-monitoring-levels]
  T02 -.-> N01[Networking/01-load-balancing-l4-l7]
```

## รายชื่อบทเรียนทั้งหมด (Lesson List)

| # | บทเรียน | คำถามสัมภาษณ์ |
|---|---|---|
| 1 | [[01-api-testing-mountebank\|API Testing with Mountebank]] | "คุณจะทดสอบระบบที่ขึ้นกับ External API 3 ตัวที่ยังพัฒนาไม่เสร็จได้อย่างไร โดยไม่ใช้ if/else ในโค้ด" |
| 2 | [[02-load-testing\|Load Testing]] | "คุณรู้ได้อย่างไรว่าระบบจะรับผู้ใช้พร้อมกัน 10,000 คนได้ แล้วคอขวดแรกที่จะพังคืออะไร" |

> [!question] ลองทำก่อน
> คุณสร้างระบบชำระเงินที่ต้องเรียก API ของธนาคาร 3 แห่ง ทีมธนาคารบอกว่า "Sandbox จะพร้อมอีก 2 สัปดาห์" แต่ Product Manager ต้องการดู Demo วันศุกร์นี้
> 1. คุณจะจำลอง API ของธนาคารให้ Demo ทำงานได้อย่างไร
> 2. หลังจากเชื่อมของจริงแล้ว คุณจะรู้ได้อย่างไรว่าระบบรับโหลดช่วง Flash Sale ไหว
>
> หยุดคิดสัก 30 วินาที แล้วเริ่มบทที่ 1
