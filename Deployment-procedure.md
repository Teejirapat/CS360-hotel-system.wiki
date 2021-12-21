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
ใช้คำสั่ง pip3 install flask pymongo requests bcrypt gevent WSGIServer qrcode libscrc

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/6.5.JPG)

### 7. git clone project จาก https://github.com/Teejirapat/CS360-hotel-system.git ลงเครื่อง

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/5.JPG)

### 8.เข้าสู่ Directory file 
ใช้คำสั่ง cd CS360-hotel-system

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/8.5.JPG)

### 9.รัน Server main  
ใช้คำสั่ง python3 servermain.py

### รัน Server Admin
ใช้คำสั่ง python3 serveradmin.py

### 10. แก้ไข Security group rule โดยเซิฟเวอร์ main จะใช้ port 8082 และ Admin ใช้ port 9000
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/13.JPG)
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/10.5.JPG)

### 11. ทำการ copy Public addr เพื่อนำไปใช้ในการเข้าสู่หน้า web site
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/11.5.png)

### 12. Deploy เสร็จสิ้น
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/12.5.png)



### 8. pip3 ติดตั้ง flask และ library ที่ต้องการใช้ในโค้ดต่างๆ 

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/6.JPG)


### 9. คำสั่ง export FLASK_APP=servermain  &  9. รัน flask run --host = 0.0.0.0 

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/12.jpg)

### 10. เช็ค port จากรูปเว็บใช้ port(ip:5000)

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/8.JPG)


### 11. เพื่ม TCP port เข้าไปใน security group inbound rules

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/9.JPG)
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/10.5.JPG)


### 12. เข้าเว็บไซต์ได้โดยการเพิ่ม port(ip:5000)เข้าไป

![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/11.JPG)