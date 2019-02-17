![](https://github.com/Aalums/SOA2019_Group1/blob/master/SOA/EventsActions_search.jpg)

# Detailed Actions
* Action: เข้าเว็บไซต์
  * Description : Eye เข้าเว็บไซต์เพื่อเข้ามาดูเมนูอาหาร
  * Input - ไม่มี
  * Output - ประเภทเมนูอาหาร ได้แก่ ต้ม ผัด แกง ทอด

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- | 
| ดึงข้อมูลประเภทอาหาร | GET/Category  | Menu | - | ประเภทของอาหาร | - |

***

* Action: กดค้นหา
  * Description : Eye ต้องการหาเมนูอาหารที่เกี่ยวกับข้าวผัด จึงใส่คำว่า ข้าวผัด ในคำค้นหา
  * Input - ชื่อเมนูอาหาร (คำค้นหา)
  * Output - เมนูอาหารที่เกี่ยวกับคำค้นหา

| Event | Endpoint | Service | Request | Response (Success) | Response (Fail) |
| --- | --- | --- | --- | --- | --- |
| ดึงข้อมูลจากการค้นหา | GET/Menu?search=:name | Menu | GET/Menu?search=ข้าวผัด | รายชื่อเมนูอาหารที่เกี่ยวกับข้าวผัด | แสดงข้อความ ไม่พบเมนูที่ค้นหา |

***