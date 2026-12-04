---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [networking, protocols, system-design]
---

# TCP vs UDP: ความถูกต้อง vs ความเร็ว

---

## ปฐมนิเทศ (Orient)

*"เพื่อนพูด 10 ประโยคแล้วหายไป 1 ประโยค รับได้ไหม แล้วถ้าเงินในบัญชีหายไป 1 บาทล่ะ"* การเลือกโปรโตคอลคือการเลือกระหว่าง **ความแม่นยำ (Accuracy)** กับ **ความเร็ว (Real-time)** เลือกผิดแล้วแอปอาจช้าจนคนเลิกใช้ หรือข้อมูลผิดจนเกิดความเสียหายร้ายแรง บทนี้สอนวิธีเลือกระหว่าง TCP กับ UDP

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบแอป **Video Conference** (เหมือน Zoom) สำหรับผู้ใช้นับล้าน
>
> **โจทย์:** ส่วนที่ส่งสัญญาณภาพและเสียง (Video/Audio Stream) ต้องเลือกโปรโตคอลหลัก
>
> **คำถาม:** ระหว่าง **TCP** กับ **UDP** คุณจะเลือกอะไร และถ้าอินเทอร์เน็ตกระตุก (Network Jitter) โปรโตคอลที่เลือกจะจัดการอย่างไร
>
> **หยุดคิดสักครู่** คำใบ้: ตอนคุยวิดีโอคอลแล้วเสียงกระตุกหรือข้ามไปเลย กับตอนที่ค้างรอโหลดใหม่ อันไหนน่ารำคาญกว่ากัน

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "TCP (Reliable)" | [partial] **เกือบใช่** TCP จะส่งข้อมูลที่หายไปใหม่ (Retransmission) ทำให้ภาพค้างและ Latency สะสมจนคุยกันไม่รู้เรื่อง |
| "UDP (Low Latency)" | [correct] **ถูก** สำหรับ Video Stream ยอมให้บางเฟรมหายได้ แต่ต้องการความเร็วสูงสุด ข้อมูลใหม่สำคัญกว่าข้อมูลเก่าที่หายไป |
| "HTTP (Rest API)" | [incorrect] **ผิดทาง** HTTP ส่วนใหญ่รันบน TCP และมี Overhead สูงเกินไปสำหรับงาน Real-time streaming |

**ทำไมหลายคนพลาด** เพราะเราถูกสอนมาว่าข้อมูลห้ามหาย แต่ในงาน Real-time ข้อมูลที่มาช้าเกินไปมีค่าเท่ากับข้อมูลที่หายไป หรือแย่กว่านั้น

---

### คำอธิบาย (Explain)

การเลือกระหว่าง TCP กับ UDP คือการเลือกจุดสมดุลระหว่างความถูกต้อง (Integrity) กับความเร็ว (Throughput) ตามความสำคัญของข้อมูล [source: Cloudflare Learning Center — TCP vs. UDP]

### 1. TCP (Transmission Control Protocol)

เหมือนส่ง **จดหมายลงทะเบียน**
- **3-Way Handshake:** ต้องทักทายและยืนยันกันก่อนส่งข้อมูล (SYN, SYN-ACK, ACK)
- **Reliable:** ถ้าข้อมูลหาย จะส่งใหม่จนกว่าจะได้รับ (Retransmission)
- **Ordered:** ข้อมูลถึงผู้รับตามลำดับที่ส่งเสมอ
- **Flow Control:** ปรับความเร็วส่งตามที่ผู้รับรับไหว

### 2. UDP (User Datagram Protocol)

เหมือนส่ง **จดหมายธรรมดา**
- **Connectionless:** ส่งไปเลยไม่ต้องรอตอบรับ (Fire and Forget)
- **Unreliable:** ข้อมูลหายแล้วหายเลย ไม่มีการส่งใหม่
- **No Ordering:** ข้อมูลอาจถึงสลับลำดับกันได้
- **Lightweight:** Header เล็ก (8 ไบต์) และไม่มีการตั้ง Connection, Retransmission หรือ Congestion Control จึงมี Overhead น้อยกว่า TCP แต่ความน่าเชื่อถือ ถ้าต้องการ แอปต้องทำเอง

