1.เชื่อมEC2
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/1.JPG)

2.check sudo update 
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/2.JPG)

3.สร้างโฟลเดอร์webseviceและเข้าโฟรเดอร์websevice 
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/3.JPG)

4.sudo ติดตั้งเครื่องมือ git 
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/4.JPG)


5.sudoติดตั้งpython3 
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/4.5.JPG)


6.git clone project 
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/5.JPG)

7.pip3 ติดตั้งflask และ libraryที่ใช้ในโค้ดต่างๆ 
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/6.JPG)


8.คำสั่งexport FLASK_APP=servermain & 9. รัน flask run --hosy=0.0.0.0 
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/12.jpg)

10.ช็คport จากรูปเว็บใช้ port(ip:5000)
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/8.JPG)


11.เพื่มTCP portเข้าไปในsecurity group inbound rules
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/9.JPG)
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/10.JPG)


12. เข้าเว็บไซต์ได้โดยเพิ่มport(ip:5000)เข้าไป
![](https://github.com/Teejirapat/CS360-hotel-system/blob/main/Wiki_Image/step-deploy-hotel-system/11.JPG)