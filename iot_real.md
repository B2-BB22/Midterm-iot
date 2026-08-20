# APPLICATIONS OF INTERNET OF THINGS
## Midterm Open-Book 
**Scope:** Week 01–06

> **จุดประสงค์ของเล่มนี้**
>
> - คนที่ไม่เคยอ่าน Lab สามารถอ่านจากคำอธิบายสั้น ๆ แล้วเข้าใจภาพรวม
> - คนที่เรียนมาแล้วสามารถเปิดหา keyword ได้เร็ว
> - ใช้ตอบข้อสอบข้อเขียนโดยเรียบเรียงเป็นประโยคได้
>
> **หลักการ:** Definition → ทำไมต้องใช้ → ทำงานอย่างไร → Flow → ตัวอย่าง → จุดที่ต้องระวัง → Exam Answer
>

---

# 0. วิธีใช้เล่มนี้ตอนสอบ

ถ้าเจอโจทย์ ให้ทำ 4 ขั้น:

### 1) หา Keyword
เช่น `LDR`, `Calibration`, `Four-way Handshake`, `RSSI`, `Queue`

### 2) อ่าน “มันคืออะไร”
เพื่อให้รู้ว่ากำลังพูดถึงอะไร

### 3) อ่าน Flow
เพื่อเอาลำดับไปเขียนตอบ

### 4) ใช้ “แนวตอบข้อเขียน”
เอาไปเรียบเรียงเป็นคำตอบของตัวเอง

---

# SECTION 0: QUICK EXAM INDEX & KEYWORD FINDER
*(เจอ Keyword ในโจทย์ ให้พุ่งมาเปิดตามหัวข้อนี้ทันที)*

| Keyword ในโจทย์ | ไปที่หัวข้อ | หน้านี้พูดถึงอะไรเป็นหลัก? |
| :--- | :--- | :--- |
| `Automatic`, `CPS`, `Kevin Ashton` | **1.1 – 1.4** | แยกความแตกต่างระหว่าง Auto vs IoT vs CPS |
| `Physical to Digital`, `Signal Conditioning`, `ADC` | **2.1 – 2.4** | การแปลงสัญญาณกายภาพ และการคำนวณ Bit/Level |
| `LDR`, `Voltage Divider`, `Calibration`, `Error` | **3.1 – 3.4** | คำนวณ/อธิบาย LDR, การหา Calibration Equation |
| `PN Junction`, `Forward Bias`, `Bandgap`, `Active Sensing` | **4.1 – 4.4** | LED/Photodiode, การเกิดแสง, RGB Optical Fingerprint |
| `Scan`, `Auth`, `Association`, `4-Way Handshake`, `DHCP` | **5.1 – 5.5** | ลำดับการต่อ Wi-Fi, ปัญหา Password ผิด, CONNECTED vs GOT_IP |
| `SoftAP`, `Beacon`, `DTIM`, `RSSI`, `Throughput` | **6.1 – 6.4** | ESP32 เป็น AP, RSSI ไม่ใช่ระยะทาง, Piecewise Model |
| `FreeRTOS`, `Task`, `Queue`, `Mutex`, `Stack High Water` | **7.1 – 7.3** | การแยก Task, ส่งข้อมูลด้วย Queue, ป้องกันด้วย Mutex |

---

# WEEK 01: INTRODUCTION TO IoT & ARCHITECTURE

## 1.1 IoT vs Automatic System vs CPS

**ข้อแตกต่างสำคัญ:**
*   **Automatic System:** ทำงานตามเงื่อนไขที่ตั้งไว้ภายในตัวมันเอง ไม่จำเป็นต้องเชื่อมต่อ Network (เช่น กาน้ำร้อนตัดไฟเมื่อเดือด)
*   **IoT (Internet of Things):** เน้น **"การเชื่อมต่อและแลกเปลี่ยนข้อมูล"** ผ่าน Network เพื่อนำข้อมูลไปประมวลผลบน Cloud/App หรือรับคำสั่งกลับมา
*   **CPS (Cyber-Physical System):** เน้น **"Closed-loop Control"** การคำนวณทาง Digital ควบคุมกระบวนการทางกายภาพ Real-time อย่างใกล้ชิด

⚠️ **จุดที่มักตอบผิด (Common Pitfalls):**
*   ❌ *ผิด:* ระบบที่ทำงานอัตโนมัติได้คือระบบ IoT ทั้งหมด
*   ✅ *ถูก:* Automatic ไม่เท่ากับ IoT ระบบจะเป็น IoT เมื่อมีการส่งผ่านข้อมูลผ่าน Network เท่านั้น

✍️ **Exam Answer Builder (โจทย์: อธิบายความแตกต่างระหว่าง Automatic และ IoT)**
> ระบบ Automatic คือระบบที่ [ทำงานตามเงื่อนไขที่กำหนดไว้โดยไม่ต้องเชื่อมต่อ Network] เช่น [การตัดไฟอัตโนมัติ] ในขณะที่ IoT คือระบบที่ [มีการรับข้อมูลจาก Sensor แล้วส่งผ่าน Network/Internet ไปประมวลผล และสามารถส่งคำสั่งกลับมาควบคุม Actuator ได้] ดังนั้นจุดต่างสำคัญคือ [การเชื่อมต่อและแลกเปลี่ยนข้อมูลผ่านระบบเครือข่าย]

---

# 1. WEEK 01 — INTRODUCTION TO IoT

## 1.1 IoT คืออะไร?

**Internet of Things (IoT)** คือแนวคิดที่ทำให้อุปกรณ์หรือสิ่งของในโลกจริงสามารถเชื่อมต่อกับระบบเครือข่าย แลกเปลี่ยนข้อมูล และนำข้อมูลไปประมวลผลหรือใช้ควบคุมระบบได้

แนวคิดของ IoT เชื่อม:

```text
Physical World
      ↕
Sensor / Actuator
      ↕
Digital Data
      ↕
Network / Internet
      ↕
Processing / Cloud
      ↕
Application / User
```

ในเอกสารรายวิชาระบุแนวคิดของ Kevin Ashton ว่า Sensor สามารถเชื่อม “สิ่งของในโลกจริง” เข้ากับ Internet และข้อมูลดิจิทัลได้

### ตัวอย่าง

**Smart Home**

```text
Temperature Sensor
       ↓
      ESP32
       ↓
      Wi-Fi
       ↓
 Server / Application
       ↓
  User sees data
       ↓
   Control AC
```

### เขียนตอบข้อสอบได้ว่า

> IoT คือระบบที่เชื่อมอุปกรณ์หรือสิ่งของในโลกจริงเข้ากับเครือข่าย โดยใช้ Sensor รับข้อมูลจาก Physical World แล้วแปลงเป็นข้อมูลดิจิทัลเพื่อประมวลผลและสื่อสารไปยังระบบอื่น เช่น Server, Cloud หรือ Application และอาจส่งคำสั่งกลับไปควบคุม Actuator ได้

---

# 2. INTERNET คืออะไร?

Internet ไม่ได้หมายถึงแค่ Wi-Fi

Internet คือ **Network of Networks** หรือเครือข่ายจำนวนมากที่เชื่อมต่อกัน

สิ่งสำคัญคือ:

- Medium — สื่อกลาง เช่น สาย, Radio, Fiber
- Network Architecture — รูปแบบการเชื่อมต่อ
- Protocol — กติกาการสื่อสาร
- Addressing — ระบุตัวอุปกรณ์
- Routing — หาเส้นทางไปปลายทาง

---

# 3. Automatic System vs IoT

## Automatic System

ระบบที่ทำงานอัตโนมัติตามเงื่อนไขที่กำหนด

ตัวอย่าง:

```text
Temperature > 30°C
       ↓
เปิดพัดลม
```

ระบบนี้อาจทำงานอยู่ภายในเครื่องเองโดยไม่ต้องมี Internet

## IoT

มีองค์ประกอบของ Network / Communication และสามารถส่งข้อมูลหรือรับคำสั่งจากระบบอื่นได้

