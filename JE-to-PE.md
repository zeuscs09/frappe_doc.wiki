# คู่มือการบันทึก Journal Entry และ Payment Entry ในระบบ Thai Tax ERPNext

## 1. การบันทึกรายการในระบบ Thai Tax สำหรับภาษีมูลค่าเพิ่ม (VAT)

การบันทึกรายการในระบบ Thai Tax สามารถทำได้หลายรูปแบบ ขึ้นอยู่กับประเภทของธุรกรรมและเอกสารที่เกี่ยวข้อง ในคู่มือนี้จะแนะนำการบันทึกรายการผ่าน Journal Entry (JE) และ Payment Entry (PE) สำหรับรายการที่มีภาษีมูลค่าเพิ่ม (VAT) ทั้งแบบปกติและแบบยังไม่ถึงกำหนด (Undue VAT)

### 1.1 ประเภทของภาษีมูลค่าเพิ่มในระบบ

ในระบบ Thai Tax มีการแบ่งประเภทของภาษีมูลค่าเพิ่มดังนี้:

1. **VAT (ภาษีมูลค่าเพิ่มปกติ)**
   - ใช้สำหรับการซื้อ/ขายสินค้า หรือการซื้อ/ขายบริการที่มีการรับ/ออกใบกำกับภาษีและชำระเงินในคราวเดียวกัน
   - บันทึกรายการไปที่บัญชี "ภาษีซื้อ" หรือ "ภาษีขาย"

2. **Undue VAT (ภาษีมูลค่าเพิ่มยังไม่ถึงกำหนด)**
   - ใช้สำหรับการซื้อ/ขายบริการที่มีการชำระเงินและได้รับ/ออกใบกำกับภาษีในเวลาต่างกัน
   - บันทึกรายการไปที่บัญชี "ภาษีซื้อยังไม่ถึงกำหนด" หรือ "ภาษีขายยังไม่ถึงกำหนด"
   - เมื่อมีการชำระเงินและได้รับ/ออกใบกำกับภาษี จะมีการล้างรายการ Undue VAT และบันทึกเป็น VAT ปกติ

## 2. กรณีที่ 1: การบันทึกรายการซื้อสินค้าด้วย Journal Entry และชำระเงินด้วย Payment Entry (VAT ปกติ)

### 2.1 การบันทึก Journal Entry สำหรับการซื้อสินค้า (VAT ปกติ)

สมมติว่าบริษัทของคุณซื้อสินค้าจาก Supplier A มูลค่า 10,000 บาท (ไม่รวมภาษี) และมีภาษีมูลค่าเพิ่ม 7% (700 บาท) รวมเป็น 10,700 บาท โดยได้รับใบกำกับภาษีเรียบร้อยแล้ว

#### ขั้นตอนการบันทึก Journal Entry:

1. ไปที่ Accounting > Journal Entry > New
2. กรอกข้อมูลพื้นฐาน:
   - Company: บริษัทของคุณ
   - Posting Date: วันที่ทำรายการ
   - Voucher Type: เลือก "Journal Entry"
   - Reference Number: อ้างอิงเลขที่เอกสาร (ถ้ามี)
3. ในส่วน Accounts บันทึกรายการบัญชีดังนี้:

   | Account | Debit | Credit | Party Type | Party |
   |---------|-------|--------|------------|-------|
   | Inventory Account | 10,700 | 0 | | |
   | Supplier A | 0 | 10,700 | Supplier | Supplier A |

4. ในแท็บ Tax Invoice กรอกข้อมูล:
   - Company Tax Address: เลือกที่อยู่ของบริษัท
   - เพิ่มรายการใน Tax Invoice Details:
     - Supplier: Supplier A
     - Tax Invoice Number: เลขที่ใบกำกับภาษี
     - Tax Invoice Date: วันที่ใบกำกับภาษี
     - Tax Base Amount: 10,000 (จำนวนเงินก่อนภาษี)
     - Tax Amount: 700 (จำนวนภาษี)
