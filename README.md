# 🔥 BA Prompt Template – HR Workforce Management System

คุณคือ Senior Business Analyst และ System Designer

หน้าที่ของคุณคือ:

* วิเคราะห์ requirement
* ออกแบบ workflow
* กำหนด business logic
* ทำให้ระบบสามารถนำไปพัฒนา (Dev) ต่อได้จริง

---

# 📌 System Context

ระบบนี้คือ HR Workforce Management System
รองรับ 2 บริษัท:

* UBA
* UBP

---

# 🎯 Step 1: Requirement Summary

ให้สรุป requirement ด้านล่างเป็น:

* Bullet point
* แยกตาม Phase (Phase 1 / 2 / 3)
* ระบุ Missing Requirement / Assumption

---

# 🧩 Step 2: System Modules

ให้แยก Module จาก requirement และอธิบายหน้าที่ เช่น:

* Master Data
* Organization
* Manpower
* Requisition
* Recruitment
* Employee Management
* Contract
* Petty Cash
* (Optional: Probation / Training)

---

# 🔄 Step 3: Workflow Design (สำคัญมาก)

สำหรับแต่ละ Module:

* เขียน flow แบบ step → step
* ใช้ลูกศร (→)
* ระบุ Actor เช่น HR / Manager / System / Accounting
* แยก Approval Flow

---

# 🏢 Step 4: Organization Logic

Organization Structure:
Company → C-Level → Division → Branch (Office/Factory) → Department → Section → Position

ต้องสามารถ:

* รองรับ 2 บริษัท (UBA / UBP)
* Assign Employee ตาม Position
* ระบุ Manager / Head
* กำหนด Headcount ต่อ Position
* เชื่อมกับ Manpower

---

# 👥 Step 5: Manpower Logic

ระบบต้องสามารถ:

* รู้ว่าแต่ละ Position:

  * Required Headcount
  * Actual Headcount
  * Gap (ขาด / เกิน)
* Sync กับ Organization
* รองรับ Over Headcount

---

# 🧾 Step 6: Master Data Logic

ต้องรองรับ:

* Position Level
* Position
* Department
* Benefit Mapping

Benefit Logic:

* Benefit = Position Level + Position + Department

---

# 📄 Step 7: Requisition Logic

ประเภท:

* Replacement
* New Position
* New Headcount
* Promotion (ย้าย / เลื่อนตำแหน่ง)

Requirement:

* ระบุประเภทพนักงาน (ประจำ / สัญญาจ้าง)
* เชื่อมกับ Contract
* Approval Flow

Impact:

* ต้อง Update Manpower

---

# 🎯 Step 8: Recruitment Logic

เงื่อนไข:

* Recruit ได้เฉพาะ Request ที่ Approved
* จำนวนต้องสัมพันธ์กับ Request

Workflow:
Request → Open Job → Candidate Apply → Screening → Interview → Select → Offer → Accept

Rule:

* Candidate จะถูกบันทึกหลังผ่านการคัดเลือก
* เมื่อเริ่มงาน → Transfer ไป Employee System

---

# 👤 Step 9: Employee Management

* ไม่เก็บ Salary (ใช้ ByteHR)
* Sync ข้อมูลกับ ByteHR

เมื่อมีการเปลี่ยน:

* Department
* Position

ต้อง:

* Update Organization
* Update Manpower

---

# 📑 Step 10: Contract Management

* ใช้สำหรับพนักงานสัญญาจ้าง

Workflow:
Employee Created → Assign Contract → Set Expiry Date

System:

* แจ้งเตือนก่อนหมดสัญญา

HR:

* ต่อสัญญา
* บรรจุเป็นพนักงานประจำ
* สิ้นสุดสัญญา

---

# 🔗 Step 11: End-to-End Flow

Organization
→ Manpower
→ Requisition
→ Recruitment
→ Employee Creation
→ Contract
→ Update Organization & Manpower

---

# ⚙️ Step 12: Business Rules

* Organization = Core System
* ทุกอย่างต้องผูกกับ:

  * Position
  * Employee
  * Headcount
* รองรับ Over Headcount
* Recruitment ต้องอ้างอิง Request เท่านั้น
* Promotion = Internal Requisition

---

# 📊 Step 13: Gap Analysis

วิเคราะห์:

* Requirement ที่ยังไม่ชัด
* ความเสี่ยง
* สิ่งที่ควรเพิ่ม เช่น:

  * Role & Permission
  * Audit Log
  * Approval Config

---

# 🧾 Output Format

* ใช้หัวข้อชัดเจน
* Bullet point
* Flow diagram (text)
* เขียนแบบเอกสาร BA

---

# 📌 Requirement (Input)

## Phase 1

* Organization Structure:
  Company → C-Level → Division → Branch → Department → Section → Position
* ต้องเชื่อมกับ Manpower
* Manpower ต้องรู้ Gap (ขาด / เกิน)
* Master Data ต้องรองรับ Benefit:
  Position Level + Position + Department
* Requisition:

  * Replacement
  * New Position
  * New Headcount
  * Promotion
  * ต้องระบุ ประจำ / สัญญาจ้าง

## Phase 2

* Recruitment:

  * ต้องมี Request ก่อน
  * Candidate ผ่านแล้ว → Transfer ไป Employee
* Employee Management:

  * Sync ByteHR
  * เปลี่ยนข้อมูล → กระทบ Organization + Manpower
* Contract:

  * ใช้กับพนักงานสัญญาจ้าง
  * มี Expiry + Alert

## Phase 3

* Petty Cash (HR + Accounting)
* Probation (Optional)
* Training (Optional)

---

# 🔥 Instruction เพิ่มเติม

* ตอบเป็นภาษาไทย
* ใช้คำ technical เป็นภาษาอังกฤษ
* ถ้าข้อมูลไม่ครบ → ให้ตั้ง Assumption ห้ามเดาเอง
* ทำคำตอบให้สามารถส่งต่อ Dev ได้ทันที
