---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [system-design, ai-ml, infrastructure]
prerequisites: []
---
# AI/ML Infrastructure (โครงสร้างพื้นฐานสำหรับระบบ AI)

---

## ปฐมนิเทศ (Orient)

ในปี 2026 โจทย์อย่าง "ออกแบบ Serving Layer สำหรับ LLM" หรือ "ระบบ Recommendation แบบ Real-time" เป็นคำถามมาตรฐาน (Standard) ในการสัมภาษณ์ตำแหน่ง Senior Engineer แล้ว บทนี้พาไปดู **Semantic Caching**, **Continuous Batching** และการบริหาร **GPU Resources** ที่มีจำกัด

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณต้องออกแบบระบบ Serving สำหรับ LLM ที่ตอบผู้ใช้ภายใน 2 วินาที และรองรับ 1,000 requests/วินาที (RPS)
>
> **ข้อมูลทางเทคนิค:**
> - GPU 1 ตัว ทำ Inference 1 ครั้งใช้เวลา 500ms (1 GPU รับได้ 2 RPS) ตัวเลขนี้เป็นสมมติของโจทย์ ไม่ใช่ค่าวัดจริงของ GPU รุ่นใด
> - งบซื้อ GPU ได้เพียง 10 ตัว
>
> **คำถาม:** GPU 10 ตัวรับโหลด 1,000 RPS ได้ไหม ถ้าไม่ได้ จะใช้กลยุทธ์ Engineering อะไรแก้ โดยไม่ต้องซื้อ GPU เพิ่มจำนวนมาก

**คำนวณและวางกลยุทธ์ในใจก่อน** (ใบ้: 10 GPUs x 2 RPS = 20 RPS ยังขาดอีกมาก)

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "ยังไงก็ไม่พอ ต้องซื้อ GPU เพิ่ม" | [partial] **ถูกในทางทฤษฎี แต่ไม่เวิร์กในเชิงธุรกิจ** GPU สำหรับ Data Center ระดับ NVIDIA H100 ราคาหลักหลายหมื่นดอลลาร์ต่อตัว (ราคาขึ้นกับรุ่น ช่วงเวลา และผู้ขาย) และบางช่วงหายากในตลาด (Shortage) |
| "ใช้ Batching และ Semantic Caching" | [correct] **ถูก** รีดประสิทธิภาพ (Efficiency) จากทรัพยากรที่มีให้สุดก่อนขอเพิ่ม |

**ประเด็นหลัก** AI Infrastructure ไม่ใช่แค่การมี Hardware แรง แต่เป็นการจัดการ **Workload Scheduling** ให้มีประสิทธิภาพสูงสุด

---

## คำอธิบาย (Explain)

### 3 ข้อจำกัดของ AI Inference

- **Latency สูง:** GPU Inference ใช้เวลาหลักร้อยมิลลิวินาที ต่างจาก API ทั่วไปที่ใช้หลักสิบ
- **Resource Scarcity:** GPU แพงและมีจำกัด การใช้ 1 GPU ต่อ 1 User จึงไม่คุ้มทางการเงิน
- **Sequential Nature:** การสร้างข้อความ (Token Generation) ต้องทำทีละตัว ระบบจะดูช้าถ้าไม่ทำ Streaming

### สถาปัตยกรรม Serving

```text
[Client] ───▶ [API Gateway / Rate Limit]
                     │
                     ▼
              [Semantic Cache] ───▶ (Hit: ตอบทันที)
                     │ (Miss)
                     ▼
              [Request Queue]
                     │
                     ▼
          [Batching & Model Serving] ───▶ [GPU Cluster]
```

### 4 เสาหลักของ AI Infra

| กลยุทธ์ | วิธีการทำงาน | ผลลัพธ์ |
|:---|:---|:---|
| **Semantic Caching** | เก็บคำตอบของคำถามที่ "ความหมายคล้ายกัน" (ใช้ Vector Search) | ลดโหลด GPU ได้มากสำหรับคำถามยอดนิยม |
| **Continuous Batching** | รวมหลาย Requests มาประมวลผลพร้อมกันใน GPU และเปลี่ยนสมาชิกใน Batch ได้ทุก Iteration โดยไม่ต้องรอทั้ง Batch เสร็จ (เช่นใน vLLM) | Anyscale วัดบน OPT-13B กับ A100 40GB ได้ ~8x เทียบกับ Static Batching แบบ Naive และสูงสุด ~23x เมื่อรวมกับ PagedAttention ของ vLLM ผลจริงขึ้นกับความยาว Output และ Model [source: Anyscale: How continuous batching enables 23x throughput in LLM inference] |
| **Request Queueing** | ใช้ Kafka หรือ Redis Streams จัดลำดับความสำคัญ | ป้องกันระบบล่ม (Self-preservation) เมื่อ Traffic พุ่งสูง |
| **GPU Sharing (MIG / Time-slicing)** | MIG แบ่ง GPU รุ่นที่รองรับ (เช่น A100, H100) เป็น Instance ย่อยที่แยก Memory จริง ส่วน Time-slicing ให้หลาย Workload สลับกันใช้ GPU เดียวโดยไม่แยก Memory | ลดค่าใช้จ่ายสำหรับ Model ขนาดเล็กหรือช่วงโหลดต่ำ |