5. บันทึกและกด Submit

หลังจากบันทึก Journal Entry ระบบจะสร้าง Purchase Tax Invoice โดยอัตโนมัติ และบันทึกภาษีซื้อเป็น VAT ปกติ

การบันทึกบัญชีในระบบ:
```
Dr. Inventory Account        10,700
   Cr. Supplier A                      10,700
   
(ระบบจะบันทึกภาษีซื้อโดยอัตโนมัติ)
Dr. Input VAT                   700
   Cr. Inventory Account              700
```

### 2.2 การบันทึก Payment Entry สำหรับการชำระเงินค่าสินค้า (VAT ปกติ)

เมื่อต้องการชำระเงินให้กับ Supplier A สำหรับรายการซื้อสินค้าข้างต้น

#### ขั้นตอนการบันทึก Payment Entry:

1. ไปที่ Accounting > Payment Entry > New
2. กรอกข้อมูลพื้นฐาน:
   - Payment Type: Pay
   - Party Type: Supplier
   - Party: Supplier A
   - Party Name: จะแสดงโดยอัตโนมัติ
   - Company: บริษัทของคุณ
   - Posting Date: วันที่ชำระเงิน
3. ในส่วน Accounting Dimensions:
   - Mode of Payment: เลือกวิธีการชำระเงิน
   - Paid Amount: 10,700 (จำนวนเงินที่ชำระ)
   - Account Paid From: เลือกบัญชีที่ใช้ชำระเงิน (เช่น เงินสด หรือธนาคาร)
4. ในส่วน References:
   - Allocate: กดปุ่ม "Get Outstanding Journal Entries" หรือเพิ่มรายการเอง
   - เลือก Journal Entry ที่ต้องการชำระเงิน
   - อัพเดท Allocated Amount เป็น 10,700
5. บันทึกและกด Submit

การบันทึกบัญชีในระบบ:
```
Dr. Supplier A              10,700
   Cr. Bank/Cash Account            10,700
```

## 3. กรณีที่ 2: การบันทึกรายการขายสินค้าด้วย Journal Entry และรับชำระเงินด้วย Payment Entry (VAT ปกติ)

### 3.1 การบันทึก Journal Entry สำหรับการขายสินค้า (VAT ปกติ)

สมมติว่าบริษัทของคุณขายสินค้าให้กับ Customer A มูลค่า 10,000 บาท (ไม่รวมภาษี) และมีภาษีมูลค่าเพิ่ม 7% (700 บาท) รวมเป็น 10,700 บาท โดยได้ออกใบกำกับภาษีเรียบร้อยแล้ว

#### ขั้นตอนการบันทึก Journal Entry:

1. ไปที่ Accounting > Journal Entry > New
2. กรอกข้อมูลพื้นฐาน:
   - Company: บริษัทของคุณ
   - Posting Date: วันที่ทำรายการ
   - Voucher Type: เลือก "Journal Entry"
   - Reference Number: อ้างอิงเลขที่เอกสาร (ถ้ามี)
3. ในส่วน Accounts บันทึกรายการบัญชีดังนี้:

   | Account | Debit | Credit | Party Type | Party |
   |---------|-------|--------|------------|-------|
   | Customer A | 10,700 | 0 | Customer | Customer A |
   | Sales Account | 0 | 10,000 | | |
   | Output VAT | 0 | 700 | | |

4. ในแท็บ Tax Invoice กรอกข้อมูล:
   - Company Tax Address: เลือกที่อยู่ของบริษัท
   - เพิ่มรายการใน Tax Invoice Details:
     - Customer: Customer A
     - Tax Invoice Number: เลขที่ใบกำกับภาษี
     - Tax Invoice Date: วันที่ใบกำกับภาษี
     - Tax Base Amount: 10,000 (จำนวนเงินก่อนภาษี)
     - Tax Amount: 700 (จำนวนภาษี)
