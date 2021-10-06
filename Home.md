# **[Incremental Game]**

# **Content Version History**

| **Time** | **Ver** | **Author** | **Changes** |
| --- | --- | --- | --- |
| 12-09-2021 | 0.01 | Muhamad Zidan | Pembuatan Incremental Game |
| 30-09-2021 | 0.02 | Muhamad Zidan | Penambahan fitur: local save dan load |
| 01-10-2021 | 0.03 | Muhamad Zidan | Pengimplementasian firebase untuk save dan load to cloud |

# **1 Introduction**
Incremental Game , atau bisa disebut idle/clicker game adalah game dimana player dibutuhkan untuk mengclick icon coin untuk mendapatkan coin , coin tersebut digunakan untuk membuka resource dimana resource tersebut digunakan untuk mendapatkan lebih banyak coin, kegiatan mengklik ini akan menjadi atraksi utama game clicker game oleh karena itu disebut clicker game , terdapat juga implementasi fitur local save dan cloud save menggunakan firebase , ini menjadi hal utama dalam menyimpan progress player

## ***1.1 Purpose & Objective***
Game ini ditargetkan untuk player casual yang ingin mengisi waktu kosong terutama penggemar idle game, objective dari game ini adalah mengumpulkan coin sebanyak - banyaknya dan mengunlock semua resources yang ada , dengan adanya resource coin yang user dapatkan menjadi lebih cepat dan user mendapatkan achievment


## ***1.2 Project Scope***
Pada game ini akan diimplementasikan fitur berikut.
1. Tap untuk mendapatkan coin
2. Auto collect system
3. Unlock resource
4. Upgrade level
5. Achievement
6. local save and load
7. Cloud save and load dengan firebase


# **2 Technical Overview**
## **2.1 Target System Requirements**
**Platform/OS**: Android 8.0 ‘Oreo’ API Level 26
<br>**RAM**: 512MB

## ***2.2 Tools Used***
|**Users**|**Tool**|**Use**|
|-----|----|----|
|Programmer|Java SDK|**jdk_v1.8.0 and jre_v1.8.0**|
|Programmer|Unity|**Ver 2018.3.3f1**|

## ***2.3 Engines & Middleware***
Game ini dibuat menggunakan engine Unity berbasis 2D

## ***2.4 File Format***
|**File Type**|**Extension**|**Description**|
|---|---|---|
|**Sprites**|.png|Image used in game|
|**Code Script**|.cs|Game script|

## ***2.5 Technical Code***
### **2.5.1 Technical Spesification**
|**Type**|**Description**|
|---|---|
|**Platform**|Android Mobile|
|**Programming Language**|C#|

# **3 Technical Feature**
## ***3.1 Auto Collect System***
Fitur Auto Collect adalah fitur dimana kita mendapatkan gold per detik berdasarkan persentase resource yang kita punya
### **3.1.1 Solusi 1**
Menggunakan coroutine , dimana parameter coroutine adalah fungsi coroutine itu sendiri lalu yield wait 1 second sebelum melakukan fungsi parameter coroutinenya , di dalam coroutine nya ditambahkan fungsi penambahan gold
### **3.1.2 Solusi 2**
Menggunakan variabel yang di gunakan untuk timer setiap detik, ketika timer lebih dari 1 maka execute fungsi penambahan gold, penambahan timer berada di fungsi onUpdate sebuah script
### **3.1.3 Solusi Yang Dipilih**
Implementasi yang paling mudah di gunakan adalah menggunakan solusi 2 yaitu menggunakan variabel , dengan itu kita bisa dengan mudah mengatur fungsi yang berjalan

## ***3.2 Local Load And Save***
### **3.2.1 Solusi 1**
Menggunakan serialisasi berbentuk JSON pada sebuah script sehingga bisa menyimpan value - value yang penting untuk digunakan,  value akan menggunakan System.Serializable agar object nantinya dapat di-serialize menjadi string untuk disimpan dan kemudian di-deserialize kembali menjadi object untuk di-load.

## ***3.3 Cloud Load And Save***
### **3.3.1 Solusi 1**
Bentuk Save dari local disimpan di cloud menggunakan firebase, diperlukan package firebase yang dapat kita download di firebase yang kita register, kemudian menggunakan api yang ada dapat retrieve data sesuai dengan id device user

## ***3.4 Using Firebase Event Analytic***
### **3.4.1 Solusi 1**
Analytics memiliki Events dan User Properties. Event digunakan sebagai data atau history ketika player melakukan suatu hal yang memiliki insight untuk developer, misalnya ketika player melakukan level up, unlock sebuah fitur, mendapatkan sebuah item, dan lain sebagainya tergantung keperluan developer. Sedangkan User Properties merupakan properti atau atribut yang melekat pada player selama progress player memainkan game tersebut dan lebih sering ditembakkan, tidak seperti event yang hanya sesekali. Misalnya jumlah gold yang dimiliki, atau total spending gold player tersebut. User Property dapat dijadikan sebagai filter report data analytics.

# **4 Technical Design**
## ***4.1 Class Diagram***
![](https://raw.githubusercontent.com/thellost/Incremental-Game-Zidan/main/Wiki/Class.png)
## ***4.2 Activity Diagram***
![](https://raw.githubusercontent.com/thellost/Incremental-Game-Zidan/main/Wiki/Activity%20Diagram.png)

# **5 Administrative Data**
## ***5.1 Server***
|**Item**|**Value**|**Note**|
|---|---|---|
|Host IP|||
|Domain Name|||
|Username|||
|Password|||

## ***5.2 Database***
|**Item**|**Value**|**Note**|
|---|---|---|
|Host IP|||
|Domain Name|||
|Server Username|||
|Server Password|||
|DB Username|||
|DB Password|||

## ***5.3 Firebase***
|**Package Name**|**Project Number**|**App ID**|
|---|---|---|
|com.mineversal.incrementalgame|625873415573|1:625873415573:android:f94442bc79e2f06c291a9c|

# **6 Reusable Codes**
## ***6.1 Modul User Progress Data***
### **6.1.1 Description**
Modul ini digunakan untuk menyimpan data user menjadi string , serta mengubah nya menjadi json , hal ini berguna untuk menyimpan progress user sejauh apa user berada di game

### **6.1.2 How to Use**
Untuk menggunakan modul ini, perlu ditentukan progress yang ingin disimpan. Kemudian, deklarasi variabel dalam class UserProgressData. Setelah itu, class UserProgressData dapat dipanggil, kemudian buat objek baru dari class tersebut. Objek yang sudah dibuat dapat digunakan sebagai objek yang menampung progress permainan.

## ***6.3 Modul Analytics***
### **6.3.1 Description**
Event digunakan sebagai data atau history ketika player melakukan suatu hal yang memiliki insight untuk developer, misalnya ketika player melakukan level up, unlock sebuah fitur, mendapatkan sebuah item, dan lain sebagainya tergantung keperluan developer. Sedangkan User Properties merupakan properti atau atribut yang melekat pada player selama progress player memainkan game tersebut dan lebih sering ditembakkan, tidak seperti event yang hanya sesekali.

### **6.3.2 How to Use**
Untuk menggunakan modul ini,kita perlu menambahkan fungsi event dan properti ke dalam class AnalyticsManager sehingga event dan property tersebut dapat ditembakkan
# 7 Other Notes
-