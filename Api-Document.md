# Frappe Framework API Documentation

## สารบัญ
1. [การยืนยันตัวตน (Authentication)](#การยืนยันตัวตน-authentication)
2. [API Endpoints พื้นฐาน](#api-endpoints-พื้นฐาน)
3. [การจัดการข้อมูล (Data Management)](#การจัดการข้อมูล-data-management)
4. [ตัวอย่างการใช้งาน](#ตัวอย่างการใช้งาน)
5. [ข้อควรระวัง](#ข้อควรระวัง)

## การยืนยันตัวตน (Authentication)

### การขอ Token
```bash
# Basic Authentication
curl -X POST \
  'https://your-site.com/api/method/login' \
  --data-raw '{
    "usr": "username",
    "pwd": "password"
  }'
```

### การใช้ Token
```bash
# ใส่ Token ใน Header
curl -H "Authorization: token api_key:api_secret" \
  'https://your-site.com/api/resource/DocType'
```

## API Endpoints พื้นฐาน

### 1. Resource API
- GET `/api/resource/{doctype}` - ดึงรายการทั้งหมด
- GET `/api/resource/{doctype}/{name}` - ดึงข้อมูลเฉพาะรายการ
- POST `/api/resource/{doctype}` - สร้างรายการใหม่
- PUT `/api/resource/{doctype}/{name}` - อัพเดทรายการ
- DELETE `/api/resource/{doctype}/{name}` - ลบรายการ

### 2. Method API
- POST `/api/method/{method-name}` - เรียกใช้ Custom Method

## การจัดการข้อมูล (Data Management)

### การดึงข้อมูล (GET)
```python
# ดึงรายการทั้งหมด
GET /api/resource/Todo
{
    "filters": [["status", "=", "Open"]],
    "fields": ["name", "description", "status"],
    "limit": 20,
    "order_by": "creation desc"
}

# ดึงข้อมูลเฉพาะรายการ
GET /api/resource/Todo/TODO00001
```

### การสร้างข้อมูล (POST)
```python
POST /api/resource/Todo
{
    "description": "New Task",
    "status": "Open",
    "priority": "Medium"
}
```

### การอัพเดทข้อมูล (PUT)
```python
PUT /api/resource/Todo/TODO00001
{
    "status": "Completed",
    "completion_date": "2024-03-20"
}
```

### การลบข้อมูล (DELETE)
```python
DELETE /api/resource/Todo/TODO00001
```

## ตัวอย่างการใช้งาน

### Python Example
```python
import requests
import json

def frappe_api_call():
    # ตั้งค่า headers
    headers = {
        'Authorization': 'token api_key:api_secret',
        'Content-Type': 'application/json'
    }
    
    # ดึงข้อมูล
    response = requests.get(
        'https://your-site.com/api/resource/Todo',
        headers=headers
    )
    
    return response.json()
```

### JavaScript Example
```javascript
async function frappeApiCall() {
    // ตั้งค่า headers
    const headers = {
        'Authorization': 'token api_key:api_secret',
        'Content-Type': 'application/json'
    };
    
    // ดึงข้อมูล
    const response = await fetch(
        'https://your-site.com/api/resource/Todo',
        { headers }
    );
    
    return await response.json();
}
```

## การจัดการ Errors

### HTTP Status Codes
- 200: Success
- 401: Authentication Error
- 403: Permission Error
- 404: Not Found
- 417: Validation Error
- 500: Server Error

### Error Response Format
```json
{
    "exc": "Exception details",
    "exc_type": "ValidationError",
    "message": "Error message"
}
```

## ข้อควรระวัง

1. **การยืนยันตัวตน**
   - เก็บ API key และ secret ให้ปลอดภัย
   - ใช้ HTTPS เท่านั้นในการเรียก API
   - หมั่นเปลี่ยน API key เป็นระยะ

2. **Rate Limiting**
   - ระวังการเรียก API ถี่เกินไป
   - ตรวจสอบ rate limit ของ server

3. **Data Validation**
   - ตรวจสอบข้อมูลก่อนส่งไปยัง API
   - จัดการ error cases ให้ครบถ้วน

4. **Permission**
   - ตรวจสอบสิทธิ์การเข้าถึงของ API key
   - กำหนดสิทธิ์ให้เหมาะสมกับการใช้งาน

## เพิ่มเติม
- [Frappe REST API Documentation](https://frappeframework.com/docs/user/en/api/rest)
- [Authentication](https://frappeframework.com/docs/user/en/api/authentication)
- [Common Issues & Solutions](https://frappeframework.com/docs/user/en/api/common-issues)

---
*เอกสารนี้เป็นเพียงคู่มือเบื้องต้น สำหรับข้อมูลเพิ่มเติมกรุณาอ้างอิงจากเอกสารอย่างเป็นทางการของ Frappe Framework*