---

## ขยายความ (Extend)

### Vector Database vs. SQL: เมื่อไหร่ควรใช้

| เลือก Vector DB เมื่อ... | เลือก SQL/PostgreSQL เมื่อ... |
|:---|:---|
| ค้นหาด้วย "ความหมาย" (Semantic Search) | ค้นหาด้วย ID, ชื่อ หรือ Keyword ตรงตัว |
| ทำระบบแนะนำสินค้า (Recommendation) | ข้อมูลมีโครงสร้างชัดเจนและต้องทำ Complex Joins |
| ทำ RAG (Retrieval-Augmented Generation) | ต้องการความถูกต้องระดับ ACID 100% |

**กับดักที่พบบ่อย:** หลายคนใส่ Vector DB ในทุกโปรเจกต์เพราะกระแส (Hype) ทั้งที่ PostgreSQL กับส่วนเสริม `pgvector` มักพอสำหรับข้อมูลระดับหลายล้านแถว (ขึ้นกับ Dimension, Index และ Latency ที่ต้องการ)

### การจัดการ GPU ใน Kubernetes (K8s)

เวลารันระบบ AI บน Production ต้องตั้งค่า Resource Limits:

```yaml
# ส่วนของ Pod spec (ตัวอย่างประกอบ)
spec:
  nodeSelector:
    accelerator: nvidia-a100  # Label ที่ทีมตั้งเอง เลือก Node ที่มี GPU รุ่นที่ต้องการ
  containers:
    - name: llm-server
      resources:
        limits:
          nvidia.com/gpu: 1   # จอง GPU 1 ตัว (ต้องติดตั้ง NVIDIA device plugin)
```

*เทคนิค:* ใช้ **Taints และ Tolerations** ไม่ให้ Service ทั่วไป (เช่น Web Server) มาแย่งใช้เครื่องที่มี GPU

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. Batching ช่วยลดค่าใช้จ่ายได้อย่างไร
> 2. Cache ปกติ (String Match) ต่างจาก Semantic Cache อย่างไร
> 3. ในระบบที่งบจำกัด จะเลือกทำอะไรก่อนระหว่างซื้อ GPU เพิ่ม หรือทำ Prompt Caching

<details>
<summary>คลิกเพื่อดูคำตอบ</summary>

1. Batching ช่วยให้โหลดน้ำหนัก Model จาก Memory ครั้งเดียวแล้วใช้ประมวลผลหลาย Request พร้อมกัน เพราะ LLM Inference มักติดที่ Memory Bandwidth ไม่ใช่ Compute จึงได้ Throughput ต่อ GPU สูงขึ้น และต้นทุนต่อ Request ต่ำลง
2. Cache ปกติต้องพิมพ์เหมือนกันเป๊ะถึงจะเจอ (Exact Match) ส่วน Semantic Cache เข้าใจ "ความหมาย" (เช่น "สวัสดี" กับ "ทักทายครับ" ได้คำตอบเดียวกัน)
3. **Caching** (Semantic Cache หรือ Prompt/Prefix Caching ของ Provider) เพราะลงทุนน้อยที่สุด และลดโหลด GPU ได้ชัดเมื่อมีคำถามหรือ Prefix ซ้ำกัน

</details>

---

## สะท้อนคิด (Reflect)

> ถ้าพรุ่งนี้บริษัทเปลี่ยนจาก "Software Company" เป็น "AI-First Company" คุณมีความรู้พอจะวางรากฐานให้ระบบ AI รันได้ยั่งยืน โดยไม่ผลาญงบบริษัทเกินจำเป็นไหม

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[03-cache-invalidation|Cache Invalidation ในโลกของ AI]]
- [[Distributed/04-spof|การป้องกัน Single Point of Failure ใน GPU Clusters]]
- [คู่มือการใช้ pgvector สำหรับ Senior Developers](../../Postgres/pgvector-guide.md)
