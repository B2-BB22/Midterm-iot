


# WEEK 02 & 03: SENSOR, SIGNAL INTEGRITY & CALIBRATION

## 2.1 Physical → Electrical → Digital Flow

```text
Physical Quantity ──> Sensor/Transducer ──> Electrical Signal ──> Signal Conditioning ──> ADC ──> Digital Data

```

🧠 **ทำไมต้องมี Signal Conditioning ก่อนเข้า ADC?**

> เพราะสัญญาณที่ออกจาก Sensor มักจะ **อ่อนเกินไป (Need Amplification)**, **มี Noise (Need Filtering)** หรือ **มีระดับแรงดันไม่ตรงกับที่ ADC รองรับ (Need Level Shifting)**

---

## 2.2 Signal Integrity Issues (ปัญหาคุณภาพสัญญาณ)

1. **Noise:** สัญญาณรบกวนจากอุปกรณ์ภายนอก ➔ *แก้โดย:* ใส่ Capacitor Filter, Shielded Cable
2. **Ground Loop:** ศักย์ไฟฟ้า Ground แต่ละจุดไม่เท่ากันเกิดกระแสไหลวน ➔ *แก้โดย:* Single-point Grounding
3. **Voltage Drop:** แรงดันตกในสายเมื่อต่อสายยาว ➔ *แก้โดย:* เพิ่มขนาดสายไฟ หรือลดความยาวสาย
4. **Crosstalk:** สัญญาณจากสายข้างเคียงรบกวน ➔ *แก้โดย:* ใช้สาย Twisted Pair

---

## 2.3 LDR & Voltage Divider

LDR เปลี่ยน **ความเข้มแสง (Physical)** เป็น **ความต้านทาน (Resistance)** ไม่สามารถส่งเข้า ADC ตรงๆ ได้ จึงต้องใช้ **Voltage Divider** เปลี่ยน Resistance เป็น **Voltage ($V_{out}$)** ก่อน

```text
Vcc
 │
[R_fixed]
 │
 ├───> Vout ──> ADC
 │
[LDR]
 │
GND

```

🧠 **ทำไม ADC ถึงอ่านค่า Lux ตรงๆ ไม่ได้?**

> เพราะ ADC อ่านได้แค่ระดับแรงดัน ($V_{out}$) ซึ่งค่า ADC ที่ได้เป็นเพียงตัวเลข Digital ($0 - 4095$ สำหรับ 12-bit) จึงต้องนำค่านั้นไปเข้ากระบวนการ **Calibration** เพื่อแปลงกลับเป็นค่า Lux

---

## 2.4 Calibration Workflow & Linear Model

**สมการ Calibration (Linear):**


$$y = ax + b$$

* $y$ = ค่าจริงทางกายภาพ (เช่น Reference Lux)
* $x$ = ค่าที่อ่านได้จาก ADC
* $a$ = Slope (ความชัน), $b$ = Intercept (จุดตัดแกน Y)

**% Error Calculation:**


$$\% Error = \frac{\vert{}Measured - Reference\vert{}}{Reference} \times 100$$

✍️ **Exam Answer Builder (โจทย์: จงอธิบายขั้นตอนการ Calibration LDR)**

> 1. กำหนดค่าอ้างอิง (Reference) ที่ทราบค่าจริง
> 2. บันทึกคู่ข้อมูลระหว่าง [ค่า ADC ที่อ่านได้ ($x$)] และ [ค่าจริงจาก Reference ($y$)]
> 3. นำข้อมูลไปพล็อต Scatter Plot และทำการ [Fit Model เพื่อหาสมการ $y = ax + b$]
> 4. นำสมการไปใช้คำนวณข้อมูลชุดใหม่ แล้วประเมินความแม่นยำด้วยการคำนวณ [% Error]
> 
> 

---

# WEEK 04: LED, PHOTODIODE & COLOR SENSING

## 4.1 LED Emission & Bandgap