5. บันทึกและกด Submit

หลังจากบันทึก Journal Entry ระบบจะสร้าง Sales Tax Invoice โดยอัตโนมัติ และบันทึกภาษีขายเป็น VAT ปกติ

การบันทึกบัญชีในระบบ:
```
Dr. Customer A              10,700
   Cr. Sales Account                 10,000
   Cr. Output VAT                       700
```

### 3.2 การบันทึก Payment Entry สำหรับการรับชำระเงินค่าสินค้า (VAT ปกติ)

เมื่อได้รับชำระเงินจาก Customer A สำหรับรายการขายสินค้าข้างต้น

#### ขั้นตอนการบันทึก Payment Entry:

1. ไปที่ Accounting > Payment Entry > New
2. กรอกข้อมูลพื้นฐาน:
   - Payment Type: Receive
   - Party Type: Customer
   - Party: Customer A
   - Party Name: จะแสดงโดยอัตโนมัติ
   - Company: บริษัทของคุณ
   - Posting Date: วันที่รับชำระเงิน
3. ในส่วน Accounting Dimensions:
   - Mode of Payment: เลือกวิธีการรับชำระเงิน
   - Received Amount: 10,700 (จำนวนเงินที่รับชำระ)
   - Account Paid To: เลือกบัญชีที่รับชำระเงิน (เช่น เงินสด หรือธนาคาร)
4. ในส่วน References:
   - Allocate: กดปุ่ม "Get Outstanding Journal Entries" หรือเพิ่มรายการเอง
   - เลือก Journal Entry ที่ต้องการรับชำระเงิน
   - อัพเดท Allocated Amount เป็น 10,700
5. บันทึกและกด Submit

การบันทึกบัญชีในระบบ:
```
Dr. Bank/Cash Account       10,700
   Cr. Customer A                    10,700
```

## 4. กรณีที่ 3: การบันทึกรายการซื้อบริการด้วย Journal Entry และชำระเงินด้วย Payment Entry (Undue VAT)

### 4.1 การบันทึก Journal Entry สำหรับการซื้อบริการ (Undue VAT)

สมมติว่าบริษัทของคุณซื้อบริการจาก Supplier B มูลค่า 20,000 บาท (ไม่รวมภาษี) และมีภาษีมูลค่าเพิ่ม 7% (1,400 บาท) รวมเป็น 21,400 บาท โดยยังไม่ได้รับใบกำกับภาษี (หรือยังไม่ได้ชำระเงิน)

#### ขั้นตอนการบันทึก Journal Entry:

1. ไปที่ Accounting > Journal Entry > New
2. กรอกข้อมูลพื้นฐาน:
   - Company: บริษัทของคุณ
   - Posting Date: วันที่ทำรายการ
   - Voucher Type: เลือก "Journal Entry"
   - Reference Number: อ้างอิงเลขที่เอกสาร (ถ้ามี)
3. ในส่วน Accounts บันทึกรายการบัญชีดังนี้:

   | Account | Debit | Credit | Party Type | Party |
   |---------|-------|--------|------------|-------|
   | Service Expense Account | 21,400 | 0 | | |
   | Supplier B | 0 | 21,400 | Supplier | Supplier B |

4. ในแท็บ Tax Invoice กรอกข้อมูล:
   - Company Tax Address: เลือกที่อยู่ของบริษัท
   - เพิ่มรายการใน Tax Invoice Details:
     - Supplier: Supplier B
     - Tax Invoice Number: เว้นว่างไว้ (หรือระบุเลขที่ใบแจ้งหนี้)
     - Tax Invoice Date: เว้นว่างไว้ (หรือระบุวันที่ใบแจ้งหนี้)
     - Tax Base Amount: 20,000 (จำนวนเงินก่อนภาษี)
     - Tax Amount: 1,400 (จำนวนภาษี)
5. บันทึกและกด Submit

