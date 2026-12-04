---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [chat-exp, system-design, postgres]
---

# Window Functions (วิเคราะห์ข้อมูลโดยไม่ต้องใช้ GROUP BY)

---

## ปฐมนิเทศ (Orient)

**Window Functions** คำนวณข้าม "ชุดของแถว" (Window) โดยที่แต่ละแถวยังอยู่ครบ ไม่ถูกยุบรวมเหมือน `GROUP BY`

ถ้าคุณเคยเขียน Self-join หรือ Subquery ซับซ้อนเพื่อหา "ผลรวมสะสม" (Running Total) หรือ "อันดับ" (Ranking) Window Functions ช่วยให้ SQL สั้นลงและอ่านง่ายขึ้น

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณมีตารางยอดขาย (`sales`) ที่มีรหัสพนักงาน (`employee_id`), ยอดขาย (`amount`) และวันที่ (`sale_date`)
>
> **คำถาม:** ต้องการดึงทุกแถวพร้อม Column ที่แสดง "ยอดขายสะสมของพนักงานคนนั้น ตั้งแต่วันแรกจนถึงวันที่มียอดขายนั้น" (Running Total per Employee) จะเขียน SQL อย่างไรโดยไม่ใช้ Subquery

**หยุดคิดสักครู่** ถ้าใช้แค่ `SUM` กับ `GROUP BY` คุณจะรักษาข้อมูลแต่ละรายการไว้ได้อย่างไร

---

## ผลตอบรับ (Feedback)

| วิธีการ | การวิเคราะห์ (Senior Perspective) |
|---|---|
| "ใช้ GROUP BY และ JOIN กลับมา" | [partial] ทำได้จริง แต่ Code ยาวอ่านยาก และฐานข้อมูลต้องประมวลผลซ้ำซ้อน (Self-join) |
| "เขียน Loop ใน Application Code" | [incorrect] **ช้าที่สุด** การดึงข้อมูลทั้งหมดมาคำนวณใน App ทำให้ Network เป็นคอขวด และไม่ได้ใช้ความสามารถของ Database Engine |
| "ใช้ Window Function: `SUM(...) OVER(...)`" | [correct] **ถูก** สั้นและเร็วที่สุด ข้อมูลถูกคำนวณรอบเดียวพร้อมกับการดึงข้อมูล |

---

## คำอธิบาย (Explain)

### Syntax พื้นฐานของ Window Functions

```sql
SELECT 
    column_name,
    FUNCTION_NAME() OVER (
        PARTITION BY group_column    -- (ไม่บังคับ) แบ่งกลุ่มข้อมูลเหมือน GROUP BY
        ORDER BY sort_column         -- (ไม่บังคับ) ลำดับการคำนวณใน Window
   )
FROM table_name;
```

### 3 กลุ่มฟังก์ชันที่พบบ่อย

#### 1. Aggregate Window Functions

ใช้ฟังก์ชันมาตรฐาน (`SUM`, `AVG`, `COUNT`) แต่ทำงานเป็น Window

```sql
-- หา Running Total ยอดขายสะสมตามพนักงาน
SELECT 
    employee_id, 
    amount,
    SUM(amount) OVER (PARTITION BY employee_id ORDER BY sale_date) as running_total
FROM sales;
```

#### 2. Ranking Functions

จัดอันดับข้อมูลภายในกลุ่ม
- `ROW_NUMBER()`: อันดับแบบเรียงตัวเลข (1, 2, 3, 4)
- `RANK()`: อันดับแบบข้ามเลขถ้าคะแนนเท่ากัน (1, 2, 2, 4)
- `DENSE_RANK()`: อันดับแบบไม่ข้ามเลขถ้าคะแนนเท่ากัน (1, 2, 2, 3)