* **Forward Bias:** จ่ายไฟบวกเข้าฝั่ง P และไฟลบเข้าฝั่ง N ➔ อิเล็กตรอนเคลื่อนไปรวมกับ Hole เกิด **Electron-Hole Recombination** ➔ ปลดปล่อยพลังงานออกมาเป็น **Photon (แสง)**
* **Bandgap Energy:**
* **Bandgap แคบ (พลังงานต่ำ):** ให้ความยาวคลื่นยาว ➔ **สีแดง**
* **Bandgap กว้าง (พลังงานสูง):** ให้ความยาวคลื่นสั้น ➔ **สีน้ำเงิน**



---

## 4.2 LED as Sensor vs Photodiode

* **LED as Sensor:** ปกติเปลี่ยน ไฟฟ้า ➔ แสง แต่เมื่อมีแสงตกกระทบ PN Junction ก็สามารถเกิดกระแสไฟฟ้าเล็กๆ ให้นำไปวัดได้
* **Active Sensing:** ระบบที่ **"สร้างสิ่งกระตุ้นเอง"** (ยิงแสงออกไป) แล้ววัดการสะท้อนกลับ เพื่อไม่ให้พึ่งพาเฉพาะแสงรอบข้าง

---

## 4.3 RGB Color Sensing & Optical Fingerprint

นำ LED สี Red, Green, Blue มาฉายแสงลงวัตถุ แล้ววัดค่าสะท้อนกลับ ค่าชุด $[R, G, B]$ ที่ได้เรียกว่า **Optical Fingerprint** นำไปแยกแยะสี (Color Classification) ได้

✍️ **Exam Answer Builder (โจทย์: อธิบายหลักการจำแนกสีด้วย RGB Sensing)**

> ระบบจะใช้หลักการ Active Sensing โดยฉายแสงสี [Red, Green, Blue] ไปที่วัตถุ จากนั้นวัดค่าแสงที่สะท้อนกลับด้วย Sensor ผ่าน ADC จะได้ชุดข้อมูล $[R, G, B]$ ซึ่งเรียกว่า [Optical Fingerprint] แล้วนำค่านั้นไปเปรียบเทียบกับ [Threshold ที่ Calibration ไว้] เพื่อจำแนกประเภทของสี

---

# WEEK 05: ESP32 WI-FI ARCHITECTURE & CONNECTION FLOW

## 5.1 Full Wi-Fi Connection Flow

```text
1. SCAN
   ├── Active Scan (ส่ง Probe Request)
   └── Passive Scan (รอฟัง Beacon)
        ↓
2. AUTHENTICATION (ขอผ่าน Link Authentication - ยังไม่ตรวจ Password จริง!)
        ↓
3. ASSOCIATION (ขอเข้าเป็นสมาชิกของ AP ➔ ได้รับ AID: Association ID)
        ↓
4. FOUR-WAY HANDSHAKE (ตรวจสอบ Security Key / ตรวจ Password จริงที่ขั้นนี้!)
        ↓
5. WIFI_EVENT_STA_CONNECTED (Wi-Fi Link + Security พร้อมแล้ว)
        ↓
6. DHCP (ขอ IP Address จาก Router)
        ↓
7. IP_EVENT_STA_GOT_IP (พร้อมใช้งาน Internet / Network)

```

---

## 5.2 Key Security Concepts in Four-Way Handshake

* **PMK (Pairwise Master Key):** คำนวณมาจาก `Wi-Fi Password + SSID`
* **PTK (Pairwise Transient Key):** Key ที่ใช้เข้ารหัสข้อมูลจริง คำนวณมาจาก `PMK + ANonce + SNonce + MAC Addresses`
* **MIC (Message Integrity Code):** ใช้ตรวจว่าข้อมูลถูกเปลี่ยนแปลงหรือ Key ตรงกันหรือไม่

⚠️ **จุดที่มักตอบผิด (Common Pitfalls - ออกสอบบ่อยมาก!):**

1. **เรื่อง Password ผิด:**
* ❌ *ผิด:* ใส่ Password ผิด ทำให้ขั้น Authentication ไม่ผ่าน
* ✅ *ถูก:* ขั้น Authentication ผ่านได้ปกติ แต่จะไป **ล้มเหลวที่ Four-Way Handshake** เพราะ Password ผิดทำให้ PMK ไม่ตรงกัน ส่งผลให้คำนวณ PTK และ MIC ไม่ตรงกัน จึง Disconnect