```text
Temperature Sensor
       ↓
MCU
       ↓
Wi-Fi
       ↓
Cloud
       ↓
User
```

### จุดสำคัญ

> **Automatic ไม่ได้แปลว่า IoT เสมอไป**

ระบบ IoT สามารถเป็น Automatic ได้ แต่จุดเด่นของ IoT คือ **การเชื่อมต่อและแลกเปลี่ยนข้อมูลระหว่างอุปกรณ์/ระบบ**

---

# 4. CPS และ IoT

**Cyber-Physical System (CPS)** คือระบบที่เชื่อมโลกจริงกับระบบคอมพิวเตอร์เพื่อรับรู้ ประมวลผล และควบคุม

ตัวอย่าง:

```text
Physical Machine
      ↓ Sensor
Computer / Controller
      ↓ Decision
Actuator
      ↓
Physical Machine
```

IoT และ CPS มีแนวคิดที่เกี่ยวข้องกัน เพราะทั้งคู่เชื่อม Physical World กับ Digital / Computing System

---

# 5. IoT BASIC ARCHITECTURE

มองระบบง่ายที่สุดเป็น:

```text
[Physical World]
      ↓
[Sensor]
      ↓
[Edge / MCU]
      ↓
[Network]
      ↓
[Server / Cloud]
      ↓
[Application]
      ↓
[User / Actuator]
```

## หน้าที่แต่ละส่วน

### Sensor
รับข้อมูลจากโลกจริง

### MCU / Edge
อ่าน Sensor และประมวลผลเบื้องต้น

### Network
ส่งข้อมูล

### Server / Cloud
เก็บ/ประมวลผลข้อมูล

### Application
แสดงผลหรือให้ผู้ใช้สั่งงาน

### Actuator
เปลี่ยนคำสั่งดิจิทัลกลับไปเป็นการกระทำในโลกจริง

---

# 6. PHYSICAL → ELECTRICAL → DIGITAL

นี่เป็น Flow สำคัญมากของ IoT

```text
Physical Quantity
      ↓
Sensor / Transducer
      ↓
Electrical Signal
      ↓
Signal Conditioning
      ↓
ADC
      ↓
Digital Data
      ↓
MCU / Processing
      ↓
Communication
```

## ตัวอย่างจาก PDF

### Thermistor

```text
Temperature
    ↓
Resistance
    ↓
Voltage
    ↓
ADC
    ↓
Digital Value
```

### Photodiode

```text
Light
 ↓
Current
 ↓
ADC / Circuit
 ↓
Digital Value
```

### Hall Sensor

```text
Magnetic Field
      ↓
Voltage
      ↓
ADC
```

---

# 7. SENSOR คืออะไร?

**Sensor** คืออุปกรณ์ที่ใช้รับรู้หรือวัด Physical Quantity แล้วเปลี่ยนเป็นสัญญาณที่สามารถนำไปประมวลผลได้

| Sensor | สิ่งที่วัด |
|---|---|
| Thermistor | Temperature |
| LDR | Light |
| Hall Sensor | Magnetic Field |
| Accelerometer | Acceleration |
| Photodiode | Light |

### จำง่าย

> Sensor = “รับรู้สิ่งที่เกิดขึ้น”

---

# 8. TRANSDUCER คืออะไร?

**Transducer** คืออุปกรณ์ที่แปลงพลังงานจากรูปแบบหนึ่งไปเป็นอีกรูปแบบหนึ่ง

## Input Transducer

```text
Physical → Electrical
```

ตัวอย่าง:
- Microphone
- Photodiode
- Piezoelectric Sensor

## Output Transducer

```text
Electrical → Physical
```

ตัวอย่าง:
- Speaker
- LED
- Motor

### Sensor vs Transducer

อย่าจำว่าเหมือนกัน 100%

ให้คิดว่า:

```text
Sensor
= เน้นการตรวจวัด

Transducer
= เน้นการแปลงพลังงาน
```

---

# 9. SIGNAL CONDITIONING

Sensor อาจให้สัญญาณที่:

- อ่อนเกินไป
- มี Noise
- Voltage สูง/ต่ำไม่เหมาะกับ ADC
- ความสัมพันธ์ไม่เป็น Linear

จึงต้องปรับก่อนเข้า ADC

## งานหลัก

### Amplification
ขยายสัญญาณ

### Filtering
ลด Noise

### Level Shifting
ปรับระดับแรงดัน

ตัวอย่าง:

```text
0–5 V
 ↓
0–3.3 V
```

### Linearization
ปรับความสัมพันธ์ของ Sensor ให้เหมาะกับการคำนวณ

---

# 10. ADC

**ADC = Analog-to-Digital Converter**

หน้าที่:

```text
Analog Signal
      ↓
     ADC
      ↓
Digital Number
```

ตัวอย่าง:

```text
Temperature
   ↓
Voltage
   ↓
ADC
   ↓
Digital Value
```

## 10-bit ADC

มีค่าดิจิทัล:

```text
0 – 1023
```

เพราะมี:

```text
2^10 = 1024 levels
```

## ตารางจำ

| ADC | Levels |
|---:|---:|
| 8-bit | 256 |
| 10-bit | 1,024 |
| 12-bit | 4,096 |
| 16-bit | 65,536 |

> Bit มากขึ้น → จำนวนระดับมากขึ้น → แยกค่าที่ใกล้กันได้ละเอียดขึ้น

---

# 11. METADATA

ค่าตัวเลขอย่างเดียวอาจไม่มีความหมายพอ

เช่น:

```text
25.6
```

เราไม่รู้ว่า:

- 25.6 °C ?
- 25.6 lux ?
- วัดเมื่อไร?
- Sensor ตัวไหน?
- อยู่ที่ไหน?

ดังนั้นข้อมูล IoT ควรมี Metadata เช่น:

- Unit
- Timestamp
- Location
- Sensor ID

---

# 12. DIGITAL TWIN

**Digital Twin** = แบบจำลองดิจิทัลของวัตถุหรือระบบจริง

ตัวอย่าง:

```text
Real Motor
    ↓
Sensor Data
    ↓
Digital Model
    ↓
Analysis
    ↓
Control
```

แนวคิด:

> Sensor Data → Digital Model → Analysis → Control

---


# 13. IoTWF — 7 LAYERS

IoT World Forum Reference Model แบ่งระบบออกเป็น 7 ชั้น

```text
L7 Collaboration & Processes
L6 Application
L5 Data Abstraction
L4 Data Accumulation
L3 Edge Computing
L2 Connectivity
L1 Physical Devices & Controllers
```

## อธิบายทีละชั้น

### L1 Physical Devices & Controllers
Sensor, Actuator, Controller

### L2 Connectivity
การเชื่อมต่อและส่งข้อมูล

### L3 Edge Computing
ประมวลผลใกล้กับอุปกรณ์

### L4 Data Accumulation
เก็บข้อมูล

### L5 Data Abstraction
จัดข้อมูลให้อยู่ในรูปที่ระบบสามารถนำไปใช้งาน

### L6 Application
Application / Service

### L7 Collaboration & Processes
ผู้ใช้ กระบวนการ และการนำข้อมูลไปใช้ตัดสินใจ

### แนวตอบ

> IoTWF แบ่งระบบ IoT เป็น 7 Layers ตั้งแต่ Physical Devices ที่รับ/ส่งข้อมูล ไปจนถึง Connectivity, Edge Computing, Data Storage/Abstraction, Application และ Collaboration & Processes เพื่ออธิบายหน้าที่ของระบบแต่ละระดับอย่างเป็นลำดับ

---

## IoT World Forum (IoTWF) 7 Layers

```text
L7: Collaboration & Processes (ผู้ใช้งาน / กระบวนการธุรกิจ)
L6: Application (แอปพลิเคชัน / ซอฟต์แวร์)
L5: Data Abstraction (จัดรูปแบบข้อมูลให้พร้อมใช้)
L4: Data Accumulation (การเก็บสะสมข้อมูล / DB)
L3: Edge Computing (การประมวลผลระดับขอบเครือข่าย / แปลง Data เป็น Information)
L2: Connectivity (การส่งผ่านข้อมูล / Routing / Switch)
L1: Physical Devices & Controllers (Sensor / Actuator / MCU)

```