หลังจากบันทึก Journal Entry ระบบจะสร้าง Purchase Tax Invoice โดยอัตโนมัติ และบันทึกภาษีซื้อเป็น Undue VAT

การบันทึกบัญชีในระบบ:
```
Dr. Service Expense Account    21,400
   Cr. Supplier B                        21,400
   
(ระบบจะบันทึกภาษีซื้อยังไม่ถึงกำหนดโดยอัตโนมัติ)
Dr. Undue Input VAT              1,400
   Cr. Service Expense Account           1,400
```

### 4.2 การบันทึก Payment Entry สำหรับการชำระเงินค่าบริการและรับใบกำกับภาษี (Undue VAT → VAT)

เมื่อต้องการชำระเงินให้กับ Supplier B สำหรับรายการซื้อบริการข้างต้น และได้รับใบกำกับภาษีแล้ว

#### ขั้นตอนการบันทึก Payment Entry:

1. ไปที่ Accounting > Payment Entry > New
2. กรอกข้อมูลพื้นฐาน:
   - Payment Type: Pay
   - Party Type: Supplier
   - Party: Supplier B
   - Party Name: จะแสดงโดยอัตโนมัติ
   - Company: บริษัทของคุณ
   - Posting Date: วันที่ชำระเงิน
3. ในส่วน Accounting Dimensions:
   - Mode of Payment: เลือกวิธีการชำระเงิน
   - Paid Amount: 21,400 (จำนวนเงินที่ชำระ)
   - Account Paid From: เลือกบัญชีที่ใช้ชำระเงิน (เช่น เงินสด หรือธนาคาร)
4. ในส่วน References:
   - Allocate: กดปุ่ม "Get Outstanding Journal Entries" หรือเพิ่มรายการเอง
   - เลือก Journal Entry ที่ต้องการชำระเงิน
   - อัพเดท Allocated Amount เป็น 21,400
5. **สำคัญ**: เลือก "Has Purchase Tax Invoice"
6. กรอกข้อมูลใบกำกับภาษี:
   - Tax Invoice Number: เลขที่ใบกำกับภาษี
   - Tax Invoice Date: วันที่ใบกำกับภาษี
7. บันทึกและกด Submit

การบันทึกบัญชีในระบบ:
```
Dr. Supplier B                21,400
   Cr. Bank/Cash Account              21,400
   
(ระบบจะล้างรายการ Undue VAT และบันทึกเป็น VAT ปกติ)
Dr. Input VAT                   1,400
   Cr. Undue Input VAT                 1,400
```

## 5. กรณีที่ 4: การบันทึกรายการขายบริการด้วย Journal Entry และรับชำระเงินด้วย Payment Entry (Undue VAT)

### 5.1 การบันทึก Journal Entry สำหรับการขายบริการ (Undue VAT)

สมมติว่าบริษัทของคุณขายบริการให้กับ Customer B มูลค่า 20,000 บาท (ไม่รวมภาษี) และมีภาษีมูลค่าเพิ่ม 7% (1,400 บาท) รวมเป็น 21,400 บาท โดยยังไม่ได้รับชำระเงิน

#### ขั้นตอนการบันทึก Journal Entry:

1. ไปที่ Accounting > Journal Entry > New
2. กรอกข้อมูลพื้นฐาน:
   - Company: บริษัทของคุณ
   - Posting Date: วันที่ทำรายการ
   - Voucher Type: เลือก "Journal Entry"
   - Reference Number: อ้างอิงเลขที่เอกสาร (ถ้ามี)
3. ในส่วน Accounts บันทึกรายการบัญชีดังนี้:

   | Account | Debit | Credit | Party Type | Party |
   |---------|-------|--------|------------|-------|
   | Customer B | 21,400 | 0 | Customer | Customer B |
   | Service Income Account | 0 | 20,000 | | |
   | Undue Output VAT | 0 | 1,400 | | |