2. **เรื่องการต่อติด:**
* ❌ *ผิด:* เกิด `WIFI_EVENT_STA_CONNECTED` แปลว่าใช้งาน Internet ได้แล้ว
* ✅ *ถูก:* `CONNECTED` บอกแค่ว่า Wi-Fi Link พร้อม ต้องรอเกิด `IP_EVENT_STA_GOT_IP` จาก DHCP ก่อน ถึงจะใช้งานระดับ IP/Internet ได้



---

## 5.3 Reason Code Summary (Disconnect Table)

| Reason Code / Event | เกิดในขั้นตอน | สาเหตุจริง |
| --- | --- | --- |
| `WIFI_REASON_NO_AP_FOUND` | Scan | หา SSID ไม่เจอ หรือ AP เป็น 5GHz แต่ ESP32 รองรับแค่ 2.4GHz |
| `WIFI_REASON_AUTH_EXPIRE` | Authentication | AP ไม่ตอบรับในเวลาที่กำหนด (Timeout) |
| `WIFI_REASON_AUTH_FAIL` | Authentication | AP ปฏิเสธการเข้าเชื่อมต่อ |
| `WIFI_REASON_HANDSHAKE_TIMEOUT` | 4-Way Handshake | ส่ง Key ตอบกลับไม่ทันเวลา หรือ Password ผิดจนยืนยัน Key ไม่ได้ |

---

# WEEK 06: SOFTAP, RSSI & FREERTOS

## 6.1 SoftAP (Software-enabled Access Point)

ESP32 ทำหน้าที่เป็นตัวกระจาย Wi-Fi เอง

* **Beacon Frame:** เฟรมที่ AP ส่งออกมาเป็นระยะ (ปกติทุก 102.4 ms) เพื่อประกาศชื่อ SSID
* **DTIM:** บอก Client ในโหมดประหยัดพลังงานให้ตื่นมารับ Broadcast/Multicast ข้อมูล
* **DHCP Server:** SoftAP ของ ESP32 จะต้องรัน DHCP Server เองเพื่อแจก IP ให้ Client ที่เข้ามาต่อ

---

## 6.2 RSSI vs Throughput

* **RSSI (Received Signal Strength Indicator):** บอกความแรงสัญญาณที่รับได้ (หน่วย dBm ค่าติดลบน้อย = สัญญาณแรง เช่น $-40$ แรงกว่า $-80$)
* **Throughput:** ปริมาณข้อมูลที่ส่งสำเร็จจริงต่อหน่วยเวลา (หน่วย Kbps / Mbps)

⚠️ **จุดที่มักตอบผิด:**

* ❌ *ผิด:* ค่า RSSI สามารถนำมาคำนวณเป็นระยะทาง (Distance) ได้โดยตรง
* ✅ *ถูก:* **RSSI ไม่ใช่ระยะทาง** เพราะ RSSI ขึ้นอยู่กับ Noise, สิ่งกีดขวาง, การสะท้อน และ Interference สภาพแวดล้อมมีผลอย่างมาก

---

## 6.3 Piecewise Linear Model (RSSI vs Throughput)

ความสัมพันธ์ระหว่าง RSSI กับ Throughput ไม่ได้เป็นเส้นตรงตลอดช่วง เมื่อ RSSI ตกถึงจุดหนึ่ง (**Threshold Point**) จะเกิด Packet Loss ทำให้เกิด Retransmission ส่งผลให้ Throughput ดิ่งลงอย่างรวดเร็ว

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

## 6.4 FreeRTOS Architecture in IoT

🧠 **ทำไมต้องแยก Task และห้ามอ่าน Sensor ใน Wi-Fi Event Handler?**

> เพราะ Wi-Fi Event Handler ทำงานแบบ Asynchronous หากนำงานที่ใช้เวลา เช่น `I2C Polling` หรือ `vTaskDelay()` ไปทำใน Event Handler จะเกิดการ **Block Wi-Fi Event Loop** ทำให้ระบบ Network ติดขัดหรือ Crash

```text
┌────────────────┐        ┌──────────┐        ┌─────────────────┐
│  Sensor Task   │ ─────> │  Queue   │ ─────> │  Network Task   │ ─────> Send to Cloud
└────────────────┘        └──────────┘        └─────────────────┘
 (อ่านข้อมูล Sensor)       (ตัวกลางส่งข้อมูล)      (จัดการส่ง Wi-Fi/HTTP)

```

