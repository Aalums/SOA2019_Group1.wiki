![](https://github.com/Aalums/SOA2019_Group1/blob/master/SOA/EventsActions_addMenu.PNG)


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

* Action: กดบวก

| Event | Endpoint | Service |
| --- | --- | --- |
| --- | --- | --- |

***

* Action: กดปุ่มบันทึก

| Event | Endpoint | Service |
| --- | --- | --- |
| บันทึกข้อมูล | POST/Member/:I’d/Menu | Manage Menu |
| ดึงข้อมูลเมนูอาหาร | GET/Member/:id/Menu | Menu |