4. ในแท็บ Tax Invoice กรอกข้อมูล:
   - Company Tax Address: เลือกที่อยู่ของบริษัท
   - เพิ่มรายการใน Tax Invoice Details:
     - Customer: Customer B
     - Tax Invoice Number: เลขที่ใบกำกับภาษี
     - Tax Invoice Date: วันที่ใบกำกับภาษี
     - Tax Base Amount: 20,000 (จำนวนเงินก่อนภาษี)
     - Tax Amount: 1,400 (จำนวนภาษี)
5. บันทึกและกด Submit

หลังจากบันทึก Journal Entry ระบบจะสร้าง Sales Tax Invoice โดยอัตโนมัติ และบันทึกภาษีขายเป็น Undue VAT

การบันทึกบัญชีในระบบ:
```
Dr. Customer B                21,400
   Cr. Service Income Account         20,000
   Cr. Undue Output VAT                 1,400
```

### 5.2 การบันทึก Payment Entry สำหรับการรับชำระเงินค่าบริการ (Undue VAT → VAT)

เมื่อได้รับชำระเงินจาก Customer B สำหรับรายการขายบริการข้างต้น

#### ขั้นตอนการบันทึก Payment Entry:

1. ไปที่ Accounting > Payment Entry > New
2. กรอกข้อมูลพื้นฐาน:
   - Payment Type: Receive
   - Party Type: Customer
   - Party: Customer B
   - Party Name: จะแสดงโดยอัตโนมัติ
   - Company: บริษัทของคุณ
   - Posting Date: วันที่รับชำระเงิน
3. ในส่วน Accounting Dimensions:
   - Mode of Payment: เลือกวิธีการรับชำระเงิน
   - Received Amount: 21,400 (จำนวนเงินที่รับชำระ)
   - Account Paid To: เลือกบัญชีที่รับชำระเงิน (เช่น เงินสด หรือธนาคาร)
4. ในส่วน References:
   - Allocate: กดปุ่ม "Get Outstanding Journal Entries" หรือเพิ่มรายการเอง
   - เลือก Journal Entry ที่ต้องการรับชำระเงิน
   - อัพเดท Allocated Amount เป็น 21,400
5. **สำคัญ**: เลือก "Has Sales Tax Invoice"
6. บันทึกและกด Submit

การบันทึกบัญชีในระบบ:
```
Dr. Bank/Cash Account         21,400
   Cr. Customer B                      21,400
   
(ระบบจะล้างรายการ Undue VAT และบันทึกเป็น VAT ปกติ)
Dr. Undue Output VAT           1,400
   Cr. Output VAT                       1,400
```

## 6. ข้อควรระวังในการบันทึกรายการ

1. **การเลือกประเภทของภาษี**:
   - การซื้อ/ขายสินค้า: ควรใช้ VAT ปกติ
   - การซื้อ/ขายบริการที่ยังไม่ได้รับ/ออกใบกำกับภาษี: ควรใช้ Undue VAT

2. **การบันทึก Journal Entry**:
   - ไม่จำเป็นต้องเพิ่มบรรทัดรายการภาษีใน Journal Entry
   - ระบบจะคำนวณและบันทึกภาษีให้อัตโนมัติเมื่อคุณระบุ Tax Base Amount ในแท็บ Tax Invoice

3. **การบันทึก Payment Entry**:
   - กรณี Undue VAT: ต้องเลือก "Has Purchase Tax Invoice" หรือ "Has Sales Tax Invoice" เพื่อให้ระบบล้างรายการ Undue VAT และบันทึกเป็น VAT ปกติ

4. **การตรวจสอบรายการ**:
   - ตรวจสอบรายงานภาษีซื้อ/ภาษีขายเป็นประจำ เพื่อให้แน่ใจว่าข้อมูลถูกต้อง
   - ตรวจสอบบัญชีแยกประเภทสำหรับ VAT และ Undue VAT เพื่อให้แน่ใจว่าการล้างรายการเป็นไปอย่างถูกต้อง