### ตารางเปรียบเทียบ

| คุณสมบัติ | TCP | UDP |
|:---|:---:|:---:|
| **ความน่าเชื่อถือ** | สูง (ห้ามหาย) | ต่ำ (หายได้) |
| **ความเร็ว / Latency** | ต่ำ (ช้ากว่า) | สูง (เร็วกว่า) |
| **การจัดลำดับ** | มี (Sequence Number) | ไม่มี |
| **เหมาะสำหรับ** | Web, Email, File Transfer, Database | Streaming, Gaming, VoIP, DNS |

---

## ขยายความ (Extend)

### เมื่อไหร่ควรใช้ UDP + Custom Reliability

บางครั้งต้องการความเร็วของ UDP แต่ข้อมูลสำคัญบางอย่างต้องไม่หาย (เช่น คำสั่งยิงในเกมออนไลน์)
- **QUIC (HTTP/3):** โปรโตคอลที่ Google เริ่มพัฒนา ปัจจุบันเป็นมาตรฐาน IETF (RFC 9000) รันบน UDP แต่สร้างระบบ Reliability, Congestion Control และ TLS 1.3 ไว้ในตัว ลด Latency ตอนเริ่มเชื่อมต่อและไม่ติด Head-of-line blocking ข้าม Stream [source: IETF: RFC 9000 QUIC]
- **WebRTC:** ส่งภาพ/เสียงผ่าน SRTP บน UDP (และ Data Channel ผ่าน SCTP บน DTLS) ส่วน Signaling อยู่นอกสเปกของ WebRTC ส่วนใหญ่ใช้ WebSocket หรือ HTTP (บน TCP) และถ้า UDP ถูกบล็อกก็ Fallback ไปใช้ TURN บน TCP ได้

### รับมือ Network Jitter ใน UDP

แอปวิดีโอคอลใช้ **Jitter Buffer**
- เก็บข้อมูลที่มาถึง (ซึ่งอาจสลับลำดับกัน) ไว้ใน Buffer สั้น ๆ (เช่น 50ms)
- จัดลำดับใหม่ให้ถูกต้องก่อนแสดงผล
- ถ้าข้อมูลมาช้าเกินไป (เกิน 50ms) ให้ทิ้งไปเลย (Drop) เพื่อรักษาความเป็น Real-time

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. ถ้าจะส่งไฟล์ ZIP ขนาด 1GB ควรใช้โปรโตคอลไหน เพราะอะไร
2. ทำไมเกมออนไลน์แนว FPS ถึงเลือกใช้ UDP แม้กระสุนหาย (Ghost shots) ได้
3. 3-Way Handshake เป็นขั้นตอนของโปรโตคอลใด

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**TCP** เพราะไฟล์ ZIP ถ้าข้อมูลหายแม้แต่ Bit เดียว ไฟล์จะเสียและแตกไฟล์ไม่ได้

**UDP** เพราะ Latency สำคัญที่สุด ถ้าใช้ TCP แล้วเน็ตกระตุก ตัวละครในเกมจะค้าง (Lag) และวาร์ปไปมา ซึ่งเสียประสบการณ์การเล่นมากกว่า

**TCP** (ใช้เพื่อให้มั่นใจว่าทั้งสองฝั่งพร้อมสื่อสารกัน)

</details>

---

## สะท้อนคิด (Reflect)

ในระบบที่คุณออกแบบ มีจุดไหนที่ใช้ TCP เพียงเพราะคุ้นเคย ทั้งที่ข้อมูลหายได้และต้องการความเร็วมากกว่า (เช่น Log Telemetry หรือ Metrics) การเข้าใจคุณสมบัติของ Layer 4 คือก้าวแรกของการออกแบบเครือข่ายที่ดี

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[01-load-balancing-l4-l7|Load Balancing ในระดับ L4 (TCP/UDP)]]
- [[03-grpc-vs-rest|gRPC (HTTP/2) vs REST: การเลือกโปรโตคอลในระดับ Application]]
- [System Design Primer: Communication Protocols](https://github.com/donnemartin/system-design-primer#communication)