* **Queue:** ใช้สำหรับ **ส่งข้อมูล (Data Passing)** ข้ามระหว่าง Task
* **Mutex:** ใช้สำหรับ **ล็อกทรัพยากรที่ใช้ร่วมกัน (Resource Locking)** ไม่ให้โดนแย่งเขียนพร้อมกัน
* **uxTaskGetStackHighWaterMark():** เช็กพื้นที่ Stack ที่เหลือขั้นต่ำ ป้องกัน **Stack Overflow**

---

# SECTION 8: ESSAY EXAM ANSWER BUILDERS

*(เลือก Template ตามโจทย์ แล้วเติมคำในช่องว่างเพื่อเขียนตอบได้ทันที)*

### ✍️ Template 1: อธิบายกระบวนการเชื่อมต่อ Wi-Fi ของ ESP32

> การเชื่อมต่อ Wi-Fi ของ ESP32 เริ่มต้นจากขั้น **Scan** เพื่อหา AP ที่ต้องการ จากนั้นทำ **Authentication** เพื่อขอผ่านระดับ Link ต่อด้วย **Association** เพื่อลงทะเบียนเป็น Station และรับค่า AID หลังผ่าน Association จะเข้าสู่กระบวนการ **Four-Way Handshake** เพื่อตรวจสอบ Security Key และสร้าง PTK/GTK (ซึ่งหาก Password ผิดจะล้มเหลวที่ขั้นนี้) เมื่อสำเร็จจะเกิด Event `WIFI_EVENT_STA_CONNECTED` จากนั้น ESP32 จะขอ IP ผ่าน **DHCP** เมื่อได้รับ IP แล้วจะเกิด Event `IP_EVENT_STA_GOT_IP` จึงถือว่าพร้อมใช้งาน Network สมบูรณ์

### ✍️ Template 2: เกิดอะไรขึ้นเมื่อใส่ Password Wi-Fi ผิด?

> เมื่อใส่ Password ผิด กระบวนการ Scan, Authentication และ Association จะยังคง **ผ่านได้ตามปกติ** แต่จะไปล้มเหลวในขั้นตอน **Four-Way Handshake** เนื่องจาก Password ที่ผิดส่งผลให้ค่า PMK (Pairwise Master Key) ของ ESP32 ไม่ตรงกับ AP ทำให้การคำนวณ PTK และตรวจสอบ MIC ไม่ผ่าน ส่งผลให้ไม่สามารถสร้าง Encryption Key ได้ และจบลงด้วยการเกิด Handshake Timeout และ Disconnect ในที่สุด

### ✍️ Template 3: ทำไม CONNECTED แล้วยังใช้ Internet/Networkไม่ได้?

> เพราะ Event `WIFI_EVENT_STA_CONNECTED` หมายถึงการเชื่อมต่อในระดับ Layer 2 (Wi-Fi Link และ Security) สำเร็จแล้วเท่านั้น แต่การส่งข้อมูลบน Internet ต้องทำงานในระดับ Layer 3 (IP Level) อุปกรณ์จึงต้องรอการจัดสรร IP Address จาก DHCP Server เสียก่อน จนกว่าจะได้รับ Event `IP_EVENT_STA_GOT_IP` ระบบจึงจะสามารถรับ-ส่งข้อมูลทาง Internet ได้

### ✍️ Template 4: ทำไมต้องใช้ FreeRTOS Queue ในงาน IoT?

> เนื่องจากในระบบ IoT มีงานหลายส่วนที่ต้องทำพร้อมกัน เช่น การอ่านค่า Sensor และการจัดการ Network Stack หากเอางานอ่าน Sensor ที่ใช้เวลาไปใส่ใน Wi-Fi Event Handler จะทำให้ Event Loop ถูก Block การใช้ FreeRTOS โดยแยกเป็น **Sensor Task** และ **Network Task** แล้วส่งผ่านข้อมูลด้วย **Queue** จะช่วยแยกหน้าที่ของระบบ (Decoupling) ป้องกันการ Block การทำงาน และทำให้ระบบส่งข้อมูลได้ราบรื่น

```

```