🧠 **ทำไมต้องมี 7 ชั้น?**

> เพื่อแบ่งหน้าที่ของระบบที่มีความซับซ้อนให้ชัดเจน ช่วยให้การออกแบบและแก้ปัญหาเป็นระบบ ตั้งแต่ระดับอุปกรณ์กายภาพไปจนถึงผู้ใช้งาน

---

# 14. IoT NETWORK TECHNOLOGIES

## Wi-Fi

จุดเด่น:
- Bandwidth สูง
- ใช้ในระบบที่ต้องการข้อมูลมาก
- เหมาะกับ Smart Home / Real-time Application

## BLE

จุดเด่น:

```text
ระยะใกล้
+
ประหยัดพลังงาน
+
ข้อมูลไม่มาก
```

เหมาะกับ Wearable / Fitness Tracker / Smart Device

## ZigBee

จุดเด่น:

```text
Low Power
+
Mesh
+
Smart Home / Building
```

## NFC

จุดเด่น:

```text
ระยะใกล้มาก
Tap-to-Interact
```

เหมาะกับ ID, Token, Payment

## LoRaWAN

เน้น:

```text
ระยะไกล
+
พลังงานต่ำ
+
ข้อมูลไม่มาก
```

---

# 15. APPLICATION PROTOCOLS

| Protocol | แนวคิด | เหมาะกับ |
|---|---|---|
| HTTP/HTTPS | Web / REST | Cloud / Gateway |
| CoAP | Lightweight / UDP | Sensor / IoT |
| MQTT | Publish / Subscribe / Broker | Telemetry / IoT |
| AMQP | Queue / Routing / Reliability | Enterprise |
| XMPP | Real-time / 2-way / Presence | Real-time IoT |


| Protocol | Transport | Architecture | จุดเด่น / เหมาะกับ |
| --- | --- | --- | --- |
| **MQTT** | TCP | Publish / Subscribe (Broker) | Lightweight, Bandwidth ต่ำ, ใช้กับ Telemetry/IoT |
| **CoAP** | UDP | Request / Response | Lightweight มาก, เหมาะกับอุปกรณ์ขนาดเล็ก resource ต่ำ |
| **HTTP** | TCP | Request / Response | Overhead สูง, เหมาะกับ REST API / Web / Gateway |
| **AMQP** | TCP | Queue / Routing | Reliability สูง, เน้นงาน Enterprise Messaging |

⚠️ **จุดที่มักตอบผิด:**

* ❌ *ผิด:* MQTT ส่งข้อมูลหา Client โดยตรง
* ✅ *ถูก:* MQTT ต้องส่งผ่านตัวกลางที่เรียกว่า **Broker** เสมอ (Publisher → Broker → Subscriber)

---

## MQTT

มี 3 คำที่ต้องจำ:

```text
Publisher
     ↓
   Broker
     ↓
Subscriber
```

MQTT เหมาะกับ IoT เพราะมีน้ำหนักเบาและใช้รูปแบบ Publish/Subscribe

## AMQP

เน้น:

```text
Queue
+
Routing
+
Reliability
+
Enterprise
```

## XMPP

เน้น:

```text
Real-time
+
Bidirectional
+
Presence
```

---

# 16. IPv4 / IPv6 / GATEWAY

## IPv4

```text
32-bit
```

จำนวน Address จำกัด

## IPv6

```text
128-bit
```

มี Address จำนวนมหาศาล เหมาะกับ Network ที่มีอุปกรณ์จำนวนมาก

เทคโนโลยีที่เกี่ยวข้องกับ IoT:

- IPv6
- 6LoWPAN
- RPL

## Gateway

อุปกรณ์ IoT จำนวนมากไม่ได้เชื่อม Internet โดยตรง

อาจใช้:

```text
IoT Device
     ↓
 Gateway
     ↓
Internet / Cloud
```

Gateway สามารถช่วย:
- เชื่อม Network ต่างชนิด
- แปลง Protocol
- รวมข้อมูล
- เป็นตัวกลางด้าน Security

---

# 17. WEEK 03 — SIGNAL INTEGRITY

> Week 02 และ Week 03 ใน Repository แยกเนื้อหา Sensor/Transducer และ Physical → Electrical → Digital / Signal Integrity / LDR Calibration ออกเป็นหัวข้อย่อย ดังนั้นในเล่มนี้รวมเป็นบทเดียวเพื่อให้อ่านต่อเนื่อง

## Signal Integrity คืออะไร?

คือการรักษาคุณภาพของสัญญาณตั้งแต่ต้นทางถึงปลายทาง เพื่อให้ข้อมูลไม่ผิดเพี้ยน

## ปัญหา 4 อย่าง

### 1. Noise

สัญญาณรบกวนจาก:
- Motor
- Relay
- AC
- Switching Power Supply

ผล:

```text
ADC แกว่ง
→ อ่านค่าผิด
```

แก้:
- Filter
- Capacitor
- Shielded Cable
- แยก Signal กับ Power

### 2. Ground Loop

Ground หลายจุดมีศักย์ต่างกัน ทำให้เกิดกระแสไหลวน

ผล:
- Noise
- Analog Signal เพี้ยน

แก้:
- Single-point Grounding
- Isolation

### 3. Voltage Drop

แรงดันตกตามความต้านทานของสาย โดยเฉพาะสายยาว

ผล:
- Sensor ทำงานผิดช่วง
- Signal เพี้ยน

แก้:
- ลดความยาวสาย
- ใช้สายใหญ่ขึ้น

### 4. Crosstalk

สัญญาณจากสายหนึ่งรบกวนอีกสายหนึ่ง

แก้:
- เพิ่มระยะห่าง
- Twisted Pair
- Shielding

---

# 18. AMBIENT LIGHT NOISE

ในการวัดแสงจริงอาจมีแสงรบกวนจากสภาพแวดล้อม เช่น หลอดไฟที่มีการเปลี่ยนแปลงตามไฟ AC

ผล:

```text
Noise
 ↓
ADC Value แกว่ง
```

สามารถใช้การประมวลผลทางสถิติ เช่น:

- Mean
- Trimmed Mean
- Standard Deviation (SD)

เพื่อช่วยประเมิน Signal และ Noise

---

# 19. WEEK 03 — LDR

## LDR คืออะไร?

**LDR = Light Dependent Resistor**

เป็นตัวต้านทานที่ค่าความต้านทานเปลี่ยนตามแสง

ดังนั้นมันไม่ได้ให้ค่า “Lux” ออกมาโดยตรง

มันให้:

```text
Light
 ↓
Resistance Change
 ↓
Voltage Change
 ↓
ADC Value
```

---

# 20. VOLTAGE DIVIDER

LDR เป็นตัวต้านทาน จึงสามารถใช้ Voltage Divider เพื่อเปลี่ยนการเปลี่ยนแปลงของ Resistance ให้เป็น Voltage ที่ ADC อ่านได้

ภาพแนวคิด:

```text
Vcc
 |
[R]
 |
 +------→ Vout → ADC
 |
[LDR]
 |
GND
```

หลักสำคัญ:

> ADC อ่าน **แรงดัน Vout** ไม่ได้อ่าน Resistance โดยตรง

ดังนั้น LDR → Resistance Change → Voltage Divider → Vout → ADC

---

# 21. CALIBRATION คืออะไร?

**Calibration** คือการสร้างความสัมพันธ์ระหว่างค่าที่ Sensor อ่านได้กับค่า Reference ที่รู้ค่าอยู่แล้ว

ตัวอย่าง LDR:

```text
ADC Value
   ↕
Reference Light Value
```

## ทำไมต้อง Calibration?

เพราะค่า ADC ไม่ได้บอก Physical Quantity ที่ต้องการโดยตรง

เช่น:

```text
ADC = 732
```

ยังไม่รู้ว่าเป็นกี่ Lux

จึงต้องสร้าง Model:

```text
ADC → Calibration Equation → Estimated Lux
```

---

