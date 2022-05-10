# User flow
## 1. ค้นหาหลักสูตร

![Image not found](https://scontent.xx.fbcdn.net/v/t1.15752-9/279236302_665995631394883_5427905123302066649_n.png?_nc_cat=102&ccb=1-6&_nc_sid=aee45a&_nc_eui2=AeFbVIBOLlOhDOq26HQ0JbcyneDCZ7ZBCUOd4MJntkEJQwgd8nx9JZXRzEL-Xa0VaIPXqHfJUcz2U8rlsrIsIhnF&_nc_ohc=2YAjPhdrHzoAX-hbnlB&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVKHGcz2I0e6WLBBh7Lg9UgG6jZfhMhzdMaHCyyWm9fSRw&oe=62A17D7A)

## 2. การสมัครเรียนแต่ละหลักสูตร มี 3 กรณี 
### กรณีแรก ผู้ใช้งานมีบัญชีผู้ใช้

![Image not found](https://scontent.xx.fbcdn.net/v/t1.15752-9/279160239_3261217124167449_1688599875648983065_n.png?_nc_cat=109&ccb=1-6&_nc_sid=aee45a&_nc_eui2=AeGDDypuolJCNBc_FGcucXvPGhRr1ue9YNgaFGvW571g2MarQrzL_yNVyxlTRRJhemhe2TamHIja7QpQLrMbOP92&_nc_ohc=Myu7cEQscfkAX8fRJW7&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVK1FB2GoN2-27zQLC82C0AY_PzdMRWOy1-X-rMqVOZH6A&oe=629FB871)

### กรณีที่สอง ผู้ใช้งานไม่มีบัญชีผู้ใช้

![Image not found](https://scontent.xx.fbcdn.net/v/t1.15752-9/278377543_394384402596066_5540019842111550175_n.png?stp=dst-png_p206x206&_nc_cat=105&ccb=1-6&_nc_sid=aee45a&_nc_eui2=AeH-wvl-m0WAI4CzYWXSvhvsfHJN_9xfkT18ck3_3F-RPVIPzYwt2z1uyXLB9v5jxiBrfPA6PAr5ppIE16AxO_4K&_nc_ohc=ur6okpvDr2IAX_7Y3kT&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVIouRSTcCogJqPbLIG9NTKfmep_Cq3kjA-LYQ0wakrEQw&oe=629E6627)

### กรณีที่สาม ผู้ใช้งานมีบัญชีผู้ใช้ แต่ลืม password

![image not found](https://scontent.xx.fbcdn.net/v/t1.15752-9/278985602_589082092218448_6414782273143635275_n.png?_nc_cat=105&ccb=1-6&_nc_sid=aee45a&_nc_eui2=AeGkQ8yDN239nOafEhiAD5qpioJr9sKY01-Kgmv2wpjTXyKUec7v2ff61Pb_j8DixPtoANSvjw5watJnN9xrLwoj&_nc_ohc=e6ndyNRyCq0AX9vxoCA&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVLM7AsSCGv4n4YB80V_FyvQxAnJ_kKuaV-KnEdC-HZKjA&oe=629FB564)


เลือกทำ user flow 2 กรณีที่ 2

# Acceptance Test
user flow 2 กรณีที่ 2 คือ การสมัครเรียนแต่ละหลักสูตร เมื่อผู้ใช้ไม่มีบัญชี
\
Feature นี้ผู้ใช้จะสามารถสมัครคอร์สตามหลักสูตรได้ แต่ต้องสมัตรบัญชีผู้ใช้ก่อน
- For **example หลักสูตร : Chemical Engineering (International Program)**

| No. | Case | Description | Expect output |
|---|---|---|---|
| 1 | แสดงแถบการใช้งานถูกต้อง | เมื่อกดแถบ "ลงทะเบียน" จะแสดงส่วนเลือกสัญชาติไทย หรือ สัญชาติอื่นๆ | แสดงpop-up tab "ลงทะเบียน" ที่มีให้เลือก สัญชาติ |


 ## Database

```
เลือกใช้ database ของ Mysql
```

### table Name -> users
* เก็บข้อมูลผู้ใช้งาน
> รายละเอียดของแต่ละ column มีดังนี้

| Field Name     | Description |
| ----------- | ----------- |
| id| int AUTO_INCREMENT PRIMARY KEY      |
| email|  varchar(50)        |
| password| varchar(100)        |
| nationality| enum('ไทย', 'อื่นๆ')      |
| userID| varchar(13)      |

### table Name -> courses
* เก็บข้อมูลแต่ละหลักสูตร
> รายละเอียดของแต่ละ column มีดังนี้

| Field Name     | Description |
| ----------- | ----------- |
| id| int AUTO_INCREMENT PRIMARY KEY      |
| faculty_name|  varchar(100)        |
| course| varchar(255)        |
| language| enum('หลักสูตรนานาชาติ', 'หลักสูตรไทย')      |
| open_due_date| varchar(255)      |
| description| TEXT        |
| project| int NOT NULL (FK)      |
| round| int NOT NULL (FK)   |

### table Name -> projects
* เก็บข้อมูลโครงการการรับนักศึกษา
> รายละเอียดของแต่ละ column มีดังนี้

| Field Name     | Description |
| ----------- | ----------- |
| id| int AUTO_INCREMENT PRIMARY KEY      |
| project_name|  varchar(100)        |


### table Name -> projects
* เก็บข้อมูลรอบของการรับนักศึกษา
> รายละเอียดของแต่ละ column มีดังนี้

| Field Name     | Description |
| ----------- | ----------- |
| id| int AUTO_INCREMENT PRIMARY KEY      |
| round_name|  varchar(255)        |
| semester|  varchar(20)        |