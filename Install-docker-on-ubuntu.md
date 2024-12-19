# วิธีการติดตั้ง Docker และ Docker Compose บน Ubuntu

## ขั้นตอนที่ 1: อัปเดตระบบ

เริ่มต้นด้วยการอัปเดตแพ็คเกจของระบบ:

```bash
sudo apt update
sudo apt upgrade -y
```

## ขั้นตอนที่ 2: ติดตั้งแพ็คเกจที่จำเป็น

ติดตั้งแพ็คเกจเพื่อจัดการ Docker repository:

```bash
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
```

## ขั้นตอนที่ 3: เพิ่ม Docker GPG Key

เพิ่ม GPG Key อย่างเป็นทางการของ Docker:

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

## ขั้นตอนที่ 4: เพิ่ม Docker Repository

เพิ่มแหล่งที่มาของ Docker เข้าไปในระบบ:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

## ขั้นตอนที่ 5: ติดตั้ง Docker

อัปเดตแพ็คเกจอีกครั้งและติดตั้ง Docker:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

## ขั้นตอนที่ 6: ตรวจสอบการติดตั้ง Docker

ตรวจสอบว่า Docker ติดตั้งเรียบร้อยแล้ว:

```bash
docker --version
```

## ขั้นตอนที่ 7: เพิ่มผู้ใช้ในกลุ่ม Docker (Optional)

หากต้องการใช้งาน Docker โดยไม่ต้องใช้ sudo ทุกครั้ง:

```bash
sudo usermod -aG docker $USER
```

**ล็อกเอาต์และล็อกอินใหม่** หรือใช้คำสั่ง:

```bash
newgrp docker
```

## ขั้นตอนที่ 8: ติดตั้ง Docker Compose

1. **ดาวน์โหลด Docker Compose:**

```bash
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

2. **ตั้งค่าการรันไฟล์:**

```bash
sudo chmod +x /usr/local/bin/docker-compose
```

3. **ตรวจสอบการติดตั้ง:**

```bash
docker-compose --version
```

## ขั้นตอนที่ 9: ทดสอบการใช้งาน

1. ทดสอบ Docker:

```bash
docker run hello-world
```

2. ทดสอบ Docker Compose ด้วยไฟล์ docker-compose.yml ตัวอย่าง:

```yaml
version: '3.8'
services:
  hello-world:
    image: hello-world
```

ใช้คำสั่ง:

```bash
docker-compose up
```

## หมายเหตุ

หากพบปัญหาในการรัน Docker ให้ตรวจสอบสถานะด้วย:

```bash
sudo systemctl status docker
```

หากต้องการดู log ของ Docker:

```bash
sudo journalctl -u docker
```

## แหล่งข้อมูลเพิ่มเติม
* Docker Documentation