# 22. CALIBRATION WORKFLOW

นี่คือ Flow ที่ควรจำ:

```text
1. กำหนด Reference
        ↓
2. วัด Sensor / ADC
        ↓
3. เก็บคู่ข้อมูล
        ↓
4. Plot Scatter
        ↓
5. Fit Model / Trendline
        ↓
6. ได้ Calibration Equation
        ↓
7. ทดสอบกับข้อมูลใหม่
        ↓
8. ประเมิน Error
```

## ข้อมูลคู่

เช่น:

```text
(ADC, Reference)
```

---

# 23. LINEAR CALIBRATION

ถ้าความสัมพันธ์ใกล้เคียงเส้นตรง ใช้:

```text
y = ax + b
```

โดยทั่วไป:

- `x` = Sensor / ADC Value
- `y` = Reference / ค่าที่ต้องการประมาณ
- `a` = Slope
- `b` = Intercept

## ตัวอย่างแนวคิด

ถ้า Calibration ได้:

```text
Lux = 0.5(ADC) + 10
```

เมื่อ:

```text
ADC = 100
```

ก็แทนค่า:

```text
Lux = 0.5(100) + 10
     = 60
```

> **หมายเหตุ:** ตัวเลขนี้เป็นตัวอย่างเพื่ออธิบายวิธีใช้สมการ ไม่ใช่ค่าคงที่ของ LDR ใน Lab

---

# 24. ERROR

เมื่อทดสอบ Calibration:

```text
Error = Measured - Reference
```

Percent Error:

```text
%Error =
|Measured - Reference|
--------------------- × 100
      |Reference|
```

เป้าหมายของ Calibration:

```text
Error ต่ำ
→ Model ใช้งานได้ดีขึ้น
```

---

# 25. WEEK 04 — LED

## 25.1 PN Junction

LED เป็น Semiconductor ที่เกี่ยวข้องกับ PN Junction

เมื่อ P-type และ N-type มาประกบกัน จะเกิด:

```text
Depletion Region
+
Barrier Potential
```

บริเวณ Depletion Region มีพาหะไฟฟ้าน้อยและเกิดสนามไฟฟ้าภายใน

---

# 26. LED EMISSION

เมื่อ LED ได้รับ **Forward Bias**:

```text
P → Positive
N → Negative
```

Electron จาก N เคลื่อนเข้าหา Hole ฝั่ง P

เกิด:

```text
Electron-Hole Recombination
          ↓
       Photon
          ↓
         Light
```

แรงดัน Forward Voltage ขึ้นกับชนิด Semiconductor; เอกสารยกตัวอย่างประมาณ `1.8–3.2 V`

---

# 27. BANDGAP กับสี LED

ความสัมพันธ์ที่ควรเข้าใจ:

```text
Bandgap Energy ↑
       ↓
Photon Energy ↑
       ↓
Wavelength ↓
```

ตามตัวอย่างในเอกสาร:

### Red

```text
Bandgap แคบ
→ Wavelength ยาว
→ Energy ต่ำ
```

### Blue

```text
Bandgap กว้าง
→ Wavelength สั้น
→ Energy สูง
```

---

# 28. LED เป็น SENSOR ได้อย่างไร?

ปกติ LED ทำหน้าที่:

```text
Electrical → Light
```

แต่ LED สามารถนำมาใช้ตรวจจับแสงได้:

```text
Light
  ↓
PN Junction
  ↓
Electrical Signal
  ↓
ADC
```

เมื่อ Photon ตกกระทบบริเวณ PN Junction สามารถทำให้เกิด Electron-Hole Pair และเกิดสัญญาณไฟฟ้าที่นำไปวัดได้

---

# 29. PHOTODIODE

Photodiode เป็น PN device ที่ใช้ตรวจจับแสง

Flow:

```text
Photon
 ↓
Electron-Hole Pair
 ↓
Depletion Region แยกประจุ
 ↓
Electrical Signal
```

### จำคู่กัน

```text
LED
Electrical → Light

Photodiode
Light → Electrical
```

---

# 30. ACTIVE SENSING

Active Sensing ไม่ได้รอรับข้อมูลจากสิ่งแวดล้อมอย่างเดียว

ระบบจะ:

```text
ควบคุมภาคส่ง
      ↓
ปล่อยแสง / สัญญาณ
      ↓
รับผลกลับ
      ↓
วัดด้วย Sensor
```

แนวคิด:

> “ฉันสร้างสิ่งกระตุ้นเอง แล้วดูว่าระบบตอบสนองอย่างไร”

---

# 31. RGB COLOR SENSING

ใช้ LED สี:

```text
R
G
B
```

เป็นตัวรับแสง และต่อแต่ละดวงเข้ากับ ADC คนละช่อง

จากนั้นเปรียบเทียบค่าที่อ่านได้

### ตัวอย่าง

```text
R สูง
G ต่ำ
B ต่ำ
→ สีแดง
```

```text
R สูง
G สูงใกล้กัน
B ต่ำ
→ สีเหลือง
```

ค่าของ R/G/B รวมกันสามารถใช้เป็น **Optical Fingerprint** ของสีได้

---

# 32. COLOR SENSING FLOW

```text
RGB LED
   ↓
รับแสง
   ↓
R / G / B
   ↓
ADC
   ↓
Mean / SD / Threshold
   ↓
Compare
   ↓
Color Classification
```

---

# 33. COLOR-BASED CONTROL

ข้อมูลสีสามารถใช้ควบคุมระบบได้

ตัวอย่าง Logic:

```text
Green → เลี้ยวซ้าย
Red   → เลี้ยวขวา
Blue  → หยุด
```

ดังนั้น:

```text
Physical World
      ↓
Color Sensor
      ↓
Digital Data
      ↓
Decision
      ↓
Motor / Actuator
      ↓
Physical World
```

นี่แสดงแนวคิด **Closed-loop / Cyber-Physical System**

---

# 34. WEEK 05 — ESP32 WI-FI

## 34.1 ESP32 STA

**STA = Station**

ในโหมดนี้ ESP32 เป็น Client:

```text
ESP32 (STA)
     ↓
Access Point
     ↓
Router / Network
```

---

# 35. ESP32 AP / SoftAP

ใน SoftAP:

```text
ESP32
  =
Access Point
```

Client สามารถเข้ามาเชื่อมต่อกับ ESP32

```text
ESP32 SoftAP
   /      \
Client A  Client B
```

### จำ

```text
STA
= ESP32 ต่อ Wi-Fi

SoftAP
= ESP32 สร้าง Wi-Fi ให้คนอื่นต่อ
```

---

# 36. WI-FI CONNECTION FLOW

นี่เป็นหนึ่งใน Flow ที่สำคัญที่สุด:

```text
SCAN
  ↓
AUTHENTICATION
  ↓
ASSOCIATION
  ↓
FOUR-WAY HANDSHAKE
  ↓
WIFI_EVENT_STA_CONNECTED
  ↓
DHCP
  ↓
IP_EVENT_STA_GOT_IP
```

**อย่าจำแค่ชื่อ ให้เข้าใจว่าทำไมต้องมีแต่ละขั้น**

---

# 37. SCAN

ESP32 ต้องรู้ก่อนว่า AP ไหนอยู่ใกล้

Scan สามารถพบข้อมูล เช่น:

- SSID
- BSSID
- Channel
- RSSI
- Security

## Active Scan

```text
ESP32 → Probe Request
AP → Probe Response
```

## Passive Scan

ESP32 รอฟัง:

```text
AP → Beacon
```

### จำ

```text
Active = เราถาม
Passive = เรารอฟัง
```

---

# 38. ESP32 2.4 GHz

สำหรับ ESP32 รุ่นที่เอกสารกล่าวถึง เช่น WROOM-32:

```text
Wi-Fi 2.4 GHz
```

ถ้า Router เปิดเฉพาะ 5 GHz และอุปกรณ์ไม่รองรับ:

```text
ESP32
 ↓ Scan
ไม่พบ AP
 ↓
WIFI_REASON_NO_AP_FOUND
```

