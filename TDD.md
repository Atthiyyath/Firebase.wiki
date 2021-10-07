# Technical Design Document

***
## Incremental Game
### Table of Content
Content Version History
Time 	Ver 	Author 	Changes
19-06-2021 	0.0 	cloudenum 	Initial document
21-06-2021 	0.1 	cloudenum 	Add class diagram and activity diagram.
21-06-2021 	0.1.1 	cloudenum 	Fix some formats
21-06-2021 	0.1.2 	cloudenum 	Change activity diagram

Template Version history
Content version history
Table of Content

    Introduction
    Technical Overview
    2.1. Target System Requirements
    2.2. Tools Used
    2.3. Engines & Middleware
    2.4. File Format
    2.5. Technical Code
    Technical Feature
    3.1. Unlock Resource
    3.2. Upgrade Level Resource
    3.3. Auto-Collect Gold
    3.4. Tap to Collect Gold
    3.5. Achievement
    3.6. Local Save Game
    3.7. Cloud Save Game
    Technical Design
    4.1. Class Diagram
    4.2. Activity Diagram
    Administrative Data
    5.1. Firebase
    Other Notes

***

## 1. Introduction
Incremental Game adalah sebuah game dimana player mendapatkan Gold secara otomatis atau melakukan tap-tap pada koin. Game ini akan mengimplementasikan konsep Singleton dalam Object Oriented Programming (OOP).
### 1.1. Purpose & Objective
Incremental Game ditargetkan untuk pemain casual yang tidak ingin bermain terlalu sering melainkan hanya untuk menghabiskan waktu. Kategori permainan ini adalah Game Idle dimana pemain tidak perlu melakukan apapun untuk bermain. Permainan ini bertujuan untuk meng-upgrade setiap resource yang ada untuk meningkatkan level-nya dan mendapatkan gold lebih banyak dari resource tersebut dengan jumlah yang sesuai level dari resource-nya.
### 1.2. Project Scope
Pada permainan ini akan diimplementasikan fitur-fitur berikut:

    Unlock resource
    Upgrade level resource
    Auto-collect gold
    Tap to collect gold
    Achievement
    Local save game
    Cloud save game

***

## 2. Technical Overview
### 2.1. Target System Requirements
Platform/OS: Android 4.1 API Level 16
RAM: 512MB
### 2.2. Tools Used
Users 	Tool 	Use
Prog 	Java SDK 	jdk_v1.8.0_291 and jre_v1.8.0_291-b10
Prog 	Android SDK 	Android API Level 30
Prog 	Unity 	2020.3.2f1
Prog 	Firebase SDK 	Firebase Unity SDK
### 2.3. Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. UI dalam game pun akan menggunakan fitur Canvas UI dari Unity untuk mempermudah pengerjaan. Untuk fitur save cloud akan menggunakan Firebase yang diakses dengan library dari Firebase Unity SDK.
### 2.4. File Format
Assets 	.png 	Images used in game
Code script 	.cs 	Game script
### 2.5. Technical Code
2.5.1. Technical Specification
Platform: 	Android Mobile
Programming language: 	C#
***
## 3. Technical Feature
### 3.1. Unlock Resource
Resource dalam game ini ada 4 macam yaitu:

    Click
    Pegawai Magang
    Pegawai Tetap
    Manager

Semua resource dapat di-unlock kecuali resource pertama, yaitu "Click". Resource dapat di-unlock sesuai dengan harga unlock-nya.
3.1.1. Implementation 1 - Active/Deactive Game Object
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.
3.1.2 Selected Implementation
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya.
### 3.2. Upgrade Level Resource
Setiap resource dapat diupgrade level-nya sehingga gold yang didapatkan dari resource itu lebih banyak
3.2.1. Implementation 1 - Private Property
Tingkat level disimpan di dalam property pada kelas masing-masing resource dengan access private. Setiap button "Upgrade" diklik maka level dinaikkan satu.
3.2.2. Selected Implementation
Menggunakan private property sehingga level tidak dapat diubah oleh kelas lain.
### 3.3. Auto-Collect Gold
Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)
3.3.1. Implementation 1 - Game Manager
Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager.
3.3.2. Selected Implementation
Karena property total gold memiliki access private maka eksekusi auto-collect harus dilakukan di dalam Game Manager.
### 3.4. Tap to Collect Gold
Player dapat men-tap ikon koin pada layar untuk mendapatkan gold lebih banyak. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock. Output setiap resource dihitung dengan rumus
BaseOutput * level.
3.4.1 Implementation 1 - Tap Area
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold. Kemudian tambahkan event listener OnPointerDown
3.4.2. Selected Implementation
Dengan menggunakan Tap Area maka player tidak harus tap koin dengan sangat akurat, dengan begitu player dapat tap dimana saja asal didalam Tap Area tersebut.
### 3.5. Achievement
Player akan mendapatkan achievement setiap kali unlock resource baru.
3.5.1. Implementation 1 - Achievement Singleton Class
Buat singleton untuk meng-handle ketika player unlock resource baru.
3.5.2. Selected Implementation
Untuk meng-handle achievement hanya diperlukan satu instance saja, oleh karena itu gunakan singleton.
### 3.6. Local Save Game
Semua progress player akan disimpan di sebuah file save game, sehingga ketika game keluar progress tidak di-reset.
3.6.1. Implementation 1 - PlayerPrefs
PlayerPrefs dapat digunakan untuk menyimpan save game.
3.6.2. Implementation 2 - File
Buat file save game secara manual sehingga dapat dienkripsi dengan metode apapun.
3.6.3. Selected Implementation
Save game akan menggunakan PlayerPrefs, karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.
### 3.7. Cloud Save Game
Save game lokal akan dikirim ke server cloud.
3.7.1. Implementation 1 - Firebase
File save game akan dikirim ke Storage Firebase. Implementasi ini memerlukan Firebase Unity SDK.
3.7.2. Implementation 2 - Amazon S3 Bucket
File save game akan disimpan di cloud storage Amazon S3 Bucket
3.7.3. Selected Implementation
File save game akan disimpan di Storage Firebase, karena lebih mudah implementasinya serta Firebase sudah didesain untuk digunakan oleh aplikasi mobile.

***

## 4. Technical Design
### 4.1. Class Diagram
### 4.2. Activity Diagram

***

## 5. Administrative Data
### 5.1. Firebase
Email 	Send message to atthiyya for information.

***

## 6. Other Notes
Dokumen TDD ini digunakan untuk menyelesaikan tugas DiLo Game Academy.