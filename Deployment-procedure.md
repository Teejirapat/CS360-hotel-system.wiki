### 1.เชื่อมต่อ EC2

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/1.JPG)

### 2. check sudo update

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/2.JPG)

### 3. สร้างโฟลเดอร์ webservice และ เข้าโฟลเดอร์ webservice 

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/3.JPG)

### 4. sudo ติดตั้งเครื่องมือ git ให้เป็นเวอร์ชันล่าสุด

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/4.JPG)


### 5. sudo ติดตั้ง python3 
 
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/4.5.JPG)

### 6. ติดตั้ง Library Python3
ใช้คำสั่ง pip3 install flask pymongo requests bcrypt gevent WSGIServer qrcode libscrc uvicorn fastapi

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/6..JPG)

### 7. git clone project จาก https://github.com/Teejirapat/CS360-hotel-system.git ลงเครื่อง

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/5.JPG)

### 8.เข้าสู่ Directory file 
ใช้คำสั่ง cd CS360-hotel-system

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/cd.jpg)


### 9.รัน Server main  
ใช้คำสั่ง python3 servermain.py
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/messageImage_1640084955953.jpg)

### รัน Server Admin
ใช้คำสั่ง python3 serveradmin.py
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/ad.jpg)

### 10. แก้ไข Security group rule โดยเซิฟเวอร์ main จะใช้ port 8082 และ Admin ใช้ port 9000
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/13.JPG)
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/port.jpg)

### 11. ทำการ copy Public addr เพื่อนำไปใช้ในการเข้าสู่หน้า web site
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/11.5.png)

### 12. Deploy เสร็จสิ้นน
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/12.5.png)
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/admin.jpg)

