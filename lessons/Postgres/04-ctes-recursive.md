---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# CTEs & Recursive Queries (จัดการข้อมูลแบบโครงสร้างต้นไม้)

---

## ปฐมนิเทศ (Orient)

**CTE (Common Table Expression)** คือ "ตารางเสมือนชั่วคราว" ช่วยให้ SQL อ่านง่ายขึ้นและแบ่งเป็นส่วนได้ชัดเจน ส่วน **Recursive CTE** (`WITH RECURSIVE` ในมาตรฐาน SQL) ใช้จัดการข้อมูลที่เป็นลำดับชั้น (Hierarchical Data) หรือกราฟ (Graph) ได้โดยไม่ต้องรู้จำนวนชั้นล่วงหน้า (ยังมีทางอื่น เช่น Closure Table, Nested Sets หรือ `ltree`)

บทนี้ดูทั้งการใช้ CTE ให้ Code สะอาดขึ้น และการใช้ Recursion แก้โจทย์ที่ SQL ธรรมดาทำไม่ได้

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีตารางพนักงาน (`employees`) ที่มี Column `id`, `name` และ `manager_id` (ชี้กลับไปที่ `id` ของหัวหน้า)
>
> **คำถาม:** ต้องการดึงรายชื่อพนักงานทุกคนที่อยู่ "ภายใต้สายการบังคับบัญชา" ของ CEO รวมลูกน้องของลูกน้อง ลงไปเรื่อย ๆ ไม่จำกัดชั้น จะเขียน SQL อย่างไร

**หยุดคิดสักครู่** ถ้าไม่รู้จำนวนชั้นที่แน่นอน คุณจะเขียน `JOIN` กี่ครั้งถึงจะพอ

---

## ผลตอบรับ (Feedback)

| วิธีการ | การวิเคราะห์ (Senior Perspective) |
|---|---|
| "JOIN ตารางตัวเองซ้ำ ๆ 5-6 ครั้ง" | [partial] ไม่ยืดหยุ่น ถ้าองค์กรลึกกว่า 6 ชั้น ข้อมูลจะหาย และ Code จะยาวอ่านยาก |
| "ดึงข้อมูลทั้งหมดมาจัดการใน Application" | [incorrect] **เสี่ยงมาก** ถ้าบริษัทมีพนักงานหลักแสนคน การดึงทั้งหมดมาสร้าง Tree ใน RAM ทำให้ระบบช้าและกิน Memory มาก |
| "ใช้ Recursive CTE" | [correct] **ถูก** ฐานข้อมูลทำ Recursion ให้เองจนครบทุกชั้น แล้วส่งกลับมาเป็นชุดข้อมูลเดียว |

---

## คำอธิบาย (Explain)

### 1. Basic CTE (Non-Recursive)

เหมือนการสร้างตัวแปรเก็บผลลัพธ์ของ Query หนึ่งไว้ใช้ใน Query ถัดไปภายในคำสั่งเดียว

```sql
WITH regional_sales AS (
    SELECT region, SUM(amount) as total_sales
    FROM orders
    GROUP BY region
),
top_regions AS (
    SELECT region
    FROM regional_sales
    WHERE total_sales > 1000000
)
SELECT * FROM orders WHERE region IN (SELECT region FROM top_regions);
```

### 2. Recursive CTE

โครงสร้างมี 2 ส่วน เชื่อมด้วย `UNION ALL`
- **Anchor Member:** จุดเริ่มต้น (เช่น หาตัว CEO)
- **Recursive Member:** หาลูกน้องในชั้นถัดไป โดยอ้างอิงจากผลลัพธ์ก่อนหน้า

```sql
WITH RECURSIVE org_chart AS (
    -- 1. Anchor: เริ่มที่ CEO
    SELECT id, name, manager_id, 1 as level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- 2. Recursive: หาคนที่มี manager_id ตรงกับ id ในรอบก่อนหน้า
    SELECT e.id, e.name, e.manager_id, oc.level + 1
    FROM employees e
    INNER JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT * FROM org_chart ORDER BY level;
```

---

## ขยายความ (Extend)

### Materialized CTE (PostgreSQL 12+)

ปกติ PostgreSQL จะพยายามยุบ CTE รวมกับ Main Query (Inlining) เพื่อ Optimize ถ้าอยากให้ CTE รันแยกและเก็บผลลัพธ์ชั่วคราวไว้ ให้ใช้ `MATERIALIZED`

```sql
WITH expensive_query AS MATERIALIZED (
    SELECT ... -- Query ที่รันนาน
)
SELECT * FROM expensive_query; -- จะดึงจากที่คำนวณไว้แล้ว
```

### การป้องกัน Infinite Loop

Recursive กับข้อมูลแบบ Graph (เช่น เพื่อนแนะนำเพื่อน) อาจวนลูปได้ ต้องมีกลไกป้องกัน เช่น เก็บเส้นทาง (Path) ที่เคยผ่านแล้ว

```sql
WITH RECURSIVE search_graph(id, link, path, cycle) AS (
    SELECT id, link, ARRAY[id], false FROM graph
    UNION ALL
    SELECT g.id, g.link, path || g.id, g.id = ANY(path)
    FROM graph g, search_graph sg
    WHERE g.id = sg.link AND NOT cycle
)
SELECT * FROM search_graph;
```

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ส่วนประกอบ 2 ส่วนของ Recursive CTE ที่เชื่อมด้วย `UNION ALL` เรียกว่าอะไรบ้าง
> 2. CTE ดีกว่า Subquery ปกติในแง่ใดมากที่สุด
> 3. ถ้าต้องดึงหมวดหมู่สินค้า (Categories) ที่ซ้อนกันหลายชั้น (Parent/Child) ควรใช้อะไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Anchor Member** และ **Recursive Member**
2. **Readability & Reusability:** Code อ่านง่ายขึ้นเพราะแบ่งเป็นส่วน และเรียกใช้ซ้ำได้ใน Query เดียวกัน
3. **Recursive CTE**

</details>

---

## สะท้อนคิด (Reflect)

ลองนึกถึงฟีเจอร์ Comment Threads (ตอบกลับคอมเมนต์ซ้อนหลายชั้น) ในแอปของคุณ ตอนนี้ดึงข้อมูลมาแสดงอย่างไร ถ้าใช้ Recursive CTE โค้ดหลังบ้านจะง่ายขึ้นแค่ไหน

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[03-window-functions\|Window Functions: การใช้ Window Functions ร่วมกับ CTE เพื่อวิเคราะห์ข้อมูลเป็นขั้นตอน]]
- [[12-extensions-ecosystem\|Extensions: เครื่องมือเสริมที่ช่วยจัดการกราฟข้อมูลได้ลึกกว่าเดิม]]
- [[10-explain-analyze\|EXPLAIN ANALYZE: วิธีเช็คว่า Recursive Query ของคุณทำงานหนักแค่ไหน]]
