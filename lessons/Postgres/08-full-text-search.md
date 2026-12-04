---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# Full-Text Search (สร้างระบบค้นหาในตัวโดยไม่ต้องใช้ Elasticsearch)

---

## ปฐมนิเทศ (Orient)

ตอนทำระบบค้นหาข้อความ หลายคนนึกถึง `LIKE '%keyword%'` ก่อน แต่พอข้อมูลโต วิธีนี้จะช้าจนใช้ไม่ได้ จัดลำดับความสำคัญ (Ranking) ไม่ได้ และจับคำที่เขียนต่างกันแต่ความหมายเดียวกันไม่ได้

PostgreSQL มี **Full-Text Search (FTS)** ในตัว จัดการข้อมูลระดับหลักล้านแถวได้โดยไม่ต้องติดตั้งระบบแยกอย่าง Elasticsearch บทนี้อธิบาย `tsvector`, `tsquery` และการทำ Index ให้ Search เร็วและแม่นขึ้น

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีตารางบทความ (`articles`) 10 ล้านแถว และต้องการค้นหาคำว่า "Database Optimization" ในเนื้อหา
>
> **คำถาม:** ระหว่าง `WHERE content LIKE '%Database%' AND content LIKE '%Optimization%'` กับ PostgreSQL Full-Text Search แบบไหนเร็วกว่า และแบบไหนให้ผลที่แม่นกว่า เช่น ค้นหา "optimized" แล้วเจอ "optimization" ด้วย

**หยุดคิดสักครู่** ความเร็วสำคัญ แต่ความฉลาดในการค้นหาก็สำคัญไม่แพ้กัน

---

## ผลตอบรับ (Feedback)

| วิธีการค้นหา | การวิเคราะห์ |
|---|---|
| "ใช้ LIKE '%...%'" | [incorrect] **ช้าและไม่ฉลาด** ฐานข้อมูลต้องสแกนทุกแถว (Sequential Scan) และหาคำที่เขียนต่างกันเล็กน้อยไม่ได้ เช่น Singular/Plural หรือ Stemming |
| "ติดตั้ง Elasticsearch/Algolia" | [partial] ฟีเจอร์ครบที่สุด แต่ต้องแลกกับความซับซ้อนในการ Sync ข้อมูลและค่าใช้จ่ายที่เพิ่มขึ้น |
| "ใช้ PostgreSQL Full-Text Search" | [correct] **ทางเลือกที่สมดุล** เร็ว (ใช้ GIN Index) รองรับ Ranking และ Stemming โดยข้อมูลไม่ต้องออกจากฐานข้อมูล |

---

### คำอธิบาย (Explain)

PostgreSQL FTS เหมาะกับระบบที่ต้องการความเร็วและ Consistency โดยไม่ต้องดูแลระบบค้นหาแยก [source: ParadeDB — PostgreSQL FTS vs. Elasticsearch]

### 1. สององค์ประกอบหลักของ FTS

- **`tsvector` (Text Search Vector):** แปลงข้อความให้เป็น "รายการของคำสำคัญ" ที่ฐานข้อมูลค้นหาได้เร็ว
- **`tsquery` (Text Search Query):** รูปแบบคำค้นหาที่รองรับ Operator อย่าง `&` (AND), `|` (OR) และ `!` (NOT)

```sql
-- ค้นหาบทความที่มีคำว่า 'database' และ 'sql'
SELECT title 
FROM articles 
WHERE to_tsvector('english', content) @@ to_tsquery('english', 'database & sql');
```

### 2. Stemming: การลดรูปคำ

PostgreSQL รู้ว่า `running`, `runs`, `ran` มาจากรากเดียวกันคือ `run` ทำให้ค้นหาได้กว้างและแม่นขึ้น

### 3. GIN Index

ถ้าอยากให้ Search ตอบในระดับมิลลิวินาที ต้องสร้าง Index ประเภท GIN บน Column ที่เป็น `tsvector`

```sql
-- แนะนำให้สร้างเป็น Generated Column เพื่อความเร็วสูงสุด
ALTER TABLE articles ADD COLUMN content_tsv tsvector 
    GENERATED ALWAYS AS (to_tsvector('english', content)) STORED;

CREATE INDEX idx_content_fts ON articles USING GIN (content_tsv);
```

### 4. Ranking & Highlighting

- **`ts_rank`:** ให้คะแนนความเกี่ยวข้อง เช่น คำที่หาปรากฏบ่อยแค่ไหน หรืออยู่ใกล้กันไหม
- **`ts_headline`:** ทำตัวหนาครอบคำที่ค้นหาเพื่อแสดงใน UI

```sql
SELECT title, ts_rank(content_tsv, query) as rank
FROM articles, to_tsquery('english', 'postgres') query
WHERE content_tsv @@ query
ORDER BY rank DESC;
```

---

## ขยายความ (Extend)

### การค้นหาหลายภาษา (Multi-language)

PostgreSQL รองรับพจนานุกรมหลายภาษา ถ้าแอปรองรับทั้งไทยและอังกฤษ ให้เก็บค่า `language` ไว้ในตารางแล้วส่งเข้า `to_tsvector` ได้ (ภาษาไทยอาจต้องใช้ Extension เพิ่ม เช่น `icu` หรือ `pg_thai`)

### เมื่อไหร่ควรย้ายไป Elasticsearch

ถ้าต้องการฟีเจอร์เหล่านี้ Elasticsearch ทำได้ดีกว่า:

- **Fuzzy Search:** เช่น พิมพ์ผิด (Typo) แล้วยังหาเจอ (Postgres ทำได้ผ่าน `pg_trgm` แต่ไม่ยืดหยุ่นเท่า)
- **Faceting/Aggregations:** เช่น ฟิลเตอร์ข้างหน้าจอว่า "มีสินค้าในหมวดนี้กี่ชิ้น" กับข้อมูลปริมาณมาก
- **Suggestions:** ระบบเดาคำค้นหา (Auto-complete)

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ฟังก์ชันใดใช้แปลงข้อความเป็นรูปแบบที่ค้นหาได้เร็ว
> 2. Operator ใดใน `tsquery` ใช้แทนเงื่อนไข OR
> 3. ทำไม `tsvector` คู่กับ GIN Index ถึงเร็วกว่า `LIKE`

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

**`to_tsvector()`**

**`|`** (Pipe)

เพราะ GIN Index คือ **Inverted Index** (เหมือนสารบัญท้ายเล่ม) ที่บอกตำแหน่งของแต่ละคำไว้แล้ว จึงไม่ต้องสแกนข้อความในทุกแถวใหม่

</details>

---

## สะท้อนคิด (Reflect)

ถ้า Search ของคุณยังเป็น `LIKE` และเริ่มช้าลง ลองเปลี่ยนมาใช้ Full-Text Search ใน PostgreSQL จะได้ผลค้นหาที่แม่นขึ้นและเร็วขึ้น โดยไม่ต้องจ่ายค่าระบบเพิ่ม

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-index-types\|Index Types: เจาะลึก GIN Index และความแตกต่างจาก B-tree]]
- [[07-json-jsonb\|JSON & JSONB: การทำ Full-Text Search บนข้อมูล JSON]]
- [[12-extensions-ecosystem\|Extensions: การใช้ `pg_trgm` เพื่อทำ Fuzzy Search ใน Postgres]]
