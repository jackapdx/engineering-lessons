---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# JSON & JSONB (เมื่อ PostgreSQL กลายเป็น NoSQL)

---

## ปฐมนิเทศ (Orient)

ข้อมูลหลายแบบไม่มีโครงสร้างตายตัว (Unstructured Data) เช่น Settings, ข้อมูลจาก API ภายนอก หรือ Metadata ของแอป PostgreSQL มี **JSONB** ให้เก็บข้อมูลแบบ Schema-less ได้เหมือน MongoDB โดยยังได้ ACID และความเร็วของ SQL อยู่

บทนี้อธิบายความต่างระหว่าง JSON กับ JSONB, วิธี Query ข้อมูลข้างใน และ **เมื่อไหร่ควรใช้ เมื่อไหร่ควร Normalize กลับเป็นตารางปกติ**

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณออกแบบระบบ "ประวัติการสั่งซื้อ" สินค้าแต่ละประเภทมีข้อมูลจำเพาะไม่เหมือนกัน เช่น เสื้อผ้ามี Size/Color, มือถือมี RAM/Storage
>
> **คำถาม:** คุณจะเลือก "สร้างตารางแยกสำหรับสินค้าแต่ละลักษณะ" หรือ "เก็บลักษณะสินค้าใน Column `attributes` แบบ JSONB" แล้วแบบไหนรับการขยายระบบระยะยาวได้ดีกว่า

**หยุดคิดสักครู่** ความยืดหยุ่น (Flexibility) แลกมาด้วยอะไร

---

## ผลตอบรับ (Feedback)

| แนวทางการออกแบบ | การวิเคราะห์ |
|---|---|
| "Normalize ทุกอย่างเป็นตารางย่อย" | [partial] สะอาดที่สุดในทางทฤษฎี แต่ถ้าสินค้ามี 1,000 ประเภท ต้องเขียน Code ดูแล 1,000 ตาราง เป็นภาระมหาศาล (Maintenance Nightmare) |
| "ใช้ Column JSONB เก็บ Attributes" | [correct] **ถูก** สำหรับข้อมูลที่เปลี่ยนบ่อยและมีโครงสร้างหลากหลาย JSONB คือทางออกที่สมดุลที่สุด |
| "ใช้ JSON (ธรรมดา)" | [incorrect] **ไม่แนะนำ** JSON ธรรมดาเก็บเป็นข้อความ (Text) ค้นหาช้าและทำ Index ไม่ได้ |

---

## คำอธิบาย (Explain)

### 1. JSON vs JSONB (ต่างกันที่ B)

- **JSON:** เก็บเป็น Text ดิบ เขียนเร็วเพราะไม่ต้อง Parse แต่ Query ช้ามาก เพราะต้อง Parse ใหม่ทุกครั้งที่อ่าน
- **JSONB (Binary):** เก็บเป็น Format ที่ Parse แล้ว Query เร็วมาก รองรับ Index และลบช่องว่างกับคีย์ที่ซ้ำให้อัตโนมัติ **(โดยทั่วไปแนะนำให้ใช้ตัวนี้ เว้นแต่ต้องเก็บข้อความต้นฉบับ ลำดับคีย์ หรือคีย์ซ้ำ)**

### 2. การ Query ข้อมูล JSONB

PostgreSQL มี Operator พิเศษสำหรับ JSONB:

- `->` : ดึงค่าออกมาเป็น JSON object
- `->>` : ดึงค่าออกมาเป็น **Text** (ใช้บ่อยสุดเพื่อเอาไปเปรียบเทียบ)
- `@>` : ตรวจสอบว่า "มีข้อมูลก้อนนี้อยู่ข้างในไหม" (Contains)

```sql
-- ค้นหาเสื้อผ้าที่เป็นสีแดง
SELECT * FROM products 
WHERE attributes @> '{"color":"red"}';
```

### 3. GIN Index

เหตุผลหลักที่ JSONB ใช้งานได้ดีคือสร้าง Index บนข้อมูล "ข้างใน" JSON ได้เลย

```sql
CREATE INDEX idx_product_attr ON products USING GIN (attributes);
-- Query ที่ใช้ @> จะเร็วขึ้นอย่างมหาศาล!
```

---

## ขยายความ (Extend)

### jsonpath: การค้นหาขั้นสูง (PostgreSQL 12+)

ถ้าเงื่อนไขซับซ้อน เช่น "หาสินค้าที่มีราคาใน JSONB มากกว่า 100" ใช้ `jsonpath` ได้ คล้าย XPath ใน XML

```sql
SELECT * FROM products 
WHERE attributes @@ '$.price > 100';
```

### เมื่อไหร่ที่ไม่ควรใช้ JSONB (The Trap)

หลายคนติดใจความง่ายจน "ยัดทุกอย่างลง JSONB" ฐานข้อมูลเลยกลายเป็นที่ทิ้งขยะ

- **ไม่ควรใช้:** กับข้อมูลที่ต้องทำ Foreign Key หรือมีกฎความถูกต้อง (Constraints) เข้มงวด
- **ไม่ควรใช้:** กับข้อมูลที่ต้อง UPDATE บ่อย เพราะ UPDATE สร้าง Row Version ใหม่ตามหลัก MVCC และ JSONB เก็บเป็นค่าก้อนเดียว ต่อให้แก้ 1 คีย์ก็ต้องเขียนค่า JSONB ทั้งก้อนใหม่ (ก้อนใหญ่ที่อยู่ใน TOAST ก็ต้องเขียนใหม่ทั้งก้อน) ยิ่งก้อนใหญ่ยิ่งแพง
- **หลักจำง่าย:** ข้อมูลหลัก (Core Data) → Table | ข้อมูลเสริม (Metadata/Dynamic) → JSONB

### กรณีศึกษา: การจัดการ Metadata ในระบบแชท

ในระบบตัวอย่าง เราเก็บข้อความหลักในตารางปกติ ส่วนข้อมูลเสริม เช่น "ข้อมูล Browser ของลูกค้า" หรือ "Payload จาก Webhook" เก็บใน JSONB จะได้รองรับ API หลายเวอร์ชันโดยไม่ต้องเปลี่ยน Schema ตลอดเวลา

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. JSONB เก็บข้อมูลในรูปแบบใดที่ต่างจาก JSON ธรรมดา
> 2. ถ้าต้องการดึงค่าจากคีย์ `user_id` ใน JSONB ออกมาเป็นตัวอักษร ต้องใช้ Operator ใด
> 3. ระหว่าง `attributes ->> 'color' = 'red'` กับ `attributes @> '{"color":"red"}'` แบบไหนใช้ Index ได้ดีกว่า

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**Binary Format** (Parse แล้ว)

**`->>`**

**`@>`** (คู่กับ GIN Index จะทำงานได้เต็มประสิทธิภาพที่สุด)

</details>

---

## สะท้อนคิด (Reflect)

มีตารางไหนในแอปที่ต้อง `ALTER TABLE` เพิ่ม Column ทุกครั้งที่ Requirement เปลี่ยนไหม ลองเปลี่ยน Column เหล่านั้นมาเป็น JSONB สักตัว แล้วดูว่าการพัฒนาคล่องขึ้นแค่ไหน

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-index-types\|Index Types: เจาะลึก GIN Index สำหรับ JSONB]]
- [[08-full-text-search\|Full-Text Search: การค้นหาข้อความภายใน JSONB]]
- [[05-vacuum-mvcc\|VACUUM & MVCC: ผลกระทบของการ UPDATE ข้อมูล JSONB ขนาดใหญ่]]
