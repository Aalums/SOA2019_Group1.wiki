![](https://github.com/Aalums/SOA2019_Group1/blob/master/SOA/EventsActions_viewdetail.jpg)

# Detailed Actions
* Action: เข้าเว็บไซต์
  * Description : Eye เข้าสู่เว็บไซต์เพื่อเข้ามาดูเมนูอาหาร
  * Input - ไม่มี
  * Output - ประเภทข้อมูลอาหาร ได้แก่ ต้ม ผัด แกง ทอด

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลประเภทอาหาร | GET/Category  | Menu | GET/Category | ประเภทของอาหาร | - |

***

* Action: กดประเภทอาหาร
  * Description : Eye ต้องเลือกประเภทอาหารทอดเพื่อดูเมนูอาหารในประเภททอด
  * Input - ไม่มี
  * Output - ลิสต์รายการเมนูอาหารในประเภททอด


| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลเมนูอาหาร | GET/Category/:name/Menu | Menu | GET/Category/fried/Menu | รายการเมนูอาหาร  | - |

***

* Action: กดเมนูอาหาร
  * Description : Eye ต้องเลือกเมนูอาหารไก่ทอดเพื่อดู วัตถุดิบ เวลาในการทำ และรายละเอียดวิธีการทำอาหาร
  * Input - ไม่มี
  * Output - ข้อมูลรายละเอียด วัตถุดิบ เวลาในการทำ และวิธีการทำอาหาร ของเมนูอาหารไก่ทอด


| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลรายละเอียดเมนูอาหาร | GET/Menu/:id/MenuDetail | Menu | GET/Menu/F0000001/MenuDetail | รายละเอียดเมนูอาหาร | - |

***
