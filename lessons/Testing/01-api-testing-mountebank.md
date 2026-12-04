---
verified: false
contentType: learning-loop
level: senior
status: polished
tags: [testing, api-testing, service-virtualization, mountebank, mock-server]
prerequisites: []
---

# API Testing with Mountebank: จำลอง Dependency (Service Virtualization)

---

## ปฐมนิเทศ (Orient)

Microservices เกือบทุกตัวต้องเรียก API ภายนอก เช่น Payment Gateway, SMS Provider หรือ Internal Service ของทีมอื่น แต่ Dependency เหล่านี้ไม่พร้อมให้ทดสอบเสมอไป Sandbox ล่มได้ Rate Limit เต็มได้ ทีมอื่นอาจยังเขียนไม่เสร็จ หรือคุณไม่อยากจ่ายเงินทุกครั้งที่รัน Test

การ Mock ในโค้ด (if/else หรือ DI Mock) ใช้ได้กับ Unit Test แต่ **ไม่ได้ทดสอบ Network Call จริง** คุณจึงไม่รู้ว่าโค้ดรับมือ Connection Timeout, 500 Error หรือ Response ช้าได้ถูกต้องหรือไม่ จุดนี้เองที่ **Service Virtualization** เข้ามาแทน

---

## ลองทำก่อน (Attempt)

> **สถานการณ์:** คุณสร้างระบบจองตั๋วคอนเสิร์ตที่ต้องเรียก 3 External APIs
> 1. **Payment API** (Third-party, คิดเงินจริงต่อครั้ง, Sandbox เสถียรแค่ 60%)
> 2. **Seat Map API** (Internal Team B, ยังเขียนไม่เสร็จ อีก 3 สัปดาห์)
> 3. **SMS Notification API** (Production ตัวเดียวกับที่ลูกค้าใช้ ห้ามส่ง SMS จริงตอนเทส)
>
> **ข้อจำกัด:**
> - ต้องส่งมอบ Integration Test ภายในวันศุกร์นี้
> - CI/CD Pipeline ต้องรัน Test อัตโนมัติทุก Commit
> - ต้องทดสอบ Failure Scenarios: Payment Timeout, Seat Map ตอบช้า 10 วินาที, SMS API คืน 503
>
> **คำถาม:** คุณจะออกแบบ Test Environment อย่างไรให้
> 1. ทดสอบได้ทันทีโดยไม่ต้องรอ Team B
> 2. ไม่เสียเงินค่า Payment API จริงทุกรอบที่รัน CI
> 3. จำลอง Network Failure ได้เหมือนจริง (Timeout, Latency, 5xx Error)

**หยุดตรงนี้ก่อน** คำใบ้: Mock ในโค้ดเทสได้แค่ Logic แต่การเทส Network Failure ต้องมี "ของจริง" รับ Request แล้วตอบกลับแบบตั้งใจให้พัง

---

## ผลตอบรับ (Feedback)

| ถ้าคุณตอบว่า... | วิเคราะห์ |
|:---|:---|
| "ใช้ Mock Library ในโค้ด (Jest Mock, Sinon)" | [partial] **ใช้ได้แค่ Unit Test** Mock ในโค้ดข้าม Network Layer ไปเลย คุณจึงไม่รู้ว่าโค้ดรับมือ `ECONNREFUSED`, Socket Timeout หรือ DNS Resolution Failure ได้จริงไหม และทุกครั้งที่ API Contract เปลี่ยน คุณต้องตามแก้ Mock ทุกที่ |
| "ใช้ JSON Server / json-server" | [partial] **ดีกว่า Mock ในโค้ด** เพราะมี Network Call จริง แต่ json-server ทำได้แค่ CRUD REST จำลอง Fault Injection (เช่น ตัดการเชื่อมต่อ, ตอบ 503) หรือ Stateful Behavior ไม่ได้ (เช่น "ตอบ 200 ครั้งแรก, 500 ครั้งที่สอง") |
| "ใช้ Mountebank / WireMock / MockServer" | [correct] **ถูก นี่คือ Service Virtualization** คุณสร้าง HTTP Server จริงที่รับ Request แล้วตอบตามเงื่อนไขที่ตั้งไว้ รองรับ Latency Injection, Fault Simulation, Proxy Recording และ State Machine จำลอง Dependency ได้โดยไม่ต้องแก้โค้ดแอปเลย |

