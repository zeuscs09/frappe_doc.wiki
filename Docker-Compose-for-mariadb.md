# การติดตั้ง MariaDB ด้วย Docker Compose

## ขั้นตอนการติดตั้ง

### 1. สร้างโครงสร้างโฟลเดอร์

```bash
mkdir -p data conf logs initdb
```

### 2. สร้างไฟล์ docker-compose.yml

```yaml
version: '3.8'

services:
  mariadb:
    image: mariadb:latest
    container_name: mariadb
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: your_root_password  # เปลี่ยนรหัสผ่าน root
    ports:
      - "3306:3306"                           # เปิดให้เข้าถึงได้จากทุก IP
    volumes:
      - ./data:/var/lib/mysql                  # เก็บข้อมูล database
      - ./conf:/etc/mysql/conf.d               # เก็บไฟล์ configuration
      - ./logs:/var/log/mysql                  # เก็บ log files
      - ./initdb:/docker-entrypoint-initdb.d   # สคริปต์เริ่มต้นสำหรับสร้างฐานข้อมูล
```

### 3. รันคำสั่งเพื่อเริ่ม MariaDB

```bash
docker-compose up -d
```

### 4. ตรวจสอบสถานะ container

```bash
docker-compose ps
```

### 5. ดู logs

```bash
docker-compose logs -f
```

## การใช้งานเบื้องต้น

### 1. เข้าสู่ MariaDB

```bash
docker exec -it mariadb mysql -u root -p
```

### 2. คำสั่งพื้นฐาน SQL

สร้างฐานข้อมูล:
```sql
CREATE DATABASE your_database;
```

สร้างผู้ใช้และให้สิทธิ์:
```sql
CREATE USER 'your_user'@'%' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON your_database.* TO 'your_user'@'%';
FLUSH PRIVILEGES;
```

### 3. การจัดการ Container

หยุดการทำงาน:
```bash
docker-compose stop
```

เริ่มการทำงาน:
```bash
docker-compose start
```

รีสตาร์ท:
```bash
docker-compose restart
```

## โครงสร้างโฟลเดอร์

```
.
├── docker-compose.yml
├── data/           # ข้อมูลฐานข้อมูล
├── conf/          # ไฟล์ configuration
├── logs/          # log files
└── initdb/        # SQL scripts สำหรับเริ่มต้น
```

## หมายเหตุ

* การตั้งค่า port `3306:3306` จะทำให้สามารถเข้าถึง MariaDB ได้จากทุก IP
* สำหรับระบบ Production ควรพิจารณาเรื่องความปลอดภัยเพิ่มเติม
* ข้อมูลทั้งหมดจะถูกเก็บไว้ในโฟลเดอร์ที่กำหนดบนเครื่อง host
* หากต้องการเพิ่ม SQL scripts ที่จะรันตอนเริ่มต้น container ให้วางไฟล์ .sql ไว้ในโฟลเดอร์ initdb/