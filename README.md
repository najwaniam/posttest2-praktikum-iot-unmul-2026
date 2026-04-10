
Muhammad Annur Akbar  (2309106110)
Erza Nadifa           (2309106093)
Najwan Wi’am Asroshan (2309106107)
Nelsi                 (2309106120)

Judul studi kasus: Memonitoring gas dan suhu dengan led melalui boot telegram

Deskripsi Proyek ini: merupakan sistem deteksi gas berbasis IoT yang menggunakan sensor gas MQ dan mikrokontroler ESP8266. Sistem dirancang untuk mendeteksi kadar gas di lingkungan sekitar
secara otomatis dan memberikan indikasi visual melalui tiga LED berwarna (hijau, kuning, dan merah) sesuai tingkat konsentrasi gas yang terdeteksi. Selain berjalan secara otomatis, sistem ini
juga terintegrasi dengan aplikasi Blynk sehingga pengguna dapat memantau kondisi gas secara real-time melalui smartphone, serta mengontrol LED secara manual dari jarak jauh. Dengan kombinasi deteksi
otomatis dan kontrol manual berbasis IoT, sistem ini diharapkan dapat menjadi solusi sederhana namun efektif dalam meningkatkan keselamatan lingkungan dari bahaya kebocoran gas.

Pembagian Tugas: Nelsi,Akbar = Merakit  Wiam = Koding  Esra= membuat boot telegram.

Komponen yang Digunakan: 1 sensor Mq2, Dht11, Esp32c3, Lampu led 5, kabel 12, Bredboard.

Komponen	Pin Komponen	Pin ESP32-C3
MQ-2	DO / AO (sesuaikan modul)	GPIO 3
DHT11	DATA	GPIO 7
LED Utama	Anoda (+)	GPIO 1
LED Akbar	Anoda (+)	GPIO 6
LED Nelsi	Anoda (+)	GPIO 8
LED IAM	Anoda (+)	GPIO 20
LED Ersa	Anoda (+)	GPIO 21

VCC sensor → 3.3V / 5V
GND sensor → GND ESP32
Katoda LED → resistor 220Ω → GND


