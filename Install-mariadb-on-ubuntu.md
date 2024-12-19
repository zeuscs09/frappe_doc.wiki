# วิธีการติดตั้ง MariaDB บน Ubuntu

## ขั้นตอนที่ 1: อัปเดตระบบ

```bash
sudo apt update
sudo apt upgrade -y
```

## ขั้นตอนที่ 2: ติดตั้ง MariaDB

```bash
sudo apt install mariadb-server mariadb-client -y
```

## ขั้นตอนที่ 3: ตรวจสอบสถานะการทำงาน

```bash
sudo systemctl status mariadb
```

## ขั้นตอนที่ 4: เริ่มใช้งาน MariaDB และตั้งค่าให้เริ่มต้นอัตโนมัติ

```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

## ขั้นตอนที่ 5: ตั้งค่าความปลอดภัยเบื้องต้น

รันคำสั่งต่อไปนี้เพื่อตั้งค่าความปลอดภัย:

```bash
sudo mysql_secure_installation
```

ระบบจะถามคำถามต่อไปนี้:
1. Enter current password for root: (กด Enter เนื่องจากยังไม่มีรหัสผ่าน)
2. Set root password? [Y/n]: Y (แนะนำให้ตั้งรหัสผ่าน)
3. Remove anonymous users? [Y/n]: Y 
4. Disallow root login remotely? [Y/n]: Y
5. Remove test database? [Y/n]: Y
6. Reload privilege tables now? [Y/n]: Y

## ขั้นตอนที่ 6: เข้าสู่ระบบ MariaDB

```bash
sudo mysql -u root -p
```

หรือหากต้องการเข้าโดยไม่ใช้รหัสผ่าน (ไม่แนะนำสำหรับเซิร์ฟเวอร์จริง):

```bash
sudo mysql
```

## ขั้นตอนที่ 7: คำสั่งพื้นฐานสำหรับการจัดการฐานข้อมูล

1. แสดงฐานข้อมูลทั้งหมด:
```sql
SHOW DATABASES;
```

2. สร้างฐานข้อมูลใหม่:
```sql
CREATE DATABASE ชื่อฐานข้อมูล;
```

3. สร้างผู้ใช้ใหม่:
```sql
CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';
```

4. ให้สิทธิ์กับผู้ใช้:
```sql
GRANT ALL PRIVILEGES ON ชื่อฐานข้อมูล.* TO 'username'@'localhost';
FLUSH PRIVILEGES;
```

5. ออกจาก MariaDB:
```sql
EXIT;
```

## การตั้งค่าเพิ่มเติม (Optional)

### แก้ไขการตั้งค่า MariaDB
```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

### รีสตาร์ท MariaDB หลังการตั้งค่า
```bash
sudo systemctl restart mariadb
```

### ตรวจสอบพอร์ตที่ใช้งาน
```bash
sudo netstat -tlnp | grep mysql
```

## การแก้ไขปัญหาเบื้องต้น

1. ตรวจสอบ log:
```bash
sudo tail -f /var/log/mysql/error.log
```

2. ตรวจสอบการใช้งานหน่วยความจำ:
```bash
sudo mysqladmin status
```

3. ตรวจสอบ process ที่กำลังทำงาน:
```sql
SHOW PROCESSLIST;
```