ดังนั้น “Wi-Fi เปิดอยู่” ไม่ได้แปลว่า ESP32 จะมองเห็นเสมอ ต้องอยู่ในความถี่ที่รองรับด้วย

---

# 39. HIDDEN SSID

ถ้า AP ซ่อน SSID อาจไม่พบจาก Scan แบบปกติ

เอกสารแนะนำแนวทาง:

```text
scan_method = WIFI_ALL_CHANNEL_SCAN
show_hidden = true
```

เพื่อให้ Scan ครอบคลุม Hidden SSID

---

# 40. AUTHENTICATION PHASE

จุดที่คนชอบตอบผิด:

> **Authentication Phase ไม่ใช่ขั้นตอนตรวจ Password Wi-Fi จริง ๆ**

ใน WPA2/WPA3 ขั้นนี้โดยทั่วไปเป็น Open System Authentication

ภาพรวม:

```text
Scan
 ↓
Authentication
 ↓
Association
 ↓
Four-way Handshake
        ↑
 Security / Password จริง
```

### จำง่าย

> Auth = ขอผ่านขั้น Link Authentication  
> Four-way = ตรวจสอบ Security Key / สร้าง Key

---

# 41. AUTH TIMEOUT vs AUTH FAIL

### AUTH_EXPIRE

AP ไม่ตอบภายในเวลาที่กำหนด

```text
ESP32 → Auth Request
      X
   ไม่มี Response
      ↓
AUTH_EXPIRE
```

Reason Code ใน PDF:

```text
WIFI_REASON_AUTH_EXPIRE = 2
```

### AUTH_FAIL

AP ตอบกลับแต่การ Authentication ไม่ผ่าน

```text
Auth Request
     ↓
AP ตอบ
     ↓
Fail
```

Reason Code ที่เอกสารรวบรวม:

```text
WIFI_REASON_AUTH_FAIL
```

### จำ

```text
EXPIRE = Timeout
FAIL   = มีคำตอบ แต่ไม่ผ่าน
```

---

# 42. ASSOCIATION

หลัง Authentication ผ่าน ESP32 ขอเข้าเป็น Station ของ AP

```text
Authentication
      ↓
Association Request
      ↓
Association Response
      ↓
Association Success
      ↓
AID
```

## AID

**Association ID** = หมายเลขที่ AP ใช้ระบุ Station หลัง Association

---

# 43. FOUR-WAY HANDSHAKE

หลัง Association ยังไม่ได้หมายความว่า Secure Connection พร้อม

ต้องทำ:

```text
Four-way Handshake
```

หน้าที่สำคัญ:

1. ตรวจว่าทั้งสองฝั่งมี Key ที่สอดคล้องกัน
2. สร้าง/ติดตั้ง Encryption Keys
3. ใช้ EAPOL-Key Frames

---

# 44. KEY ที่ควรรู้

## PMK — Pairwise Master Key

เกิดจากข้อมูลที่เกี่ยวข้องกับ:

```text
Wi-Fi Passphrase + SSID
```

เอกสารระบุการใช้ PBKDF2 ในการคำนวณ PMK

## ANonce

Random value ที่ AP สร้าง

```text
AP → ESP32
```

## SNonce

Random value ที่ ESP32 สร้าง

```text
ESP32
```

หลังได้รับ ANonce

## PTK

Key สำหรับการเข้ารหัสข้อมูลแบบ Unicast

เกี่ยวข้องกับ:

```text
PMK
+
ANonce
+
SNonce
+
MAC Addresses
```

## GTK

Key สำหรับข้อมูล Group / Broadcast / Multicast ในบริบทของ WPA

## MIC

ใช้ตรวจความถูกต้องของ Message

---

# 45. FOUR-WAY HANDSHAKE แบบเข้าใจง่าย

```text
AP                          ESP32
 |                            |
 | 1/4: ANonce                |
 |--------------------------->|
 |                            |
 |          สร้าง SNonce      |
 |          คำนวณ PTK         |
 |                            |
 | 2/4: SNonce + MIC          |
 |<---------------------------|
 |                            |
 | ตรวจสอบ MIC / PTK          |
 |                            |
 | 3/4: GTK + MIC             |
 |--------------------------->|
 |                            |
 | ติดตั้ง PTK + GTK          |
 |                            |
 | 4/4: Confirm               |
 |<---------------------------|
 |                            |
 Secure Wi-Fi Link
```

ไม่จำเป็นต้องจำรายละเอียดทุก Byte แต่ต้องเข้าใจ **ลำดับและหน้าที่**

---

# 46. PASSWORD ผิดเกิดอะไรขึ้น?

นี่เป็นจุดที่ควรจำมาก

```text
Password ผิด
      ↓
PMK ของ ESP32 ≠ PMK ของ AP
      ↓
PTK ไม่ตรง
      ↓
MIC ไม่ตรง
      ↓
ตรวจสอบไม่ผ่าน
      ↓
Disconnect
```

ดังนั้น:

> Password จริงไม่ได้ถูกส่งผ่านอากาศตรง ๆ เพื่อให้อีกฝั่งเอาไปเปรียบเทียบ แต่ถูกใช้เป็นส่วนหนึ่งของกระบวนการสร้าง Key และผลลัพธ์ถูกใช้ตรวจสอบความถูกต้องของ Handshake

---

# 47. HANDSHAKE TIMEOUT

ถ้ารอ EAPOL message แล้วไม่มา:

```text
Handshake
   ↓
รอ
   ↓
Timeout
   ↓
Disconnect
```

ใน PDF มี Reason เช่น:

```text
WIFI_REASON_HANDSHAKE_TIMEOUT = 15
WIFI_REASON_4WAY_HANDSHAKE_TIMEOUT = 204
```

---

# 48. WIFI_EVENT vs IP_EVENT

ต้องแยก 2 ระดับ

## WIFI_EVENT

เกี่ยวกับ Wi-Fi Link

ตัวอย่าง:

```text
WIFI_EVENT_STA_CONNECTED
```

หมายถึง Wi-Fi Link และ Security ระดับ Link พร้อมแล้ว

## IP_EVENT

เกี่ยวกับ IP Network

ตัวอย่าง:

```text
IP_EVENT_STA_GOT_IP
```

หมายถึง ESP32 ได้ IP จาก DHCP แล้ว

### จำเป็นประโยค

> `CONNECTED ≠ Internet Ready`

ต้องรอ:

```text
GOT_IP
```

---

# 49. DHCP

หลัง Wi-Fi Connected แล้ว ESP32 ยังต้องมี IP

ภาพรวม:

```text
DHCP Discover
      ↓
DHCP Offer
      ↓
DHCP Request
      ↓
DHCP ACK
      ↓
IP Address
```

ข้อมูลที่เกี่ยวข้อง เช่น:

- IP Address
- Netmask
- Gateway

Flow:

```text
WIFI_EVENT_STA_CONNECTED
        ↓
       DHCP
        ↓
   IP Address
        ↓
IP_EVENT_STA_GOT_IP
```

---

# 50. DISCONNECT REASON TABLE

| Reason | Phase | ความหมาย |
|---|---|---|
| `WIFI_REASON_AUTH_EXPIRE` | Auth | Auth Timeout |
| `WIFI_REASON_AUTH_FAIL` | Auth / Security | Auth Fail / ปัญหา Key |
| `WIFI_REASON_ASSOC_EXPIRE` | Association | Association Timeout |
| `WIFI_REASON_ASSOC_FAIL` | Association | AP ปฏิเสธ |
| `WIFI_REASON_HANDSHAKE_TIMEOUT` | Handshake | Handshake Timeout |
| `WIFI_REASON_4WAY_HANDSHAKE_TIMEOUT` | Handshake | 4-way Timeout |
| `WIFI_REASON_NO_AP_FOUND` | Scan | หา AP ไม่เจอ (SSID พิมพ์ผิด หรือ AP เป็น 5GHz แต่ ESP32 รองรับแค่ 2.4GHz) |
| `WIFI_REASON_CONNECTION_FAIL` | Connection | Driver สร้าง Connection ไม่สำเร็จ |

---