**ทำไมเรื่องนี้สำคัญ** Mock ในโค้ดเทสได้แค่ "Happy Path ในหัวคุณ" ส่วน Service Virtualization ให้เทส "โลกจริงที่พังได้" ว่าระบบรอดจาก Payment Gateway Timeout ไหม คือสิ่งที่ Mock ในโค้ดบอกไม่ได้

---

## คำอธิบาย (Explain)

### Service Virtualization คืออะไร

**Service Virtualization** คือการสร้าง "ตัวปลอม" ของ Dependency ที่ทำงานบน Network จริง มันรับ Request ผ่าน HTTP/TCP จริง และตอบตาม Behavior ที่คุณกำหนด ต่างจาก Mock ในโค้ดที่แทนที่แค่ Function Call

```text
┌─────────────┐     HTTP Request      ┌──────────────────┐
│  Your App   │ ──────────────────────>│  Mountebank      │
│  (Real)     │ <──────────────────────│  (Virtual API)   │
└─────────────┘     HTTP Response      └──────────────────┘
                                              │
                                        Behavior Config:
                                        - 200 OK (Normal)
                                        - 500 Error (Fault)
                                        - 3000ms Delay (Slow)
                                        - Proxy to Real API
```

### Mountebank: Service Virtualization แบบไม่ผูกกับ Protocol

Mountebank สร้างโดย Brandon Byars (อดีต ThoughtWorks) เป็น Open-Source Tool ที่จำลอง HTTP, HTTPS, TCP และ SMTP ได้ในตัว ส่วน gRPC และ GraphQL มาจาก Community Extension ไม่ใช่ฟีเจอร์ในตัว ตั้งค่าผ่าน REST API หรือ CLI [source: Mountebank: README]

**แนวคิดหลัก 3 อย่าง:**

1. **Imposter** คือ "ตัวปลอม" เป็น Service เสมือนที่เปิด Port รับ Request จริง (เช่น `http://localhost:4545`)
2. **Stub** คือกฎการตอบกลับของ Imposter นั้น (เช่น "ถ้า Request เป็น POST /pay ให้ตอบ 200")
3. **Predicate** คือเงื่อนไขที่ใช้เลือก Stub (match URL, Method, Headers, Body Content)

```json
{
  "port": 4545,
  "protocol": "http",
  "stubs": [
    {
      "predicates": [
        { "equals": { "method": "POST", "path": "/pay", "headers": { "X-Scenario": "timeout" } } }
      ],
      "responses": [
        {
          "is": { "statusCode": 200, "body": { "status": "success" } },
          "_behaviors": { "wait": 10000 }
        }
      ]
    },
    {
      "predicates": [
        { "equals": { "method": "POST", "path": "/pay" } }
      ],
      "responses": [
        {
          "is": {
            "statusCode": 200,
            "headers": { "Content-Type": "application/json" },
            "body": { "transactionId": "txn_123", "status": "success" }
          }
        }
      ]
    }
  ]
}
```

> **วิธีใช้ตัวอย่างข้างบน:** ส่ง JSON นี้ด้วย `POST http://localhost:2525/imposters` (Mountebank รันที่ management port 2525 และ Imposter เปิดที่ port 4545) Mountebank เลือก Stub แรกที่ Predicate Match เสมอ จึงต้องวาง Stub ที่เฉพาะเจาะจงกว่า (ที่นี่คือ Header `X-Scenario: timeout` ซึ่งจำลอง Payment Timeout 10 วินาที) ไว้ก่อน Stub ทั่วไป ถ้าต้องการให้ Request เดียวกันได้ Response ต่างกันตามลำดับ ให้ใส่หลาย Response ใน Stub เดียว Mountebank จะวนใช้ตามลำดับ [source: Mountebank: Predicates and Stubs docs]

---

## ขยายความ (Extend)

### Mountebank vs WireMock vs MockServer: เลือกอะไรเมื่อไหร่

