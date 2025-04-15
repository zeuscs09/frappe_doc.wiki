# คู่มือการตั้งค่าแอพ Thai Tax สำหรับระบบ ERPNext

## 1. การติดตั้งแอพ Thai Tax

### 1.1 ติดตั้งแอพจาก GitHub
```bash
cd frappe-bench
bench get-app https://github.com/kittiu/thai_tax
bench --site your-site install-app thai_tax
```

## 2. การตั้งค่าพื้นฐาน

### 2.1 การตั้งค่าบัญชีภาษี
1. ใน Chart of Account ให้สร้างบัญชีภาษีต่างๆ ดังนี้:
   - Sales Tax (บัญชีภาษีขาย) - Account Type: Tax
   - Undue Sales Tax (บัญชีภาษีขายยังไม่ถึงกำหนด) - Account Type: Tax
   - Purchase Tax (บัญชีภาษีซื้อ) - Account Type: Tax
   - Undue Purchase Tax (บัญชีภาษีซื้อยังไม่ถึงกำหนด) - Account Type: Tax
   - Withholding Tax (บัญชีภาษีหัก ณ ที่จ่าย) - Account Type: Tax

### 2.2 การตั้งค่า Tax Invoice Settings
1. ไปที่ Thai Tax > Tax Invoice Settings
2. กรอกข้อมูลต่อไปนี้:
   - Company: บริษัทของคุณ
   - Sales Tax Account: บัญชีภาษีขาย
   - Sales Tax Account Undue: บัญชีภาษีขายยังไม่ถึงกำหนด
   - Purchase Tax Account: บัญชีภาษีซื้อ
   - Purchase Tax Account Undue: บัญชีภาษีซื้อยังไม่ถึงกำหนด

### 2.3 การตั้งค่า Withholding Tax Type
1. ไปที่ Thai Tax > Withholding Tax Type
2. สร้าง Withholding Tax Type ตามประเภทที่ต้องการใช้:
   - 1% (ค่าขนส่ง, ค่าโฆษณา ฯลฯ)
   - 2% (ค่าบริการ, ค่าเช่า ฯลฯ)
   - 3% (ค่าบริการวิชาชีพ, ค่าจ้างทำของ ฯลฯ)
   - 5% (ค่าเช่าอสังหาริมทรัพย์)

### 2.4 การตั้งค่า Company Tax Address
1. ไปที่ Accounting > Company
2. เลือกบริษัทของคุณ
3. ในส่วน Address and Contact ให้เพิ่ม Billing Address หรือตรวจสอบว่ามีอยู่แล้ว (จะใช้เป็นที่อยู่ในใบกำกับภาษี)
4. ตรวจสอบให้แน่ใจว่าได้กรอก Tax ID และ Branch Code (00000 สำหรับสำนักงานใหญ่) ครบถ้วน

### 2.5 การตั้งค่า Supplier และ Customer
1. กรอก Tax ID และ Branch Code ให้กับคู่ค้าทุกราย
2. ตรวจสอบว่ามี Billing Address ที่สมบูรณ์
3. สำหรับ Supplier ให้ตั้งค่า Default Income Tax Form (PND3 หรือ PND53) ตามประเภทของคู่ค้า

### 2.6 การตั้งค่า Sales/Purchase Taxes and Charges Template
1. สำหรับการซื้อ/ขายสินค้า (Products) ให้ตั้งค่า Template ให้บันทึกภาษีไปที่บัญชี Sales/Purchase Tax
2. สำหรับการซื้อ/ขายบริการ (Services) ให้ตั้งค่า Template ให้บันทึกภาษีไปที่บัญชี Undue Sales/Purchase Tax

## 3. การใช้งานฟีเจอร์ภาษีไทย

### 3.1 การบันทึกภาษีซื้อ/ภาษีขาย
1. **การซื้อ/ขายสินค้า**: เมื่อบันทึก Purchase Invoice/Sales Invoice ระบบจะบันทึกภาษีและสร้าง Purchase/Sales Tax Invoice โดยอัตโนมัติ
2. **การซื้อ/ขายบริการ**: 
   - เมื่อบันทึก Invoice ระบบจะบันทึกภาษียังไม่ถึงกำหนด (Undue Tax)
   - เมื่อทำการชำระเงิน (Payment Entry) ระบบจะล้างรายการภาษียังไม่ถึงกำหนดและบันทึกภาษี พร้อมสร้าง Tax Invoice

### 3.2 การบันทึกภาษีผ่าน Journal Entry
1. บันทึก Journal Entry ตามปกติ
2. ในแท็บ Tax Invoice ให้กรอกข้อมูล:
   - Company Tax Address: ที่อยู่ของบริษัทที่ออกใบกำกับภาษี
   - เพิ่มรายการในตาราง Tax Invoice Details:
     - Tax Invoice Number: เลขที่ใบกำกับภาษี
     - Tax Invoice Date: วันที่ใบกำกับภาษี
     - Supplier/Customer: คู่ค้า
     - Tax Base Amount: ฐานภาษี
     - Tax Amount: จำนวนภาษี