# 51. WEEK 06 — SOFTAP

## SoftAP คืออะไร?

**SoftAP = Software-enabled Access Point**

ESP32 ทำหน้าที่เป็น Access Point

```text
ESP32
 ├── สร้าง SSID
 ├── กระจาย Wi-Fi
 └── รับ Client
```

---

# 52. BEACON FRAME

Access Point ส่ง Beacon ออกมาเป็นระยะ

หน้าที่คือประกาศว่า:

> “มี Wi-Fi Network นี้อยู่”

ข้อมูลสำคัญ เช่น:
- SSID
- Network Capabilities

## Beacon Interval

ช่วงเวลาระหว่าง Beacon แต่ละตัว

เอกสารระบุค่าปกติ:

```text
100 TU ≈ 102.4 ms
```

---

# 53. DTIM

**DTIM = Delivery Traffic Indication Message**

เกี่ยวข้องกับ Client ที่อยู่ใน Power Save Mode

ใช้บอกว่า AP มี:

- Broadcast
- Multicast

ที่ Client ควรตื่นขึ้นมารับหรือไม่

---

# 54. DHCP SERVER ใน SOFTAP

เมื่อ ESP32 เป็น AP มันสามารถทำหน้าที่เป็น DHCP Server ให้ Client

```text
Client
  ↓ ขอ IP
ESP32 SoftAP
  ↓
DHCP Server
  ↓
แจก IP
```

## IP Lease Pool

คือช่วง IP ที่ DHCP Server สามารถแจกให้ Client

---

# 55. AID และ CLIENT INFORMATION

เมื่อ Client เชื่อมต่อ SoftAP สามารถติดตามข้อมูล เช่น:

- MAC Address
- AID

**MAC** ใช้ระบุอุปกรณ์

**AID** ใช้ระบุ Station ภายใน Association ของ AP

---

# 56. RSSI

**RSSI = Received Signal Strength Indicator**

ใช้บอกระดับสัญญาณที่อุปกรณ์รับได้

มักแสดงเป็น dBm

ค่ามักเป็นลบ:

```text
-40 dBm
-60 dBm
-80 dBm
```

และ:

```text
-40 > -60 > -80
```

ดังนั้น **ค่าติดลบน้อยกว่า = สัญญาณแรงกว่า**

---

# 57. RSSI ไม่ใช่ระยะทาง

อย่าตอบว่า:

> “RSSI -60 = อยู่ห่าง 60 เมตร”

ผิด

RSSI ได้รับผลจาก:

- Distance
- Walls
- Objects
- Reflection
- Interference
- Environment

ดังนั้น:

```text
RSSI
≠
Distance โดยตรง
```

---

# 58. TX POWER

Tx Power = กำลังส่งของ Wi-Fi

ใน ESP-IDF มี API:

```c
esp_wifi_set_max_tx_power(...)
```

โดยทั่วไป:

```text
Tx Power ↑
   ↓
สัญญาณที่ปลายทางอาจแรงขึ้น
   ↓
RSSI มีแนวโน้มสูงขึ้น
```

แต่ไม่ได้รับประกันว่า Throughput จะเพิ่มเสมอ เพราะยังมี Noise, Interference, Packet Loss และสภาพ Channel

---

# 59. THROUGHPUT

**Throughput** = ปริมาณข้อมูลที่ส่งได้จริงต่อหน่วยเวลา

ต่างจาก RSSI:

```text
RSSI
= ความแรงสัญญาณที่รับได้

Throughput
= ปริมาณข้อมูลที่ส่งสำเร็จต่อเวลา
```

หน่วยเช่น:

```text
Kbps
Mbps
```

---

# 60. SPEED / THROUGHPUT EXPERIMENT

แนวคิด:

```text
เปลี่ยนระยะทาง
      ↓
วัด RSSI
      ↓
วัด Throughput
      ↓
เปรียบเทียบ
```

หรือ:

```text
เปลี่ยน Tx Power
      ↓
วัด RSSI
      ↓
วัด Throughput
```

แนวโน้มทั่วไป:

```text
RSSI ↓
 ↓
Packet Loss ↑
 ↓
Retransmission ↑
 ↓
Effective Throughput ↓
```

---

# 61. PIECEWISE LINEAR MODEL

บางครั้งความสัมพันธ์ระหว่าง RSSI กับ Throughput ไม่ได้เป็นเส้นตรงเดียวตลอดช่วง

จึงแบ่งข้อมูลเป็นช่วง:

```text
ช่วง A
ช่วง B
ช่วง C
```

เพื่อหา:

**Threshold Point**

คือจุดที่สัญญาณลดลงจนเริ่มเกิด Packet Drop หรือ Throughput ตกอย่างชัดเจน

มีประโยชน์กับระบบ Real-time

ภาพแนวคิด:

```text
Throughput
   ▲
   │████████████████
   │                ██
   │                  ██  <-- Drop Point (Threshold)
   │                    █████████
   └──────────────────────────────► RSSI (dBm)
```

---

# 62. FREERTOS

ESP32/ESP-IDF มีงานหลายอย่างเกิดขึ้นพร้อมกัน เช่น:

- Wi-Fi
- TCP/IP
- Sensor
- Application

Wi-Fi และ TCP/IP Network Stack ทำงานแบบ Asynchronous

ปัญหาเกิดเมื่อเอางานที่ใช้เวลานานไปทำใน Wi-Fi Event Handler

เช่น:

```text
อ่าน Sensor
vTaskDelay()
I2C Polling
```

อาจทำให้:

```text
Event Handler Block
       ↓
Wi-Fi Event Loop ติดขัด
       ↓
Network ทำงานไม่ต่อเนื่อง
```

---

# 63. MULTI-TASK ARCHITECTURE

แนวทางแก้คือแยกงานเป็น Task

ตัวอย่าง:

```text
Sensor Task
     ↓
   Queue
     ↓
Network Task
     ↓
Wi-Fi / TCP / HTTP
```

## หลักการ

> หนึ่ง Task รับผิดชอบงานหนึ่งประเภท แล้วใช้ Queue เป็นตัวกลาง

---

# 64. FREE RTOS TASK

Task = หน่วยงานที่ Scheduler สามารถจัดการแยกจาก Task อื่น

ตัวอย่าง:

```text
Task A = อ่าน Sensor
Task B = ประมวลผล
Task C = ส่ง Network
```

ข้อดี:
- แยกหน้าที่
- ลดการ Block กัน
- จัดการงานหลายประเภทได้

---

# 65. QUEUE

**Queue** ใช้ส่งข้อมูลระหว่าง Task

```text
Producer
   ↓
xQueueSend()
   ↓
Queue
   ↓
xQueueReceive()
   ↓
Consumer
```

ตัวอย่าง:

```text
Sensor Task
    ↓
ส่งค่า Sensor
    ↓
Queue
    ↓
Network Task
    ↓
ส่งข้อมูล
```

### จำ

> Queue = **ส่งข้อมูลระหว่าง Task**

---

# 66. MUTEX

Mutex ใช้ป้องกัน Resource ที่หลาย Task ต้องการใช้ร่วมกัน

เช่น:

```text
Task A ─┐
        ├── Shared Data
Task B ─┘
```

ถ้าทั้งสองแก้ข้อมูลพร้อมกันอาจเกิดปัญหา

ใช้:

```text
Mutex
```

เพื่อให้เข้าถึง Resource อย่างเป็นระเบียบ

### จำ

```text
Queue = ส่งข้อมูล
Mutex = ป้องกัน Shared Resource
```

---

# 67. STACK HIGH WATER MARK

แต่ละ Task มี Stack ของตัวเอง

ถ้า Stack ไม่พอ:

```text
Stack Overflow
→ Crash / Undefined Behavior
```

สามารถตรวจสอบด้วย:

```c
uxTaskGetStackHighWaterMark(NULL);
```

High Water Mark ช่วยบอกว่าในช่วงที่ Task ทำงาน เคยเหลือพื้นที่ Stack ต่ำสุดประมาณเท่าไร

```text
เหลือเยอะ → มี Margin
เหลือน้อย → ต้องระวัง
```

