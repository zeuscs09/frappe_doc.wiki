# การสร้าง Private Key บนเครื่องต้นทาง (Client) เพื่อใช้ SSH เป็น develop บนเซิร์ฟเวอร์ Ubuntu

การสร้าง Private Key (.pem) บนเครื่องต้นทาง (Client) และให้เซิร์ฟเวอร์ Ubuntu รู้จักว่าคุณคือ develop นั้น ทำได้โดยใช้ SSH Key Pair ซึ่งประกอบด้วย Private Key และ Public Key

## ขั้นตอนหลัก
1. สร้าง SSH Key บนเครื่องต้นทาง
2. นำ Public Key (.pub) ไปเพิ่มในบัญชี develop บนเซิร์ฟเวอร์
3. เชื่อมต่อ SSH โดยใช้ Private Key

---

## 1. สร้าง Private Key บนเครื่องต้นทาง

รันคำสั่งต่อไปนี้บนเครื่องต้นทาง (Client):

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_develop
```

### คำอธิบาย:
- `-t rsa` → ใช้ RSA key
- `-b 4096` → ใช้ความยาว 4096-bit (ปลอดภัยขึ้น)
- `-f ~/.ssh/id_rsa_develop` → ตั้งชื่อไฟล์เป็น id_rsa_develop

📌 เมื่อถูกถามว่า `Enter passphrase` ให้กด `Enter` (หรือใส่รหัสผ่านเพื่อเพิ่มความปลอดภัย)

✅ หลังจากรันคำสั่ง จะได้ 2 ไฟล์:
- `~/.ssh/id_rsa_develop` → Private Key (เก็บไว้ที่เครื่องของคุณ)
- `~/.ssh/id_rsa_develop.pub` → Public Key (ส่งไปที่เซิร์ฟเวอร์)

---

## 2. คัดลอก Public Key ไปที่เซิร์ฟเวอร์

ใช้ `ssh-copy-id` เพื่อคัดลอก Public Key ไปยังบัญชี `develop` บนเซิร์ฟเวอร์:

```bash
ssh-copy-id -i ~/.ssh/id_rsa_develop.pub develop@server_ip
```

🔹 ตัวอย่าง:

```bash
ssh-copy-id -i ~/.ssh/id_rsa_develop.pub develop@192.168.1.100
```

✔️ คำสั่งนี้จะคัดลอก Public Key (.pub) ไปที่:

```plaintext
/home/develop/.ssh/authorized_keys
```

✅ ตอนนี้เซิร์ฟเวอร์ Ubuntu รู้จักว่าเครื่องต้นทางที่มี `id_rsa_develop` คือ `develop`

---

## 3. ตั้งค่าการอนุญาตไฟล์ (ถ้า `ssh-copy-id` ใช้ไม่ได้)

หาก `ssh-copy-id` ใช้ไม่ได้ ให้คัดลอก Public Key ด้วย `scp` และตั้งค่าด้วยตนเอง:

```bash
scp ~/.ssh/id_rsa_develop.pub develop@server_ip:~/
ssh develop@server_ip
mkdir -p ~/.ssh
cat ~/id_rsa_develop.pub >> ~/.ssh/authorized_keys
rm ~/id_rsa_develop.pub
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

---

## 4. เชื่อมต่อไปยังเซิร์ฟเวอร์ด้วย Private Key

ตอนนี้คุณสามารถใช้ Private Key (`id_rsa_develop`) เพื่อ SSH เข้าไปที่ `develop@server_ip` ได้โดยไม่ต้องใช้รหัสผ่าน:

```bash
ssh -i ~/.ssh/id_rsa_develop develop@server_ip
```

🔹 ตัวอย่าง:

```bash
ssh -i ~/.ssh/id_rsa_develop develop@192.168.1.100
```

✅ ถ้าเชื่อมต่อสำเร็จ แสดงว่าทุกอย่างตั้งค่าเรียบร้อยแล้ว 🎉

---

## 5. ใช้ SSH Config เพื่อให้พิมพ์คำสั่งสั้นลง

ถ้าคุณต้องการให้ SSH ใช้งานง่ายขึ้นโดยไม่ต้องระบุ `-i ~/.ssh/id_rsa_develop` ทุกครั้ง ให้สร้างไฟล์ `~/.ssh/config` บนเครื่องต้นทาง:

```bash
nano ~/.ssh/config
```

เพิ่มบรรทัดต่อไปนี้:

```plaintext
Host myserver
    HostName 192.168.1.100
    User develop
    IdentityFile ~/.ssh/id_rsa_develop
```

✔️ จากนี้ไปคุณสามารถ SSH ได้ง่ายขึ้นโดยใช้:

```bash
ssh myserver
```

---

## 🎯 สรุป

✅ เครื่องต้นทาง → สร้าง Private Key (`id_rsa_develop`) และ Public Key (`id_rsa_develop.pub`)
✅ เครื่องปลายทาง (Ubuntu) → เพิ่ม Public Key ลงใน `~/.ssh/authorized_keys` ของ `develop`
✅ ใช้ `ssh-copy-id` (ง่ายสุด) → `ssh-copy-id -i ~/.ssh/id_rsa_develop.pub develop@server_ip`
✅ ใช้ `ssh -i ~/.ssh/id_rsa_develop develop@server_ip` เพื่อเชื่อมต่อ
✅ ตั้งค่า SSH Config เพื่อให้ใช้คำสั่งสั้นลง