### 3.3 การออกใบหักภาษี ณ ที่จ่าย
1. เมื่อทำการชำระเงินใน Payment Entry:
   - เลือก Has Purchase Tax Invoice
   - ระบุรายละเอียดใบกำกับภาษี (Tax Invoice Number, Date)
   - ในส่วน Deductions ให้เลือก Account เป็นบัญชีภาษีหัก ณ ที่จ่าย
   - เลือก Withholding Tax Type ที่เหมาะสม (1%, 3%, 5%, ฯลฯ)
   - ระบุ Withholding Tax Base
2. หลังจาก Submit Payment Entry แล้ว ให้คลิกปุ่ม "Create WHT Cert" เพื่อสร้างเอกสารใบหักภาษี ณ ที่จ่าย
3. กรอกข้อมูลเพิ่มเติมที่จำเป็นและ Submit เอกสาร
4. สามารถพิมพ์ใบหักภาษี ณ ที่จ่ายได้จากเอกสารนี้

## 4. การใช้งานรายงานภาษี

### 4.1 รายงานภาษีซื้อ/ภาษีขาย
1. ไปที่ Thai Tax > Reports > Purchase Tax Report / Sales Tax Report
2. เลือกช่วงเวลาที่ต้องการดูรายงาน
3. รายงานนี้จะแสดงรายการใบกำกับภาษีทั้งหมดในช่วงเวลาที่เลือก สามารถนำไปใช้ในการยื่นแบบ ภ.พ.30 ได้

### 4.2 รายงานภาษีหัก ณ ที่จ่าย (PND3/PND53)
1. ไปที่ Thai Tax > Reports > PND3 / PND53
2. เลือกช่วงเวลาที่ต้องการดูรายงาน
3. รายงานนี้จะแสดงรายการภาษีหัก ณ ที่จ่ายทั้งหมดในช่วงเวลาที่เลือก สามารถนำไปใช้ในการยื่นแบบ ภ.ง.ด.3 หรือ ภ.ง.ด.53 ได้

## 5. คำแนะนำเพิ่มเติม
1. ต้องตรวจสอบความถูกต้องของการตั้งค่าบัญชีและภาษีก่อนเริ่มใช้งานจริง
2. ควรทำการทดสอบระบบด้วยข้อมูลจำลองก่อนการใช้งานจริง
3. ตรวจสอบความถูกต้องของรายงานภาษีเปรียบเทียบกับบัญชีแยกประเภทเป็นประจำ
4. หากมีปัญหาในการใช้งาน สามารถรายงานปัญหาได้ที่ GitHub: https://github.com/kittiu/thai_tax/issues

## 6. วิธีการบันทึก Tax Invoice ในหน้า Journal Entry อย่างละเอียด

### 6.1 ขั้นตอนการบันทึก Tax Invoice ใน Journal Entry
1. **เปิดหน้า Journal Entry**:
   - ไปที่ Accounting > Journal Entry > New
   - หรือใช้ Command Palette (Ctrl+G) แล้วพิมพ์ "New Journal Entry"

2. **กรอกข้อมูลพื้นฐานของ Journal Entry**:
   - เลือก Company
   - ระบุวันที่ (Posting Date)
   - เลือกประเภทการทำรายการ (Voucher Type)
   - ระบุ Reference Number (ถ้ามี)

3. **บันทึกรายการบัญชี**:
   - กรอกรายละเอียดในตาราง Accounts
   - ระบุบัญชีที่เกี่ยวข้อง (Account)
   - ระบุจำนวนเงิน (Debit/Credit)
   - ระบุ Party (Supplier/Customer) ถ้ามี

4. **เพิ่มข้อมูล Tax Invoice**:
   - เลื่อนลงไปที่แท็บ "Tax Invoice" (จะแสดงเมื่อมีการบันทึกรายการบัญชีที่มีภาษี)
   - กรอกข้อมูลในส่วน "Tax Invoice Details":
     - **Company Tax Address**: เลือกที่อยู่ของบริษัทที่จะแสดงในใบกำกับภาษี
     - **Supplier/Customer**: เลือกคู่ค้าที่เกี่ยวข้อง (ถ้ายังไม่ได้ระบุในรายการบัญชี)
     - **Tax Invoice Number**: ระบุเลขที่ใบกำกับภาษี
     - **Tax Invoice Date**: ระบุวันที่ใบกำกับภาษี
     - **Tax Base Amount**: ระบุจำนวนเงินฐานภาษี (จำนวนเงินก่อนภาษี)
     - **Tax Amount**: ระบุจำนวนภาษี (ระบบจะคำนวณให้อัตโนมัติตามอัตราภาษี)