---

# 68. SENSOR + NETWORK ARCHITECTURE

ระบบ IoT ที่ดีไม่ควรเอาทุกอย่างไปทำใน Event Handler

ตัวอย่างที่เหมาะกว่า:

```text
┌──────────────┐
│ Sensor Task  │
└──────┬───────┘
       │ data
       ↓
┌──────────────┐
│    Queue     │
└──────┬───────┘
       │
       ↓
┌──────────────┐
│ Network Task │
└──────┬───────┘
       ↓
 Wi-Fi / TCP / HTTP
```

---

# 69. PROXIMITY / SENSOR FUSION

แนวคิดของระบบที่รวมข้อมูลหลายแหล่ง:

```text
RF Information
     +
Sensor Data
     ↓
Processing
     ↓
Decision
```

ตัวอย่าง Application:

- Proximity
- Attendance
- Dashboard
- Device Monitoring

### จุดสำคัญ

RSSI สามารถช่วยบอกสภาพสัญญาณ แต่ไม่ควรตีความเป็น “ระยะทางจริง” โดยตรง เพราะสภาพแวดล้อมมีผล

---

# 70. ตารางเปรียบเทียบที่ควรจำ

## Sensor vs Transducer

| | Sensor | Transducer |
|---|---|---|
| แนวคิด | ตรวจวัด | แปลงพลังงาน |
| ตัวอย่าง | LDR | Photodiode |
| Output | Signal | อาจเป็น Electrical/Physical |

## STA vs SoftAP

| | STA | SoftAP |
|---|---|---|
| บทบาท | Client | Access Point |
| ESP32 | ต่อ Wi-Fi | สร้าง Wi-Fi |
| Client | ESP32 เป็น Client | อุปกรณ์อื่นต่อ ESP32 |

## Authentication vs Association

| | Authentication | Association |
|---|---|---|
| หน้าที่ | Link Authentication | ขอเข้าเป็น Station ของ AP |
| Password จริง | ไม่ใช่ขั้นหลักของ WPA2/WPA3 | ยังไม่ใช่ |
| ต่อไป | Association | Four-way Handshake |

## Connected vs GOT_IP

| Event | หมายถึง |
|---|---|
| `WIFI_EVENT_STA_CONNECTED` | Wi-Fi Link + Security พร้อม |
| `IP_EVENT_STA_GOT_IP` | ได้ IP จาก DHCP พร้อมใช้ Network |

## RSSI vs Throughput

| | RSSI | Throughput |
|---|---|---|
| วัด | ระดับสัญญาณ | ข้อมูลที่ส่งสำเร็จ/เวลา |
| หน่วย | dBm | Kbps/Mbps |
| ไม่ใช่ | ระยะทางโดยตรง | ความแรงสัญญาณ |

## Queue vs Mutex

| | Queue | Mutex |
|---|---|---|
| ใช้ทำอะไร | ส่งข้อมูล | ป้องกัน Shared Resource |
| รูปแบบ | Producer → Consumer | Lock → Use → Unlock |

---

# 71. “ถ้าอาจารย์ถามว่าอธิบาย...” ให้เขียนแบบนี้

## โจทย์: อธิบาย IoT

**คำตอบโครงสร้าง**

1. Definition
2. Sensor
3. Processing
4. Network
5. Application
6. Actuator / Feedback
7. Example

**ตัวอย่างคำตอบ**

> IoT คือระบบที่เชื่อมอุปกรณ์ในโลกจริงเข้ากับเครือข่าย โดยใช้ Sensor รับข้อมูลจาก Physical World แล้วเปลี่ยนเป็นสัญญาณไฟฟ้าและข้อมูลดิจิทัล จากนั้น MCU หรือ Edge Device ประมวลผลและส่งข้อมูลผ่าน Network ไปยัง Server, Cloud หรือ Application เพื่อแสดงผลหรือนำไปตัดสินใจ และระบบสามารถส่งคำสั่งกลับไปยัง Actuator ได้ เช่น ระบบ Smart Home ที่วัดอุณหภูมิและส่งข้อมูลผ่าน Wi-Fi เพื่อควบคุมเครื่องปรับอากาศ

---

# 72. โจทย์: อธิบาย LDR Calibration

**คำตอบโครงสร้าง**

> LDR เป็น Sensor ที่มีค่าความต้านทานเปลี่ยนตามแสง จึงนำไปต่อกับ Voltage Divider เพื่อเปลี่ยนการเปลี่ยนแปลงของ Resistance เป็นแรงดันที่ ADC ของ ESP32 สามารถอ่านได้ จากนั้นเก็บข้อมูลคู่ระหว่างค่า ADC กับค่า Reference หลายจุด แล้วนำไป Plot และ Fit Model เช่น Linear Model เพื่อสร้าง Calibration Equation หลังจากนั้นทดสอบกับข้อมูลใหม่และประเมิน Error เพื่อดูความแม่นยำของ Calibration

**Flow:**

```text
Light
 ↓
LDR
 ↓
Resistance
 ↓
Voltage Divider
 ↓
ADC
 ↓
ADC Value
 ↓
Calibration
 ↓
Estimated Physical Value
```

---

# 73. โจทย์: อธิบาย Wi-Fi Connection

**คำตอบโครงสร้าง**

> ESP32 เริ่มจาก Scan เพื่อค้นหา Access Point และอ่านข้อมูล เช่น SSID, BSSID, Channel และ RSSI จากนั้นเข้าสู่ Authentication และ Association เมื่อ Association สำเร็จจะทำ Four-way Handshake เพื่อยืนยัน Security และสร้าง/ติดตั้ง Encryption Keys เมื่อสำเร็จจะเกิด `WIFI_EVENT_STA_CONNECTED` แต่ยังไม่มี IP จึงต้องใช้ DHCP เพื่อขอ IP Address และเมื่อได้รับ IP จะเกิด `IP_EVENT_STA_GOT_IP` ซึ่งหมายถึงพร้อมใช้งานในระดับ IP Network

**Flow:**

```text
Scan
 ↓
Authentication
 ↓
Association
 ↓
Four-way Handshake
 ↓
STA_CONNECTED
 ↓
DHCP
 ↓
GOT_IP
```

---

# 74. โจทย์: Password Wi-Fi ผิดเกิดอะไรขึ้น?

**ตอบตาม Flow:**

```text
Password ผิด
 ↓
PMK ไม่ตรงกัน
 ↓
PTK ไม่ตรงกัน
 ↓
MIC ไม่ตรงกัน
 ↓
Handshake ตรวจไม่ผ่าน
 ↓
Disconnect
```

**คำตอบเป็นประโยค:**

> Password ไม่ได้ถูกส่งออกไปตรวจตรง ๆ แต่ถูกใช้เป็นส่วนหนึ่งในการสร้าง Key หาก Password ผิด PMK ของ ESP32 และ AP จะไม่ตรงกัน ส่งผลให้ PTK และ MIC ไม่ตรงกัน ทำให้ Four-way Handshake ไม่ผ่านและเกิด Disconnect

---

# 75. โจทย์: ทำไม CONNECTED แล้วยังใช้ Internet ไม่ได้?

เพราะ:

```text
CONNECTED
≠
GOT_IP
```

CONNECTED หมายถึง Wi-Fi Link และ Security ระดับ Link พร้อมแล้ว

แต่ ESP32 ยังต้อง:

```text
DHCP
 ↓
IP Address
 ↓
GOT_IP
```

จึงจะพร้อมทำงานระดับ IP Network

---

# 76. โจทย์: RSSI ลดแล้ว Throughput ทำไมลด?

ตอบเป็นเหตุและผล:

```text
RSSI ↓
 ↓
Link Quality ↓
 ↓
Packet Loss ↑
 ↓
Retransmission ↑
 ↓
Effective Throughput ↓
```

แต่ต้องเขียนว่าเป็น **แนวโน้ม** ไม่ใช่กฎตายตัว เพราะยังมี Noise, Interference และสภาพ Channel เข้ามาเกี่ยวข้อง

---

