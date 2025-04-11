# คู่มือการตั้งค่าการคิดค่าเสื่อมราคาสินทรัพย์ใน ERPNext

## ขั้นตอนการตั้งค่า

### 1. ตั้งค่า Asset Category (หมวดหมู่สินทรัพย์)
- ไปที่ Assets > Setup > Asset Category
- สร้าง Asset Category ใหม่หรือแก้ไขที่มีอยู่
- กำหนดบัญชีที่เกี่ยวข้อง:
  - Fixed Asset Account (บัญชีสินทรัพย์ถาวร)
  - Accumulated Depreciation Account (บัญชีค่าเสื่อมราคาสะสม)
  - Depreciation Expense Account (บัญชีค่าเสื่อมราคา)

### 2. ตั้งค่า Asset (สินทรัพย์)
- ไปที่ Assets > Asset
- สร้างสินทรัพย์ใหม่หรือแก้ไขที่มีอยู่
- กรอกข้อมูลพื้นฐาน:
  - Asset Name (ชื่อสินทรัพย์)
  - Asset Category (หมวดหมู่สินทรัพย์)
  - Available for Use Date (วันที่เริ่มใช้งาน)
  - Gross Purchase Amount (ราคาทุน)
- เปิดการคำนวณค่าเสื่อมราคาโดยติ๊ก "Calculate Depreciation"

### 3. การตั้งค่า Finance Books
กำหนดรายละเอียดการคิดค่าเสื่อมในส่วน Finance Books:

#### วิธีคิดค่าเสื่อม (Depreciation Method):
- Straight Line (เส้นตรง)
- Double Declining Balance (ยอดลดลงทวีคูณ)
- Written Down Value (ยอดลดลง)
- Manual (กำหนดเอง)

#### พารามิเตอร์สำคัญ:
- Total Number of Depreciations (จำนวนครั้งที่คิดค่าเสื่อม)
- Frequency of Depreciation (ความถี่ในการคิดค่าเสื่อม เป็นเดือน)
- Depreciation Start Date (วันที่เริ่มคิดค่าเสื่อม)
- Expected Value After Useful Life (มูลค่าซาก)

## การคำนวณจำนวนครั้งในการคิดค่าเสื่อม

สูตรคำนวณจำนวนปี:
```
จำนวนปี = (Total Number of Depreciations x Frequency of Depreciation) / 12
```

### ตัวอย่างการตั้งค่าตามระยะเวลา

1. คิดค่าเสื่อม 5 ปี แบบรายปี:
```
Depreciation Method: Straight Line
Total Number of Depreciations: 5
Frequency of Depreciation: 12
```

2. คิดค่าเสื่อม 5 ปี แบบรายไตรมาส:
```
Depreciation Method: Straight Line
Total Number of Depreciations: 20
Frequency of Depreciation: 3
```

3. คิดค่าเสื่อม 5 ปี แบบรายเดือน:
```
Depreciation Method: Straight Line
Total Number of Depreciations: 60
Frequency of Depreciation: 1
```

## ตัวเลือกเพิ่มเติม
- Daily Prorata Based: คำนวณตามวันที่ใช้งานจริง
- Shift Based: คำนวณตามกะการทำงาน (สำหรับวิธี Straight Line เท่านั้น)
- Rate of Depreciation: อัตราค่าเสื่อมราคา (สำหรับวิธี Written Down Value)

## ข้อแนะนำ
1. ควรตั้งค่า Asset Category ให้เรียบร้อยก่อนสร้างสินทรัพย์
2. ตรวจสอบการตั้งค่าบัญชีให้ถูกต้อง
3. ระบุวันที่เริ่มใช้งานและวันที่เริ่มคิดค่าเสื่อมให้ชัดเจน
4. ตรวจสอบตารางค่าเสื่อมราคาหลังบันทึกว่าถูกต้องตามที่ต้องการ

## หมายเหตุ
- หลังจากบันทึกการตั้งค่า ระบบจะสร้างตารางค่าเสื่อมราคา (Depreciation Schedule)
- สามารถดูตารางได้ในแท็บ Depreciation Schedule
- ระบบจะสร้างรายการบัญชีค่าเสื่อมราคาโดยอัตโนมัติตามงวดที่กำหนด