```sql
-- ใครยอดขายสูงสุด 3 อันดับแรกของแต่ละแผนก?
SELECT * FROM (
    SELECT 
        name, department, amount,
        DENSE_RANK() OVER (PARTITION BY department ORDER BY amount DESC) as rank
    FROM employee_sales
) tmp WHERE rank <= 3;
```

#### 3. Value Functions

เข้าถึงข้อมูลของแถวอื่นใน Window
- `LAG()`: ดึงค่าจาก "แถวก่อนหน้า" (เหมาะกับการหา Growth Rate)
- `LEAD()`: ดึงค่าจาก "แถวถัดไป"
- `FIRST_VALUE()` / `LAST_VALUE()`: ดึงค่าแรกหรือค่าสุดท้ายของ Window

```sql
-- เทียบยอดขายวันนี้กับเมื่อวาน (หา Difference)
SELECT 
    sale_date, amount,
    LAG(amount) OVER (ORDER BY sale_date) as prev_day_amount,
    amount - LAG(amount) OVER (ORDER BY sale_date) as difference
FROM daily_sales;
```

---

## ขยายความ (Extend)

### Window Frames: กำหนดขอบเขตให้ละเอียดขึ้น

บางครั้งไม่ได้ต้องการคำนวณ "ทั้งหมด" แต่ต้องการ "3 วันย้อนหลัง" หรือ "5 แถวก่อนหน้า" ใช้ `ROWS` หรือ `RANGE` กำหนด Frame

```sql
-- หา Moving Average 3 วันล่าสุด
SELECT 
    sale_date, amount,
    AVG(amount) OVER (
        ORDER BY sale_date 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
   ) as moving_avg_3_days
FROM daily_sales;
```

### ประสิทธิภาพ (Performance)

- **Window Functions ไม่ใช่ของฟรี:** ภายในยังต้อง Sort ข้อมูล ถ้าข้อมูลมีเป็นล้านแถว การทำ Index บน Column ที่ใช้ใน `PARTITION BY` และ `ORDER BY` จะช่วยให้เร็วขึ้นมาก
- **Filter ข้อมูลก่อน:** ใช้ `WHERE` ลดข้อมูลให้เล็กลงก่อนรัน Window Functions เพื่อลดภาระการ Sort

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. ฟังก์ชันไหนใช้หา "อันดับ" โดยถ้าคะแนนเท่ากันให้อันดับเหมือนกัน และลำดับถัดไปไม่ข้ามตัวเลข
> 2. ถ้าต้องดึงข้อมูลแชทพร้อม Column ที่บอกว่า "ข้อความก่อนหน้าส่งมาเมื่อไหร่" ต้องใช้ฟังก์ชันใด
> 3. ความแตกต่างที่สำคัญที่สุดระหว่าง `GROUP BY` กับ Window Functions คืออะไร

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **DENSE_RANK()**
2. **LAG(created_at)**
3. **การรักษาจำนวนแถว:** `GROUP BY` ยุบแถวรวมกัน (Aggregation) แต่ Window Functions รักษาจำนวนแถวเดิมไว้ทั้งหมด พร้อมผลลัพธ์การคำนวณเพิ่มเข้ามา

</details>

---

## สะท้อนคิด (Reflect)

ลองกลับไปดู SQL Report ที่ซับซ้อนที่สุดที่คุณเคยเขียน มีจุดไหนที่ใช้ Subquery ซ้อนหลายชั้นไหม ถ้าเปลี่ยนมาใช้ Window Functions Code จะอ่านง่ายขึ้นและเร็วขึ้นแค่ไหน

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[04-ctes-recursive\|CTEs & Recursive: การใช้ Window Functions ร่วมกับ CTE เพื่อให้ Code สะอาดขึ้น]]
- [[10-explain-analyze\|EXPLAIN ANALYZE: วิธีตรวจสอบว่า Window Function กินทรัพยากรตรงไหน]]
- [[02-index-types\|Index Types: การใช้ Index เพื่อเร่งความเร็วในการ Sort ของ Window Function]]
