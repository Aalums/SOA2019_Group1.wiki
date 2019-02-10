![](https://github.com/Aalums/SOA2019_Group1/blob/master/SOA/EventsActions_deleteMenu.PNG)

# Detailed Actions
* Action: เข้าเว็บไซต์

| Event | Endpoint | Service |
| --- | --- | --- |
| ดึงข้อมูลประเภทอาหาร | GET/Category  | Menu |
| ดึงข้อมูลผู้ใช้ | GET/Member/:id/Profile  | Member |

***

* Action: กดโปรไฟล์

| Event | Endpoint | Service |
| --- | --- | --- |
| - | - | - |

***

* Action: กดจัดการเมนูอาหาร

| Event | Endpoint | Service |
| --- | --- | --- |
| ดึงข้อมูลเมนูอาหาร | GET/Member/:id/Menu | Menu |

***

* Action: กดเมนูอาหาร

| Event | Endpoint | Service |
| --- | --- | --- |
| ดึงข้อมูลเมนูอาหาร | GET/Menu/:id/MenuDetail | Menu |

***

* Action: กดปุ่มลบ

| Event | Endpoint | Service |
| --- | --- | --- |
| - | - | - |

***

* Action: กดปุ่มยืนยัน

| Event | Endpoint | Service |
| --- | --- | --- |
| ลบข้อมูล | Delete/Menu/:id | Manage Menu |
| ดึงข้อมูลเมนูอาหาร | GET/Member/:id/Menu | Menu |

***