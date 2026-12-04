---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [nosql, consistency, cap-theorem, system-design, databases]
---

# Eventual Consistency: เมื่อความเร็วแลกมาด้วยความไม่แน่นอน

---

## ปฐมนิเทศ (Orient)

*"ถ้าเพื่อนกด Like โพสต์คุณแล้วคุณยังไม่เห็นทันที โอเคไหม"* ใน Distributed Systems ขนาดใหญ่ การรอให้ข้อมูลตรงกันเป๊ะในทุกเซิร์ฟเวอร์ทั่วโลกเป็นไปไม่ได้ทางกายภาพ NoSQL ส่วนใหญ่จึงเลือกใช้ **Eventual Consistency** บทนี้ดูว่าความไม่แน่นอนนี้มาจากไหน และรับมืออย่างไรไม่ให้ผู้ใช้เจอปัญหา

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบแอป Social Media ที่ใช้ **Cassandra** แบบกระจาย 3 Regions (Asia, Europe, US)
> - User A ในไทยโพสต์ข้อความ "สวัสดี"
> - ระบบตอบ User A ทันทีว่า "สำเร็จ"
> - User B ในอเมริการีเฟรชหน้าจอในวินาทีถัดมา แต่ **ยังไม่เห็น** ข้อความของ User A
>
> **คำถาม:** ในเชิงสถาปัตยกรรม นี่เป็นบั๊กไหม และคุณจะอธิบายให้ทีมฟังด้วยหลักของ **CAP Theorem** อย่างไร
>
> **หยุดตรงนี้ก่อน** คำใบ้: ลองนึกถึงความเร็วแสงและการส่งข้อมูลข้ามทวีป

---

## ผลตอบรับ (Feedback)

| หากคุณตอบว่า... | การวิเคราะห์ |
|:---|:---|
| "เป็นบั๊ก ต้องแก้ให้เห็นทันที" | [incorrect] **ทำไม่ได้** (หรือต้องแลกด้วย Latency สูงมาก) ถ้าบังคับให้ทุกเครื่องทั่วโลกรู้พร้อมกัน ระบบจะช้าจนไม่มีใครใช้ |
| "เป็นเรื่องปกติของ NoSQL" | [partial] **ถูกครึ่งเดียว** ต้องอธิบายได้ว่านี่คือการเลือก **Availability** เหนือ **Consistency** ในช่วงที่เกิด Network Partition |
| "คือ AP ใน CAP Theorem" | [correct] **ถูก** ระบบเลือก "พร้อมตอบสนอง" (Available) แม้ข้อมูลยังไม่ซิงค์กันสมบูรณ์ (Eventually Consistent) |

**ทำไมหลายคนพลาด** เพราะเราติดนิสัยจาก SQL ที่ข้อมูลต้อง "ตรงกันเสมอ" (Strong Consistency) ในระดับ Global ผู้ใช้ต้องการความเร็ว (Latency) มากกว่าความเป๊ะของข้อมูลที่ไม่สำคัญ

---

## คำอธิบาย (Explain)

### 1. CAP Theorem

CAP Theorem บอกว่าเมื่อเกิด **Network Partition** ระบบกระจายตัวรับประกันได้อย่างมากแค่ C หรือ A อย่างใดอย่างหนึ่ง ไม่ใช่ "เลือก 2 จาก 3" แบบอิสระ เพราะ Partition เกิดขึ้นเองได้เสมอ [source: Gilbert and Lynch: Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services]
- **(C)onsistency:** อ่านได้ค่าที่เขียนล่าสุดเสมอ เหมือนมีสำเนาข้อมูลชุดเดียว (Linearizability)
- **(A)vailability:** ทุก Request ที่ถึงโหนดที่ยังทำงานอยู่ต้องได้ Response (แม้ข้อมูลจะเก่า)
- **(P)artition Tolerance:** ระบบต้องทำงานต่อได้แม้ข้อความระหว่างโหนดหายหรือเครือข่ายแยกเป็นฝั่ง

**กฎสำคัญ:** (P) ไม่ใช่ตัวเลือก เพราะเครือข่ายหลุดได้เสมอ ทางเลือกจริงคือ **ตอนเกิด Partition** จะเลือก **CP** (ปฏิเสธหรือรอ Request ที่อาจให้ข้อมูลไม่ตรง ระบบจึงช้าหรือบางส่วนใช้ไม่ได้) หรือ **AP** (ตอบต่อได้ แต่ข้อมูลอาจไม่ตรงกันชั่วคราว) ตอนไม่มี Partition ระบบเลือกได้ทั้ง C และ A ในระดับสูง [source: Eric Brewer: CAP Twelve Years Later: How the Rules Have Changed]