| | Mountebank | WireMock | MockServer |
|---|---|---|---|
| **Language** | Node.js | Java (Standalone JAR) | Java (Standalone JAR) |
| **Protocols** | HTTP, HTTPS, TCP, SMTP (gRPC/GraphQL ผ่าน Community Extension) | HTTP, HTTPS | HTTP, HTTPS |
| **Config API** | REST API (JSON) | REST API + Java DSL | REST API + Java/JS Client |
| **Proxy Recording** | ได้ `proxyOnce` / `proxyAlways` | ได้ Record & Playback | ได้ Forward & Record |
| **State Machine** | ไม่มีในตัว ใช้ลำดับ `responses` ที่วนซ้ำ, `repeat` หรือ `inject` เก็บ State | ได้ Scenarios (limited) | ไม่มีในตัว (ใช้ `times` หรือ Callback) |
| **Latency Injection** | ได้ `wait` behavior | ได้ `withFixedDelay()` | ได้ `delay` ใน Response |
| **Fault Injection** | ได้ `fault` (เช่น `CONNECTION_RESET_BY_PEER`, `RANDOM_DATA_THEN_CLOSE`) | ได้ `withFault()` | ได้ `httpError` (dropConnection, random bytes) |
| **เหมาะเมื่อ** | ต้องเทสหลาย Protocol, Fault Injection ซับซ้อน, CI Pipeline เบา ๆ | ทีม Java, ต้องการ Java DSL, เทส HTTP/HTTPS เป็นหลัก | เทส Microservices ที่มี Dynamic Port, ต้องการ Client Library |
| **ไม่เหมาะเมื่อ** | ทีมไม่มี Node.js runtime ใน CI และไม่ใช้ Docker, ต้องการ Java SDK Integration | ต้องเทส TCP/SMTP | ต้องการ Stateful Behavior ซับซ้อน |

### เมื่อไหร่ควรใช้ Service Virtualization (และเมื่อไหร่ไม่ควร)

**ควรใช้เมื่อ**
- Dependency ยังพัฒนาไม่เสร็จ หรือไม่เสถียรพอให้เทส
- ต้องเทส Failure Scenarios ที่ Dependency จริงทำให้เกิดได้ยาก (Timeout, 5xx, Malformed Response)
- CI/CD ต้องรัน Test ซ้ำ ๆ โดยไม่เสียค่าใช้จ่าย (API ที่คิดเงินต่อ Call)
- ต้องการ Contract Testing: Verify ว่า Request ที่ส่งตรงกับ Spec ของ Dependency

**ไม่ควรใช้เมื่อ**
- Dependency มี Behavior ซับซ้อนที่จำลองไม่ได้ (ML Model, Legacy Mainframe)
- API Contract เปลี่ยนบ่อยจน Maintain Stubs แพงกว่าการรอของจริง
- Dependency มี Rate Limit ที่ไม่กระทบ Test (Free Tier เพียงพอ)

### สิ่งที่ต้องแลก (Trade-offs)

- **Maintenance Cost:** ทุกครั้งที่ API Contract ของ Dependency เปลี่ยน ต้องอัปเดต Stubs ถ้ามี 10 Microservices ใช้ Payment API เดียวกัน ก็ต้องอัปเดต 10 ที่
- **False Confidence:** Stubs ตอบแบบที่คุณ "คิดว่า" Dependency จะตอบ ของจริงอาจตอบต่างออกไป ทำให้ Test ผ่านแต่ Production พัง
- **Complexity:** การตั้ง Mountebank ใน CI Pipeline (Docker, Network, Port Management) เพิ่มความซับซ้อนให้ Infrastructure

### เทคนิค Production: Proxy Recording + Stub

Mountebank มีโหมด `proxyOnce` (ค่า Default) มันจะ Forward Request ไปยัง API จริงครั้งแรก เก็บ Response ไว้ แล้วใช้ Response ที่เก็บไว้ในครั้งต่อ ๆ ไป [source: Mountebank: Proxies docs]

```json
{
 "port": 4545,
 "protocol":"http",
 "stubs": [
    {
     "responses": [
        {
         "proxy": {
           "to":"https://api.real-payment.com",
           "mode":"proxyOnce"
          }
        }
      ]
    }
  ]
}
```

