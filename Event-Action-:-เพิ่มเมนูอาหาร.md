![](https://github.com/Aalums/SOA2019_Group1/blob/master/SOA/EventsActions_addMenu.PNG)


# Detailed Actions

* Action: เข้าเว็บไซต์ (เข้าสู่ระบบ)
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
  * Description : Eye ต้องกดปุ่มรูปโปรไฟล์เพื่อแก้ไขเมนูอาหาร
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
  * Description : Eye ต้องกดปุ่มจัดการเมนูอาหารเพื่อแก้ไขเมนูอาหาร
  * Input  - ไม่มี
  * Output - แสดง เมนูอาหารของ Eye ที่สร้างไว้

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลเมนูอาหาร | GET/Member/:id/Menu | Menu | GET/Member/eyenach/Menu | Lists เมนูของ Eye | แสดงข้อความ "ไม่พบข้อมูล" |

***

* Action: กดบวก
* Description : Eye ต้องการเพิ่มเมนูอาหารของตัวเอง
  * Input  - ไม่มี
  * Output - ไม่มี

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| - | - | - | - | - | - |

***

* Action: กดปุ่มบันทึก
  * Action: กดปุ่มบันทึก
* Description : Eye ต้องการพิ่มเมนูอาหาร แต่ก่อนหน้านั้นต้องกรอกข้อมูลในแบบฟอร์มให้ครบถ้วนก่อน
* ชื่อเมนูอาหาร : ปีกไก่ทอดน้ำปลา
    * เวลาในการทำอาหาร : 20 นาที
    * ส่วนประกอบ : 1.ปีกกลางไก่ 1 กิโลกรัม 2.น้ำปลา 3 ช้อนโต๊ะ 3.ผงปรุงรส 1 ช้อนชา 4.แป้งทอดกรอบ 1/4 ถ้วย
    * ขั้นตอนการทำอาหาร : 1.ล้างปีกไก่ให้สะอาด นำไก่ลงไปหมักกับน้ำปลาและผงปรุงรส หมักทิ้งไว้ 15 นาที 2.หมักเสร็จแล้วก็ตามด้วยแป้งทอดกรอบ คลุกให้เข้ากัน 3.ตั้งกระทะใส่น้ำมันรอให้น้ำมันเดือด แล้วนำไก่ลงไปทอดให้กรอบเหลือง 4.เสร็จแล้วตักขึ้นมาสะเด็ดน้ำมัน เสิร์ฟคู่กับซอสพริก
  * Input  - foodname,  time, ingredients, directions
  * Output - เมนูอาหารของ Eye

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| บันทึกข้อมูล | POST/Member/:id/Menu | Manage Menu | POST/Member/eyenach/Menu?foodname = ปีกไก่ทอดน้ำปลา?time = 20?ingredients = 1.ปีกกลางไก่ 1 กิโลกรัม 2.น้ำปลา 3 ช้อนโต๊ะ 3.ผงปรุงรส 1 ช้อนชา 4.แป้งทอดกรอบ 1/4 ถ้วย?directions = 1.ล้างปีกไก่ให้สะอาด นำไก่ลงไปหมักกับน้ำปลาและผงปรุงรส หมักทิ้งไว้ 15 นาที 2.หมักเสร็จแล้วก็ตามด้วยแป้งทอดกรอบ คลุกให้เข้ากัน 3.ตั้งกระทะใส่น้ำมันรอให้น้ำมันเดือด แล้วนำไก่ลงไปทอดให้กรอบเหลือง 4.เสร็จแล้วตักขึ้นมาสะเด็ดน้ำมัน เสิร์ฟคู่กับซอสพริก | แสดงข้อความ "บันทึกข้อมูลสำเร็จ" และไปยังหน้าแสดงเมนูอาหารของ Eye | แสดงข้อความ "บันทึกข้อมูลไม่สำเร็จ" |
| ดึงข้อมูลเมนูอาหาร | GET/Member/:id/Menu | Menu | GET/Member/eyenach/Menu | Lists เมนูของ Eye ที่แก้ไขข้อมูลแล้ว | แสดงข้อความ "ไม่พบข้อมูล" |



