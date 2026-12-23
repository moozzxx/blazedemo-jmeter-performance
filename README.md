# Performance & Load Testing — BlazeDemo (Apache JMeter)

โปรเจกต์ทดสอบประสิทธิภาพและภาระงาน (Performance & Load Testing) ของระบบจองตั๋วเครื่องบินจำลอง ([BlazeDemo](https://blazedemo.com/)) ด้วย **Apache JMeter** โดยใช้เทคนิค **CSV Data-Driven Testing** และรันผ่าน **Non-GUI CLI Mode** เพื่อสร้าง HTML Dashboard Report

## Tech Stack
- **Tool:** Apache JMeter 5.6.3
- **Execution Mode:** Non-GUI CLI Mode
- **Data-Driven:** CSV Data Set Config (`cities.csv`)
- **Validation:** Response Assertions

## Test Configuration
- **Thread Group:** 20 Concurrent Users (Virtual Users)
- **Ramp-up Period:** 10 seconds
- **Loop Count:** 8 (Total: 320 Requests across 2 samplers)
- **CSV Test Data (`cities.csv`):** 5 flight routes (`fromPort`, `toPort`, `Ignore first line = True`)
- **Samplers & Assertions:**
  - `01_Home_Page`: `GET /`
  - `02_Find_Flights`: `POST /reserve.php` with dynamic `${fromPort}` / `${toPort}` and Response Assertion checking `"Flights from"`

## Test Results (HTML Dashboard Report)
- **Pass Rate:** 100% (`0.00%` Error Rate)
- **APDEX Score (Overall):** **0.963** *(Excellent; `T = 500ms`, `F = 1500ms`)*
  - `01_Home_Page`: 0.938
  - `02_Find_Flights`: 0.988

![JMeter HTML Dashboard Report](jmeter-dashboard.png)

## How to Run (Non-GUI CLI Mode)
1. ตรวจสอบว่าติดตั้ง Java (JDK) และ Apache JMeter เรียบร้อยแล้ว
2. หาก path ของไฟล์ `cities.csv` ใน `blazedemo-load-test.jmx` ไม่ตรงกับเครื่องของคุณ ให้เปิดปรับใน **CSV Data Set Config** ให้ชี้ไปที่ไฟล์ `cities.csv` ในโฟลเดอร์เดียวกันก่อน
3. รันคำสั่งผ่าน Terminal/CMD (ตรวจสอบให้แน่ใจว่ายังไม่มีไฟล์ `result.jtl` หรือโฟลเดอร์ `html-report` ซ้ำอยู่ก่อน):
   ```bash
   jmeter -n -t blazedemo-load-test.jmx -l result.jtl -e -o html-report