> **ข้อควรระวัง:** `proxyOnce` เหมาะกับ Idempotent API (GET, Read-only) ส่วน POST/PUT ที่มี Side Effect (สร้าง Transaction จริง) มันจะสร้างของจริงในครั้งแรก `proxyAlways` ก็ไม่ใช่ทางออก เพราะ Forward ไป API จริง **ทุกครั้ง** (และ `proxyTransparent` ก็ Forward เช่นกัน) ถ้าไม่อยากให้เกิด Side Effect ให้เขียน Stub ตอบเอง (`is` response) แทน Proxy สำหรับ Mutating Operations

---

## จุดตรวจสอบ (Checkpoint)

> **Quick Check:**
> 1. Mock ในโค้ด (Jest Mock) กับ Service Virtualization (Mountebank) ต่างกันที่อะไร และทำไม Mock ในโค้ดถึงไม่พอสำหรับ Integration Test
> 2. ถ้าใช้ Mountebank `proxyOnce` กับ POST `/create-order` ความเสี่ยงคืออะไร
> 3. Payment API เปลี่ยน `/v1/pay` เป็น `/v2/pay` ถ้าคุณใช้ Mountebank Stubs อยู่ใน 10 Microservices ต้องแก้กี่ที่ และนี่คือ Trade-off อะไรของ Service Virtualization

<details>
<summary>ดูเฉลย (คลิกเพื่อเปิด)</summary>

1. **Mock ในโค้ด** แทนที่ Function Call ทดสอบได้แค่ Logic ไม่ทดสอบ Network Layer (Timeout, Connection Refused, DNS Failure, Serialization) ส่วน **Service Virtualization** สร้าง Server ปลอมที่รับ HTTP Request จริง จึงทดสอบ Network Behavior, Retry Logic, Circuit Breaker และ Timeout Handling ได้ครบในระดับ Integration Test

2. **เสี่ยงสร้าง Order จริง** `proxyOnce` จะ Forward POST ไป API จริงในครั้งแรกและสร้าง Order จริง ถ้า API นั้นไม่ Idempotent (สั่งซื้อของ, หักเงิน) จะเกิด Side Effect ใน Production `proxyAlways` ยิ่งแย่กว่าเพราะ Forward ทุกครั้ง ควรใช้ Stub ที่ตอบเอง (`is`) สำหรับ Write Operations

3. **ต้องแก้ 10 ที่** ทุก Microservice ที่มี Stub ของ Payment API ต้องอัปเดต Path จาก `/v1/pay` เป็น `/v2/pay` นี่คือ **Maintenance Cost** ของ Service Virtualization เพราะ Stubs กระจายอยู่ตาม Microservices ไม่ได้อยู่ที่เดียว วิธีแก้คือใช้ Shared Mountebank Config (Config-as-Code ใน Git Repo กลาง) หรือใช้ Contract Testing (Pact) เพื่อจับ Breaking Change

</details>

---

## สะท้อนคิด (Reflect)

External Dependency ตัวไหนในระบบของคุณที่ "เทสกับของจริงไม่ได้" (เสียเงิน, ยังไม่เสร็จ, ไม่เสถียร) แล้วคุณมั่นใจแค่ไหนว่าโค้ดรับมือ Failure Mode ของมันได้ ไม่ใช่แค่ Happy Path ถ้า CI เขียวทุกวัน อาจแปลว่าคุณยังไม่เคยลองเทสให้มันพัง

---

## หัวข้อที่เกี่ยวข้อง (Related Topics)

- [[02-load-testing|Load Testing: กดดันระบบให้ถึงจุดแตกหัก]]
- [[../Distributed/02-dual-write|Dual Write: เมื่อเขียน 2 ระบบต้องทำอย่างไรให้ Atomic]]
- [[../Networking/03-grpc-vs-rest|gRPC vs REST: Protocol ไหนเหมาะกับ Internal Service]]
- [[../Observability/00-overview|Observability & SRE: การมองเห็นสิ่งที่ซ่อนอยู่ในระบบ]]
- [Mountebank Documentation](https://www.mbtest.dev/docs/gettingStarted)
