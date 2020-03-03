# Elevator Saga

# Sekilas Tentang
Elevator saga adalah sebuah permainan berbasis web yang menggunakan algoritma/programing untuk menyelesaikan permainannya. Pemain diminta untuk membantu memecahkan permasalahan elevator dengan membuat program pada _JavaScript_ yang digunakan oleh pemain untuk memprogram pergerakan elevator. Tujuan permainan ini adalah untuk memindahkan orang dengan elevator se-optimal mungkin.


# Instalasi
requirement yang dibutuhkan:
* html
* css
* javascript
* apache
* mysql
* php

# Konfigurasi
* dapat membuat program penyelesaian elevator dalam JavaScript


# Otomatisasi
## Instalasi Web Server Virtual
1. Membuat VM Ubuntu Server dengan membuat VM baru pada VirtualBox dengan tipe "Ubuntu 64-bit" menggunakan virtual disk Ubuntu Server 18.04.
2. Setting Port-Forwarding VM agar VM bisa diakses dari luar melalui alamat IP host (localhost). Masuk ke 'Settings -> Network -> Advanced -> Port Forwarding' lalu ditambahkan dua aturan berikut.

Name|Protocol|Host IP|Host Port|Guest IP|Guest Port
-----|-----|-----|-----|-----|-----
http|TCP||8000||80
ssh|TCP||2200||22

3. Instalasi LAMP (Linux Apache MySQL PHP)

> # akses vm dari host
> ssh student@localhost -p 2200

> # instal apache, mysql, php
> sudo apt update
> sudo apt upgrade
> sudo apt install apache2 php mysql-server
> sudo apt install php-mysql php-gd php-mbstring php-xml php-curl
> sudo service apache2 restart

## Instalasi Elevator Saga
1. Clone Elevator Saga dari [repositori githubnya](https://github.com/magwo/elevatorsaga)
2. Copy data yang sudah di_clone_ ke  /var/www/html

# Cara Main
* Masukkan kode program dalam input window yang berada di dalam laman permainan, kemudian tekan tombol Apply untuk memulai permainan
* Pemain dapat

Enter your code in the input window below the game view, and press the Apply button to start the challenge.
You can increase or decrease the speed of time by pressing the  and  buttons.

If your program contains an error, you can use the developer tools in your web browser to try and debug it. If you want to start over with the code, press the Reset button. This will revert the code to a working but simplistic implementation.
If you have a favorite text editor, such as Sublime Text, feel free to edit the code there and paste it into the game editor.
Your code is automatically saved in your local storage, so don't worry - it doesn't disappear if you accidentally close the browser.

# Pembahasan

# Referensi
https://github.com/magwo/elevatorsaga
https://github.com/auriza/komdat-lab/blob/master/p01.md
https://play.elevatorsaga.com/documentation.html



