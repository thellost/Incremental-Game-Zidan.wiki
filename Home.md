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
|**Audio (BGM)**|.mp3|Background music used in game|
|**Audio (SFX)**|.wav|Sound effects used in game|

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
Menggunakan coroutine , dimana parameter coroutine adalah fungsi coroutine itu sendiri lalu yield wait 1 second sebelum melakukan fungsi parameter coroutinenya , di dalam coroutine nya ditambahkan fungsi penambahan gold
### **3.2.2 Solusi 2**
Menggunakan variabel yang di gunakan untuk timer setiap detik, ketika timer lebih dari 1 maka execute fungsi penambahan gold, penambahan timer berada di fungsi onUpdate sebuah script
# **4 Technical Design**
## ***4.1 Class Diagram***
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz
## ***4.2 Activity Diagram***
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz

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

## ***5.3 Other***
|**Item**|**Value**|**Note**|
|---|---|---|
|Google Store Account|||
|Apple Developer ID|||
|Username|||
|Password|||

# **6 Reusable Codes**
## ***6.1 Modul User Progress Data***
### **6.1.1 Description**
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz

### **6.1.2 How to Use**
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz

## **6.2 Modul User Data Manager**
### ***6.2.1 Description***
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz

### **6.2.2 How to Use**
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz

## ***6.3 Modul Analytics***
### **6.3.1 Description**
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz

### **6.3.2 How to Use**
zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz

# 7 Other Notes
*Notes lain yang perlu dicatat dalam project yang ada.*