---
verified: false
contentType: overview
level: senior
status: polished
tags: [chat-exp, system-design, messaging, pubsub]
---

# Messaging & Event Streaming: การสื่อสารข้าม service

> [!info] ปฐมนิเทศ
> เมื่อ Microservices ต้องคุยกันโดยไม่รอคำตอบ (Asynchronous) หรือต้องกระจายข้อมูลไปหลาย service พร้อมกัน (Fan-out) "Message Broker" คือเครื่องมือหลักของงานนี้
>
> ซีรีส์นี้ลงรายละเอียดของ **Google Cloud Pub/Sub** ซึ่งใช้ได้ทั่วโลกแต่มีข้อจำกัดที่ต้องรู้ แล้วเทียบกับทางเลือกอื่นอย่าง Kafka หรือ RabbitMQ
>
> Each lesson takes **5-10 minutes** based on the **Learning Loop** principle.

## แผนผังการเรียนรู้ (Roadmap)

### Path A: Managed Cloud Messaging → #1

[[01-google-pubsub|Google Cloud Pub/Sub]]: Serverless Messaging และขีดจำกัดที่ต้องระวัง

### Path B: Streaming vs. Queuing → #2

[[02-streaming-vs-queuing|Streaming vs. Queuing]]: เปรียบเทียบ Log-based Streaming (Kafka) กับ Smart Brokers (RabbitMQ)

### Path C: Event-Driven Design → #3

[[03-event-bus|Event Bus]]: ลดความผูกมัด (Decoupling) เพื่อเพิ่มความทนทานและความเร็ว

## รายชื่อบทเรียนทั้งหมด (Lesson List)

| # | บทเรียน | คำถามสัมภาษณ์ |
|---|---|---|
| 1 | [[01-google-pubsub\|Google Pub/Sub]] | "ทำไมถึงไม่ควรใช้ Pub/Sub ทำ Event Replay และวิธีจัดการกับ Duplicates" |
| 2 | [[02-streaming-vs-queuing\|Streaming vs. Queuing]] | "เมื่อไหร่ควรใช้ RabbitMQ แทน Kafka และ Trade-off ของ Log-based Architecture" |
| 3 | [[03-event-bus\|Event Bus]] | "เมื่อไหร่ควรเปลี่ยนจาก Synchronous API มาใช้ Event Bus และจะรับมือกับ Eventual Consistency อย่างไร" |

> [!question] ลองทำก่อน
> สมมติคุณต้องเลือก Message Broker สำหรับ **"ระบบแจ้งเตือนราคาหุ้นที่ต้องการความเร็วระดับ < 5ms"**
> 1. Google Pub/Sub (Serverless) เป็นตัวเลือกที่ดีที่สุดหรือไม่
> 2. "Message Queue" (เหมือน pg-boss) ต่างจาก "Pub/Sub" (เหมือน GCP Pub/Sub) อย่างไร
>
> หยุดคิดสัก 30 วินาที แล้วเริ่มบทที่ 1