### 2. PACELC

PACELC บอกว่าแม้ในสภาวะปกติ (ไม่มี Partition) เรายังต้องเลือก
- **Latency (L):** ตอบเร็วที่สุด (แต่ข้อมูลอาจเก่า)
- **Consistency (C):** ตอบข้อมูลล่าสุด (แต่ต้องรอซิงค์)

### 3. Eventual Consistency คืออะไร

คือการรับประกันว่า "ถ้าไม่มีการเขียนข้อมูลใหม่เข้ามา ในที่สุด (Eventually) ข้อมูลทุกเครื่องจะตรงกันเอง"

---

## ขยายความ (Extend)

### ออกแบบ App ให้รับมือ Eventual Consistency

**Read-Your-Own-Writes**
- ทำให้ User A เห็นโพสต์ตัวเองทันที (อาจดึงจาก Local Cache หรือใช้ Sticky Session ไปหา Node เดิม)
- แม้ User คนอื่นจะยังไม่เห็น แต่ User A จะรู้สึกว่าระบบทำงานสำเร็จ

**[[../Distributed/05-idempotency|Idempotency]] & Versioning**
- การส่งข้อมูลข้ามเครื่องอาจมาสลับลำดับกัน (Out of order)
- ใช้ **Timestamp** หรือ **Vector Clocks** ตัดสินว่าข้อมูลชิ้นไหนใหม่กว่าและควรเก็บไว้

**Conflict Resolution (LWW)**
- **Last Write Wins:** วิธีที่ง่ายที่สุด ใครเขียนทีหลังคนนั้นชนะ (แต่ต้องระวัง Clock Skew ของเซิร์ฟเวอร์แต่ละเครื่อง)

---

## จุดตรวจสอบ (Checkpoint)

**Quick Check:**
1. ใน CAP Theorem ทำไมเลือก "CA" (Consistency + Availability) ไม่ได้ในระบบ Cloud
2. Quorum Read/Write (R+W > N) ช่วยแก้ปัญหาอะไรใน NoSQL
3. ยกตัวอย่างระบบที่ไม่ควรใช้ Eventual Consistency

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

เพราะในโลกจริง **เครือข่ายหลุด (Network Partition) เกิดขึ้นได้เสมอ** ตอนที่หลุดระบบต้องเลือกเสียอย่างใดอย่างหนึ่งระหว่าง C หรือ A จึงรับประกันทั้งคู่พร้อมกันไม่ได้ "CA" ที่ไม่ต้องรับมือ Partition มีความหมายได้เฉพาะระบบที่ไม่กระจาย (เช่น โหนดเดียว)

ช่วยให้อ่านได้ **ข้อมูลที่ใหม่ล่าสุดโดยมีโอกาสสูง** โดยบังคับให้อ่านและเขียนจากโหนดมากพอจนชุดที่อ่านกับชุดที่เขียนทับซ้อนกัน แต่ยังไม่เท่ากับ Strong Consistency เต็มรูปแบบ เพราะยังมีกรณีขอบ เช่น การเขียนที่ล้มเหลวครึ่งทางหรือ Clock Skew

**ระบบธนาคาร (ยอดเงิน)** หรือ **ระบบตัดสต็อกสินค้าชิ้นสุดท้าย** ที่ผิดพลาดนิดเดียวก็เสียหายทางธุรกิจได้มาก

</details>

---

## สะท้อนคิด (Reflect)

ข้อมูลชุดไหนในระบบคุณที่ห้ามผิดพลาด และชุดไหนที่รอได้ การทำทุกอย่างให้เป็น Strong Consistency ทำให้ประสิทธิภาพตกโดยไม่จำเป็น ต้องรู้ว่าจะผ่อนความเป๊ะตรงไหนเพื่อให้ผู้ใช้ได้ประสบการณ์ที่ดี

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[../Distributed/05-idempotency|Idempotency: การออกแบบระบบให้รันซ้ำได้]]
- [[../Distributed/02-dual-write|ปัญหา Dual Write และความสอดคล้องของข้อมูล]]
- [[../Postgres/11-transactions-isolation|Isolation Levels ใน SQL: ความเป๊ะในระดับที่ต่างกัน]]
- [Amazon Builders' Library: Challenges with Distributed Systems](https://aws.amazon.com/builders-library/challenges-with-distributed-systems/)
