# ขั้นตอนการ Restore Frappe Site

## 1. เตรียมไฟล์ที่ใช้ในการ Restore
- ไฟล์ฐานข้อมูล: database.sql.gz
- ไฟล์ Private: private-file.tar
- ไฟล์ Public: public-file.tar
- ไฟล์การตั้งค่า: site_config_backup.json

## 2. Restore ฐานข้อมูล
ไปที่โฟลเดอร์ frappe-bench แล้วรันคำสั่ง:

```bash
cd ~/frappe-bench
bench --site ชื่อ-site restore /path/to/database.sql.gz
```

ตัวอย่าง:
```bash
bench --site erp-dev.thepractical.co.th restore /path/to/database.sql.gz
```

## 3. Restore ไฟล์ Private
แตกไฟล์ private-file.tar ไปที่โฟลเดอร์ private ของ site:

```bash
tar -xvf /path/to/private-file.tar -C ~/frappe-bench/sites/ชื่อ-site/private/
```

ตัวอย่าง:
```bash
tar -xvf /path/to/private-file.tar -C ~/frappe-bench/sites/erp-dev.thepractical.co.th/private/
```

## 4. Restore ไฟล์ Public
แตกไฟล์ public-file.tar ไปที่โฟลเดอร์ public ของ site:

```bash
tar -xvf /path/to/public-file.tar -C ~/frappe-bench/sites/ชื่อ-site/public/
```

ตัวอย่าง:
```bash
tar -xvf /path/to/public-file.tar -C ~/frappe-bench/sites/erp-dev.thepractical.co.th/public/
```

## 5. Restore ไฟล์ Site Configuration
คัดลอกไฟล์ site_config_backup.json ไปยัง site_config.json:

```bash
cp /path/to/site_config_backup.json ~/frappe-bench/sites/ชื่อ-site/site_config.json
```

ตัวอย่าง:
```bash
cp /path/to/site_config_backup.json ~/frappe-bench/sites/erp-dev.thepractical.co.th/site_config.json
```

## 6. ตั้งค่าสิทธิ์ไฟล์และโฟลเดอร์
รันคำสั่งเพื่อให้ Frappe ทำงานได้ถูกต้อง:

```bash
chown -R frappe:frappe ~/frappe-bench/sites/ชื่อ-site
chmod -R 755 ~/frappe-bench/sites/ชื่อ-site
```

ตัวอย่าง:
```bash
chown -R frappe:frappe ~/frappe-bench/sites/erp-dev.thepractical.co.th
chmod -R 755 ~/frappe-bench/sites/erp-dev.thepractical.co.th
```

## 7. รีสตาร์ท Bench
รีสตาร์ท Frappe Bench เพื่อให้การ Restore มีผล:

```bash
cd ~/frappe-bench
bench restart
```

## 8. ตรวจสอบผลลัพธ์
- เปิดเว็บเบราว์เซอร์และไปยัง URL ของ site เช่น http://erp-dev.thepractical.co.th
- ตรวจสอบข้อมูลและไฟล์ว่าถูกต้องหรือไม่

## คำสั่งสรุปทั้งหมด

```bash
cd ~/frappe-bench
bench --site ชื่อ-site restore /path/to/database.sql.gz
tar -xvf /path/to/private-file.tar -C ~/frappe-bench/sites/ชื่อ-site/private/
tar -xvf /path/to/public-file.tar -C ~/frappe-bench/sites/ชื่อ-site/public/
cp /path/to/site_config_backup.json ~/frappe-bench/sites/ชื่อ-site/site_config.json
chown -R frappe:frappe ~/frappe-bench/sites/ชื่อ-site
chmod -R 755 ~/frappe-bench/sites/ชื่อ-site
bench restart
```

## การตรวจสอบเพิ่มเติม

ตรวจสอบ Logs:
```bash
bench --site ชื่อ-site log
```

ตรวจสอบไฟล์ใน Public และ Private:
```bash
ls ~/frappe-bench/sites/ชื่อ-site/public/files/
ls ~/frappe-bench/sites/ชื่อ-site/private/files/
```

## เสร็จสิ้น

หลังจากทำตามขั้นตอนนี้ ระบบ Frappe ควรถูก Restore และทำงานได้ตามปกติ 🚀