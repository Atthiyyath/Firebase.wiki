# Technical Design Document
***
## Incremental Game

## Content Version History
| Time | Ver | Author | Changes |
| --- | --- | --- | --- |
| 20-06-2021 | 0.0 | Atthiyya | Initial document |
| 30-09-2021 | 0.1 | Atthiyya | Fix Bugs |
| 02-10-2021 | 0.2 | Atthiyya | Add Cloud Server |
 
Table Of Content

1. Introduction
2. Technical Overview
2.1. Target System Requirements
2.2. Tools Used
2.3. Engines & Middleware
2.4. File Format
2.5. Technical Code
3. Technical Feature
3.1. Unlock Resource
3.2. Upgrade Level Resource
3.3. Auto-Collect Gold
3.4. Tap to Collect Gold
3.5. Achievement
3.6. Local Save Game
3.7. Cloud Save Game
4. Technical Design
4.1. Class Diagram
4.2. Activity Diagram
5. Administrative Data
5.1. Firebase
Other Notes

***

## 1. Introduction
Incremental Game adalah sebuah game dimana player mendapatkan Gold secara otomatis atau melakukan tap-tap pada koin.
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
| User | Tools | Use |
| --- | --- | --- |
| Programmer | Java SDK | jdk_v1.8.0_291 |
| Programmer | Unity 	 | Android API Level 16 |
| Programmer | Firebase  | Firebase Unity SDK|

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
![](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Class%20Diagram.drawio.xml#R7Z1rc9uoHsY%2FjWdyXqSjmx3nZeKk2eymbTZOtmf3TYZI2NaJJLQIJ%2FV%2B%2BgMSSLLxBXmtEtt0Oq2FLrb4PSB4%2BIM67iD%2BcYNBOvmCAhh1HCv40XGvOg794%2FXpfyxlVqT0HatIGOMwKJLsKmEY%2FgN5ojhsGgYwmzuQIBSRMJ1P9FGSQJ%2FMpQGM0fv8YSMUzX9rCsZQShj6IJJTv4cBmYi7OKvSf4HheCK%2B2e6dF3tiIA7md5JNQIDea0nudccdYIRI8Sn%2BMYARyzyRL99vZ9%2Bju9feza%2B%2FZ3%2BDp8vfHr%2F%2BcVpc7HOTU8pbwDAhW1%2F6POx73SRyvs%2ByP5O%2F%2FLdvsfvf0z7PhjcQTXmG3YAYfgEJzRfM75vMRGZm72EcgYRuXY5QQoZ8j0W3QRSOE%2FrZp7%2BRnulevkFMQsrhgu8gKKWp%2FiSMgjswQ1N2JxkB%2FqvYupwgHP5DLwsiusumCXQ3JlxSTm%2FuiCE7k381hhk95l5kj10m3YGM8GN8FEUgzcKX%2FAezQ2KAx2FyiQhBsbgQmiYBDPhWyTvfIBi9lgpi5ytC4fBYbsAfNUlySDcQxZDgGT1E7BV6EwWOb75X6rV7PG1SU%2B6Z5%2FBSw0vMuLx0%2BW0PtISBZEzzoPw6x53%2FOttT%2FD4KZO7rQES5J4DAS5aLWV2L9EPtTqukXKFN1NqX1EolQlVG0%2BZkaz2HCd2T%2BOxG8wOtZMquv6BnioTUtBvBEVmp3CwFfpiM7%2FJjrrwq5YHnCUtC9NxRlKtmEgYBTHJV0d8IXsqSkqIwIXmmdS%2FpX5q1A%2BtTt9OlP2hAt%2B1qm%2F5lh2MyQPR2MAhzpUGq6nfIlL1Eg%2BtL%2BWYRzubhNhVBXXNz9BujPpdQ03wFhCZdTAka0OJMtXwPMatv2CNAcLY%2B2aOD47ymYpqQOOIfW1ND19GshnNrpRqG4A1ewQjMSgV0Df8d8z%2Fr6%2BZvS%2FwfYIamtPTTLBuF4zyLGXyRnBXp2cFJoTXItuWpURYNht1TdiTKwxSHBMp0i3RDV52uq52uK9F9xCDJRgjHdbS8HW%2FIqpLtaSfrraudaceJttVwDfE9hiPwYggrEz7XTrgrl12QPjJgjsU%2FGaoNu1iOdqq9tTXygGbirY8Sg1QZaVc7UtnP46X0BkXBbTJChqYyzb52mrLfJbq9z5no9w5o35As8WoN1xVcXVs7V9nc4qW05m2ZwtoIqqcbqm3JJtVdSO%2Fa6UXs1pc1iXvjIlOsZ%2BCT8A2WnaDKtobv9F%2Fl65z8x0hGWTJn%2BiUj%2B1p11GUbu9IJ4Y1thKI1GpFPNMJQF4an3QmzLdkKK5%2F8fvF8GELaNg8MVWWq2h0w25ItMIlfFObD69zWL0bBF4eeN8CNKSZ2OUHzkcG%2BOrUl4q5M3F1CNwIvMLpHWUhCxK6Pi2MXqOsDq2qA9VvjKhtgb4ie4lhDFsFgqt9mPM8UhxtbLKiy38WBPqUBINAQbUS0a%2BknKntdnOhFEFxEUb3lbdA2QOvqRyt7XqL2naD3r5ScgGvYNmPb089WdsA428EE%2Bq9VXzgzT9mGcM%2F1w5VtMAG3DO8SvRzDtgHbnqOdrS2bYdXzlo1FMKQBmr7ksaj5UQawOmDViLwWAcvW1XzhvZw9gpRR%2FoNuIEy7vhYBadmNpJnpWPXhxiKbjAjURdDXLwLZpqriAm4g%2BYYHGNL%2BUpVoqvEGYZe2fsCuhAsGYygmftBcmaAxSkB0XaUuRKtWx9yh3IhiPtT%2FICEzPrMDTAmad7zkHF03tYK37dfdBfdnCMBjqMKI3eNaQhhGgA3Y1A5qJftlY6ksSgtYzNSc9qfmnNrdhckyqo3oMkiv2eQce2Fyjqs6GUjD5Bzblk2zMkg%2FBe%2FJYxjXp2kcYJi%2B4pOgKtb7Mx%2FHtpcEi%2FH4v4LawdHc6aSLLZhrn3Vj27KzVsUflUX6ANHXn6Bee4S1z6uxbdlfk2Ae%2B4jkFmCV59K0NiRpr%2FTWviXXCShsl%2BPtjG3DVLU31l5pdVaaamZYciukrvYK2JFttGUBfqaz19He2XPPFdXiOVt19lxPobN39kE6e6KdUNPt5ZQiTDrVPC%2BRcKT1kaMuuQ%2FTy3PkCLXbuFheQVDl2wbq3nTjnCUuYtF1F0yvYObjMC0GZgzZvem%2BOUvmZc6TfUrHGAQ8QMKQ3XX%2FrUW0K%2F22Em0SIf%2FVkG3Y5N%2FSQd8hWdlVW1jMJA%2FyLz4ZsKpgu%2FobT7KZxjIgX40soHdhYCrDVA1taBGmbKBxmBF8g0e7lNw2vRpLezvJlY0zCeDR29xbkFWdUtWaze2ujEIzM2%2B2Aeppr3fFfIIa0TJMlEWUTUk6NVwbG0v6q2DZWapzneunGriN4KouD9UiXNlhmoNb66kato3WKHC0d1fdNXMh8zJ7V7SHDdhm65Vo7666K6dEFuXVzJrbEq3q%2FOUW0a6eEilqY8i2Tl6KdUSmPMlgboBZdTi4Rcyy4XThT0JaH8f0dk38gNb4AddzP%2FFHZ8M3OTjbvcmhuxic%2FoHf5GC7S5ZAq00Ge05R%2BpTWUo60WipL%2BB7FEHiy2cZHrjjVZdNX9h3oboPFm2PXH2XgyVZcGSyec2erMVxNMSiiDPg8EPfwZoHoloL%2BsATx%2FFqxrF2tjXJFIcwvg1juKs4w2tipNj5AYIMnG4Gr64lDXdxWuw70h0F4smcoYT76MbktyKrGQbQ2Jucd5eJp2ku06iqILZboDYZi7bnPNFDbfJylTBYk%2F2%2BQCwNTnOJaRi07V8u5%2Fvp%2F7bJtTByFNu5Zm2BBL0Wz0aq1Fo1Edm4k2PqdBIXZqTAJLthrgukWSnMmG%2Fy%2B%2BXylp38OI9G6qK9tAqMX9F5f1iRPoDuEhBp7hxsXKhHLj2xcp6TEuXGhEo7aWrAiRWddeR0TfuV7VATBCY%2FzfN5ydMRCn%2BIS%2FIVPxVmVHKQLLXqX0oWKLNl8odPFSVQL10GjUQbnLrEzS9OTLU1JrbmfXasvNtROL9zVLlqdl8B%2FHefyHaAIYbo%2FQZWHX9jrttOgUhDli797m%2F%2BuTvnG6yaT5f6dnoQsfxqs7hKTEqQXGAKJmRks0TDZUvmt12uWvjqQqZZd2ViVNHr0HeWuepXVcKCktX6ysOyXLdGQ14sQX6F3ZpWf8M3rt6rtC8Xnw2v5tsdcNV65vSZtV3Y%2FnzIKmuZl%2BfZ68%2Fz56c%2Bf8vVRYm1NS7XzY6%2BRyoGM1Xdlp9ZnRbfu09w%2FfLt5uB4On3%2B7%2FrMjBvc6Tu%2FvKWIqu8doTOWRVSnHW2u5yuL8MEP6XdnSZbWWoMofSRVkzr94MdXikcb83blC9I%2F%2Bd2Xv1zRS%2Fz1Y1bH89hqpK13aOwSCzxjFd4jyOcAy3R7Uvv76XDZWb6%2BTaQwxIAjX4A4iNA1OhrOMwPjThc9Dd9i4fJxGkJiRmZ2L4wMsM9dduXbgELzBMmY8jahIHlEukfKRPwJRZlSxe1XoX6muJzumQ1pZ0C7rAxxBess%2Bn%2B31mFv1uSz4AQf4dNAuCP3D%2FT3Zl%2BRVwy8gK9%2BndlIY%2FPkKGIcngxYB6x%2BhF6%2F%2Fqk8vSUA0o2wyY1Z9HLPK8xQfDmXMxQGbVT3zjt3N1VFZsvdntKQnm5BlR3ScD4yclGZkPjbyFcQ8mIzmB4iZK3XPPkBW%2BRSZyXexlOx4n03NxaB%2FGKW3MsaUqoHPSy9EUTQ%2FsGiO3BYrcQ3yJgnbk6%2FmZOCrw%2B%2Fpb5esjDNl8PNQ02Xsbw%2BzCbrbnkhzPeh3s3prZ7sXow8p40l7I%2BUzIikfDybWuF2BfABHq6cSSLp%2F77UTwz4a3mu3PPpyIRzUFR2HDVGcu2v8K4Rg7iFnsRblh%2BFsW4vhuj8Z9JlsRsoD0saa6Oi2JlxVq%2BDc2qjBfXcmzmS%2FNJ2%2BRKFP06rV0opXY%2Be7RaE6oLaIaiujLN97FCQjln1axrc%2B%2FT2vE8sp76VRni%2Bjthg7s%2BI8M6Cyc%2F3oD6E5M85lG2DbC6GhmxixYMbqMYFBOvmCAsiO%2BD8%3D)
### 4.2. Activity Diagram

***

## 5. Administrative Data
### 5.1. Firebase
Hubungi atthiyya@gmail.com atau discord Atthiyya Agustian#3119 untuk mendapatkan datanya.

***

## 6. Other Notes
Dokumen TDD ini digunakan untuk menyelesaikan tugas DiLo Game Academy chapter 9.