# 77. โจทย์: ทำไมต้องใช้ FreeRTOS Queue?

> เพราะระบบ IoT มีหลายงาน เช่น Sensor และ Network ที่ทำงานแยกกัน การใช้ Queue ช่วยส่งข้อมูลจาก Sensor Task ไปยัง Network Task โดยไม่ต้องให้ทั้งสอง Task ทำงานปนกันโดยตรง ทำให้แยกหน้าที่และลดปัญหาการ Block ของระบบ Network

Flow:

```text
Sensor Task
 ↓
Queue
 ↓
Network Task
```

---

# 78. โจทย์: ทำไมไม่อ่าน Sensor ใน Wi-Fi Event Handler?

เพราะงานอย่าง:

```text
Sensor Read
vTaskDelay()
I2C Polling
```

อาจใช้เวลาหรือ Block

ถ้าเอาไปทำใน Event Handler:

```text
Event Handler Block
 ↓
Wi-Fi Event Loop ติดขัด
 ↓
Network ทำงานไม่ต่อเนื่อง
```

แนวทางแก้:

```text
Event Handler
    ↓
Trigger / Notify
    ↓
Sensor Task
```

---

# 79. EXAM QUICK REFERENCE — 1 PAGE

```text
IoT
Physical → Sensor → Electrical → ADC → Digital
→ MCU → Network → Cloud/Application → Actuator

Sensor
= ตรวจวัด Physical Quantity

Transducer
= แปลงพลังงาน

ADC
= Analog → Digital

10-bit ADC
= 0–1023

Signal Conditioning
= Amplify / Filter / Level Shift / Linearize

Signal Integrity
= Noise / Ground Loop / Voltage Drop / Crosstalk

LDR
Light → Resistance → Voltage Divider → ADC

Calibration
Reference + Sensor Data
→ Plot → Model → Equation → Test → Error

Linear
y = ax + b

LED
Forward Bias
→ Electron-Hole Recombination
→ Photon

Photodiode
Light → Electrical

Active Sensing
ควบคุมภาคส่ง → วัดผลภาครับ

RGB
R/G/B → ADC → Classification

Wi-Fi
Scan
↓
Auth
↓
Association
↓
4-way Handshake
↓
STA_CONNECTED
↓
DHCP
↓
GOT_IP

Auth
EXPIRE = Timeout
FAIL = Fail

Password ผิด
PMK ≠ PMK
→ PTK ≠
→ MIC ≠
→ Handshake Fail

CONNECTED ≠ GOT_IP

STA
= ESP32 เป็น Client

SoftAP
= ESP32 เป็น AP

Beacon
= AP ประกาศ Network

RSSI
= Received Signal Strength
-40 > -60 > -80 dBm

RSSI ≠ Distance

Throughput
= Data / Time

Tx Power
= กำลังส่ง

FreeRTOS
Task = งาน
Queue = ส่งข้อมูล
Mutex = ป้องกัน Shared Resource

Stack
uxTaskGetStackHighWaterMark()
```

---

# 80. CHECKLIST ก่อนเข้าสอบ

## Week 01
- [ ] อธิบาย IoT ได้
- [ ] Automatic vs IoT
- [ ] Physical → Digital
- [ ] Sensor / MCU / Network / Cloud / Application
- [ ] CPS
- [ ] IoTWF 7 Layers
- [ ] Wi-Fi / BLE / ZigBee / NFC / LoRaWAN
- [ ] MQTT / AMQP / XMPP / HTTP / CoAP
- [ ] IPv4 / IPv6 / Gateway

## Week 02–03
- [ ] Sensor
- [ ] Transducer
- [ ] ADC
- [ ] Resolution
- [ ] Signal Conditioning
- [ ] Signal Integrity
- [ ] Noise
- [ ] Ground Loop
- [ ] Voltage Drop
- [ ] Crosstalk
- [ ] LDR
- [ ] Voltage Divider
- [ ] Calibration
- [ ] Linear Model
- [ ] Error

## Week 04
- [ ] PN Junction
- [ ] Depletion Region
- [ ] Forward Bias
- [ ] Electron-Hole Recombination
- [ ] Photon
- [ ] Bandgap
- [ ] LED as Sensor
- [ ] Photodiode
- [ ] Active Sensing
- [ ] RGB
- [ ] Optical Fingerprint
- [ ] Color Classification

## Week 05
- [ ] STA
- [ ] AP
- [ ] Scan
- [ ] Active vs Passive Scan
- [ ] SSID / BSSID / RSSI
- [ ] Authentication
- [ ] Association
- [ ] AID
- [ ] Four-way Handshake
- [ ] PMK / ANonce / SNonce / PTK / GTK / MIC
- [ ] Password ผิดเกิดอะไร
- [ ] WIFI_EVENT
- [ ] IP_EVENT
- [ ] DHCP
- [ ] GOT_IP
- [ ] Disconnect Reasons

## Week 06
- [ ] SoftAP
- [ ] Beacon
- [ ] Beacon Interval
- [ ] DTIM
- [ ] DHCP Server
- [ ] IP Lease Pool
- [ ] MAC / AID
- [ ] RSSI
- [ ] Tx Power
- [ ] Throughput
- [ ] Packet Loss
- [ ] Threshold
- [ ] Piecewise Model
- [ ] FreeRTOS Task
- [ ] Queue
- [ ] Mutex
- [ ] Stack High Water Mark
- [ ] Sensor + Network Architecture
- [ ] Proximity / Sensor Fusion

---

# 81. FINAL “ถ้าไม่รู้อะไรเลย ให้จำ 10 เรื่องนี้”

### 1. IoT คืออะไร?
เชื่อม Physical World ↔ Digital World ผ่าน Sensor, Processing และ Network

### 2. Sensor ทำอะไร?
วัด Physical Quantity แล้วเปลี่ยนเป็น Signal

### 3. ADC ทำอะไร?
Analog → Digital Number

### 4. LDR ทำอะไร?
Light → Resistance → Voltage → ADC

### 5. Calibration ทำอะไร?
เอาค่า Sensor ไปเทียบ Reference แล้วสร้าง Model เพื่อประมาณค่าที่ต้องการ

### 6. LED ทำงานอย่างไร?
Forward Bias → Electron-Hole Recombination → Photon

### 7. Wi-Fi ต่ออย่างไร?
Scan → Auth → Association → 4-way → DHCP → GOT_IP

### 8. Password ผิดเกิดตรงไหน?
ปัญหาหลักไปปรากฏใน Security / Four-way Handshake

### 9. RSSI กับ Throughput ต่างกันอย่างไร?
RSSI = ระดับสัญญาณ, Throughput = ปริมาณข้อมูลที่ส่งได้จริงต่อเวลา

### 10. Queue กับ Mutex ต่างกันอย่างไร?
Queue = ส่งข้อมูลระหว่าง Task  
Mutex = ป้องกัน Shared Resource

---

# 82. วิธีเขียนข้อสอบให้ได้คะแนน

อย่าตอบเป็น Keyword อย่างเดียว

**ไม่ควร:**

> LDR, ADC, Voltage Divider, Calibration

**ควร:**

> LDR เป็น Sensor ที่ค่าความต้านทานเปลี่ยนตามความเข้มแสง จึงสามารถนำไปต่อเป็น Voltage Divider เพื่อเปลี่ยนการเปลี่ยนแปลงของ Resistance เป็นแรงดันที่ ADC อ่านได้ จากนั้นเก็บค่า ADC เทียบกับ Reference เพื่อสร้าง Calibration Model และนำ Model ไปใช้ประมาณค่าทางกายภาพที่ต้องการ

### สูตรตอบที่ใช้ได้เกือบทุกข้อ

```text
[คืออะไร]
     ↓
[ทำงานอย่างไร]
     ↓
[Flow]
     ↓
[ปัญหา/ข้อจำกัด]
     ↓
[วิธีแก้/การนำไปใช้]
```

> **จำ:** ข้อสอบข้อเขียนต้อง “อธิบายความสัมพันธ์” ไม่ใช่แค่เขียนคำศัพท์ให้ครบ