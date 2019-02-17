![](https://github.com/Aalums/SOA2019_Group1/blob/master/SOA/EventsActions_register.jpg)

# Detailed Actions
* Action: เข้าเว็บไซต์ 
  * Description : Eye เข้าเว็บไซต์เพื่อเข้ามาดูเมนูอาหาร
  * Input  - ไม่มี
  * Output - ประเภทเมนูอาหาร ได้แก่ ต้ม ผัด แกง ทอด

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลประเภทอาหาร | GET/Category  | Menu | - | ประเภทของอาหาร | - |

***

* Action: กดเมนูสมัครสมาชิก 
  * Description : Eye ต้องการเป็นสมาชิกของเว็บไซต์
  * Input  - ไม่มี
  * Output - แบบฟอร์มสมัครสมาชิก ได้แก่ email, username, password

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| - | - | - | - | แบบฟอร์มการสมัคร | - |

***

* Action: กดสมัครสมาชิก 
  * Description : Eye ต้องใส่ข้อมูลในการสมัครสมาชิก ได้แก่ eyenach@gmail.com, eyenach, eyenach ในแบบฟอร์มตามลำดับ
  * Input  - email, username, password
  * Output - แสดงข้อความ complete หรือ fail

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| บันทึกข้อมูล | POST/Member | Member | POST/Member?email=eyenach@gmail.com?username=eyenach?password=eyenach | แสดงข้อความ complete | แสดงข้อความ fail |

***