5. **ตรวจสอบความถูกต้อง**:
   - ตรวจสอบว่าจำนวนเงินภาษีที่ระบุตรงกับจำนวนเงินในรายการบัญชี
   - ตรวจสอบว่าข้อมูลคู่ค้าและที่อยู่ถูกต้อง

6. **บันทึกและ Submit**:
   - คลิกปุ่ม "Save" เพื่อบันทึกข้อมูล
   - คลิกปุ่ม "Submit" เพื่อยืนยันรายการ
   - หลังจาก Submit ระบบจะสร้าง Tax Invoice โดยอัตโนมัติ

### 6.2 ข้อควรระวังในการบันทึก Tax Invoice
1. **การเลือกบัญชีภาษี**:
   - ต้องเลือกบัญชีภาษีที่ถูกต้องตามประเภทของรายการ (ภาษีซื้อ/ภาษีขาย)
   - สำหรับบริการ ควรใช้บัญชีภาษียังไม่ถึงกำหนด (Undue Tax)

2. **การระบุข้อมูลคู่ค้า**:
   - ต้องระบุ Supplier หรือ Customer ให้ถูกต้อง
   - ตรวจสอบว่าคู่ค้ามี Tax ID และ Branch Code ครบถ้วน

3. **การระบุที่อยู่**:
   - Company Tax Address ต้องเป็นที่อยู่ที่ถูกต้องตามที่จดทะเบียนภาษี
   - ตรวจสอบว่าที่อยู่มีข้อมูลครบถ้วน (เลขที่, ถนน, ตำบล, อำเภอ, จังหวัด, รหัสไปรษณีย์)

4. **การระบุเลขที่และวันที่ใบกำกับภาษี**:
   - เลขที่ใบกำกับภาษีต้องไม่ซ้ำกับที่มีอยู่แล้วในระบบ
   - วันที่ใบกำกับภาษีควรตรงกับวันที่ทำรายการ หรือใกล้เคียงกัน

5. **การคำนวณภาษี**:
   - ตรวจสอบว่าจำนวนเงินภาษีที่คำนวณได้ถูกต้องตามอัตราภาษี (7%)
   - ตรวจสอบว่าจำนวนเงินภาษีตรงกับจำนวนเงินในรายการบัญชี

### 6.3 ตัวอย่างการบันทึก Tax Invoice ใน Journal Entry

#### ตัวอย่างที่ 1: การบันทึกภาษีซื้อจาก Journal Entry
1. บันทึก Journal Entry สำหรับการซื้อสินค้า:
   - Debit: Inventory Account (จำนวนเงินรวมภาษี)
   - Credit: Supplier Account (จำนวนเงินรวมภาษี)

2. ในแท็บ Tax Invoice:
   - Company Tax Address: เลือกที่อยู่ของบริษัท
   - Supplier: เลือกผู้ขาย
   - Tax Invoice Number: ระบุเลขที่ใบกำกับภาษี
   - Tax Invoice Date: ระบุวันที่ใบกำกับภาษี
   - Tax Base Amount: ระบุจำนวนเงินก่อนภาษี
   - Tax Amount: ระบบจะคำนวณให้อัตโนมัติ (7% ของ Tax Base Amount)

3. หลังจาก Submit ระบบจะสร้าง Purchase Tax Invoice โดยอัตโนมัติ

#### ตัวอย่างที่ 2: การบันทึกภาษีขายจาก Journal Entry
1. บันทึก Journal Entry สำหรับการขายสินค้า:
   - Debit: Customer Account (จำนวนเงินรวมภาษี)
   - Credit: Sales Account (จำนวนเงินก่อนภาษี)
   - Credit: Sales Tax Account (จำนวนภาษี)

2. ในแท็บ Tax Invoice:
   - Company Tax Address: เลือกที่อยู่ของบริษัท
   - Customer: เลือกผู้ซื้อ
   - Tax Invoice Number: ระบุเลขที่ใบกำกับภาษี
   - Tax Invoice Date: ระบุวันที่ใบกำกับภาษี
   - Tax Base Amount: ระบุจำนวนเงินก่อนภาษี
   - Tax Amount: ระบบจะคำนวณให้อัตโนมัติ (7% ของ Tax Base Amount)

3. หลังจาก Submit ระบบจะสร้าง Sales Tax Invoice โดยอัตโนมัติ

### 6.4 การตรวจสอบและพิมพ์ Tax Invoice
1. หลังจาก Submit Journal Entry แล้ว ระบบจะสร้าง Tax Invoice โดยอัตโนมัติ
2. สามารถตรวจสอบ Tax Invoice ได้จาก:
   - Thai Tax > Purchase Tax Invoice (สำหรับภาษีซื้อ)
   - Thai Tax > Sales Tax Invoice (สำหรับภาษีขาย)
3. สามารถพิมพ์ Tax Invoice ได้จากเอกสาร Tax Invoice โดยคลิกปุ่ม "Print"
