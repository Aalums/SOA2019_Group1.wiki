![](https://github.com/Aalums/SOA2019_Group1/blob/master/SOA/EventsActions_deleteMenu.PNG)

# Detailed Actions
* Action: เข้าเว็บไซต์
  * Description : Eye เข้าเว็บไซต์เพื่อเข้ามาแก้ไขเมนูอาหาร ต้องเข้าสู่ระบบก่อนจัดการเมนูอาหารของอาย โดยใช้ข้อมูล 2 อย่างได้แก่
    * email : eyenach@gmail.com
    * password : eyenach
  * Input  - email, password
  * Output - แสดงผลปุ่มรูปโปรไฟล์ด้านขวาบนสุด และประเภทเมนูอาหาร ได้แก่ ต้ม ผัด แกง ทอด

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลประเภทอาหาร | GET/Category  | Menu | GET/Category | ประเภทของอาหาร | แสดงข้อความ "ไม่พบข้อมูล" |
| ดึงข้อมูลผู้ใช้ | GET/Member/:id/Profile  | Member | GET/Member/eyenach/Profile | แสดงรูปโปรไฟล์ | แสดงข้อความ "ไม่พบข้อมูลผู้ใช้" |

***

* Action: กดโปรไฟล์
  * Description : Eye ต้องกดปุ่มรูปโปรไฟล์เพื่อลบเมนูอาหาร
  * Input  - ไม่มี
  * Output - แสดง Drop-down list ได้แก่
    * จัดการโปรไฟล์
    * จัดการเมนูอาหาร
    * ออกจากระบบ

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| - | - | - | - | - | - |

***

* Action: กดจัดการเมนูอาหาร
  * Description : Eye ต้องกดปุ่มจัดการเมนูอาหารเพื่อลบเมนูอาหาร
  * Input  - ไม่มี
  * Output - แสดง เมนูอาหารของ Eye ที่สร้างไว้

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลเมนูอาหาร | GET/Member/:id/Menu | Menu | GET/Member/eyenach/Menu | Lists เมนูของ Eye | แสดงข้อความ "ไม่พบข้อมูล" |
***

* Action: กดเมนูอาหาร
  * Description : Eye กดปุ่มลบอาหารของเมนู ไก่ทอด
  * Input  - idของเมนูไก่ทอดที่ Eye เลือกลบ
  * Output - แสดงรายละเอียดของเมนูอาหารไก่ทอดที่ Eye เลือก ได้แก่
    * ชื่อเมนูอาหาร : ไก่ทอด
    * เวลาในการทำอาหาร : 30 นาที
    * ส่วนประกอบ : น้ำมัน, น่องไก่ 3 ชิ้น
    * ขั้นตอนการทำอาหาร : 
      1. ตั้งน้ำมันให้ร้อนจนเดือด
      2. นำไก่ลงไปทอดให้เหลืองกรอบ
      3. นำไก่ที่ทอดเรียบร้อยมาสะเด็ดน้ำมัน

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลเมนูอาหาร | GET/Menu/:id/MenuDetail | Menu | GET/Menu/F0000001/MenuDetail | รายละเอียดเมนูอาหารที่เลือก (ไก่ทอด) | แสดงข้อความ "ไม่พบข้อมูล" |

***

* Action: กดปุ่มลบ
  * Description : Eye กดปุ่มลบ จากนั้นจะมีdialogเพื่อยืนยันการลบเมนูแสดงขึ้นมา มีตัวเลือกคือ ยืนยัน และ ยกเลิก 
  * Input  - ไม่มี
  * Output - ไม่มี

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| - | - | - | - | - | - |

***

* Action: กดปุ่มยืนยัน
  * Description : Eye ยืนยันการลบเมนูไก่ทอด โดยกด ยืนยัน ในdialogที่แสดงขึ้นมา
  * Input  - idของเมนูไก่ทอดที่ Eye เลือกลบ
  * Output - แสดง เมนูอาหารของ Eye ที่สร้างไว้

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ลบข้อมูล | Delete/Menu/:id | Manage Menu | DELETE/Menu/F0000001 | แสดงข้อความ "ลบข้อมูลสำเร็จ" และไปยังหน้าแสดงเมนูอาหารของ Eye | แสดงข้อความ "ลบข้อมูลไม่สำเร็จ" |
| ดึงข้อมูลเมนูอาหาร | GET/Member/:id/Menu | Menu | GET/Member/eyenach/Menu | Lists เมนูของ Eye ที่แก้ไขข้อมูลแล้ว | แสดงข้อความ "ไม่พบข้อมูล" |

***