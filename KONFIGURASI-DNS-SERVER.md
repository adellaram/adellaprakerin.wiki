1. Langkah pertama, kita harus mengatur terlebih dahulu Network pada adapter 1 dan 2 dengan bridge Adaptet dan Internal Network

![https://1.bp.blogspot.com/-oprwokkpE7A/YBpUDHAZEmI/AAAAAAAAAfw/Nnvz6kylNXEC9LR05jLu2fOnmjlA58mEACLcBGAsYHQ/s1365/Screenshot_1.png](https://1.bp.blogspot.com/-oprwokkpE7A/YBpUDHAZEmI/AAAAAAAAAfw/Nnvz6kylNXEC9LR05jLu2fOnmjlA58mEACLcBGAsYHQ/s1365/Screenshot_1.png)

2. Login pada debian

![https://1.bp.blogspot.com/-U2zAGz-ZeR8/YBpUC6qFe-I/AAAAAAAAAfs/rCw2Gh2WPwc0w59lVv7VDd8U2YRvceMKACLcBGAsYHQ/s595/Screenshot_2.png](https://1.bp.blogspot.com/-U2zAGz-ZeR8/YBpUC6qFe-I/AAAAAAAAAfs/rCw2Gh2WPwc0w59lVv7VDd8U2YRvceMKACLcBGAsYHQ/s595/Screenshot_2.png)

3. Untuk mengunduh paket dari repository nya gunakan dan masukkan perintah apt-get update

![https://1.bp.blogspot.com/-bz7xHBfyRFo/YBpUCzBjdUI/AAAAAAAAAfo/owX7Z1OQizot8qf5_esSAuAAJd8JHLK1gCLcBGAsYHQ/s900/Screenshot_3.png](https://1.bp.blogspot.com/-bz7xHBfyRFo/YBpUCzBjdUI/AAAAAAAAAfo/owX7Z1OQizot8qf5_esSAuAAJd8JHLK1gCLcBGAsYHQ/s900/Screenshot_3.png)

4. Nah untuk menginstall DNS nya tersebut kita gunakan perintah apt-get install bind9

![https://1.bp.blogspot.com/-oqxbk2Vef88/YBpUDxXNPhI/AAAAAAAAAf4/WYwI6LDDt3k2MKWbUrCzW1fVbWgmyX-JwCLcBGAsYHQ/s587/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.00%2BPM.jpeg](https://1.bp.blogspot.com/-oqxbk2Vef88/YBpUDxXNPhI/AAAAAAAAAf4/WYwI6LDDt3k2MKWbUrCzW1fVbWgmyX-JwCLcBGAsYHQ/s587/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.00%2BPM.jpeg)

5. Dan masukkan juga perintah ifconfig agar dapat melihat settingan IP Address yg ada pada server

![https://1.bp.blogspot.com/-qvg2Rtb2tnU/YBpVcPdyZcI/AAAAAAAAAhg/R9kIftd6Lg8u1d41nMMETSBZPSCw15IEQCLcBGAsYHQ/s569/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.02%2BPM%2B%25281%2529.jpeg](https://1.bp.blogspot.com/-qvg2Rtb2tnU/YBpVcPdyZcI/AAAAAAAAAhg/R9kIftd6Lg8u1d41nMMETSBZPSCw15IEQCLcBGAsYHQ/s569/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.02%2BPM%2B%25281%2529.jpeg)

6. Kemudian masukkan enp0s8 dengan menggunakan perintah ifconfig enp0s8 (serta masukkan ip nya) dan masukkan perintah ifconfig -a dan akan muncul ip nya di enp0s8

![https://1.bp.blogspot.com/-V2HaLQ0VC10/YBpUFEBpHuI/AAAAAAAAAgM/ljcMQe0MJuEtiEdnk411jNSjaI_JmXZeACLcBGAsYHQ/s648/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.03%2BPM.jpeg](https://1.bp.blogspot.com/-V2HaLQ0VC10/YBpUFEBpHuI/AAAAAAAAAgM/ljcMQe0MJuEtiEdnk411jNSjaI_JmXZeACLcBGAsYHQ/s648/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.03%2BPM.jpeg)

7. Setelah itu masukkan perintah cd /etc/bibd dan perintah Is untuk masuk ke direktori /etc/bind

![https://1.bp.blogspot.com/-obU-IATvxvo/YBpUEgTbAvI/AAAAAAAAAgI/0cG1hnp4diITdghPWgzmIFva_yCwAohjQCLcBGAsYHQ/s749/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.02%2BPM.jpeg](https://1.bp.blogspot.com/-obU-IATvxvo/YBpUEgTbAvI/AAAAAAAAAgI/0cG1hnp4diITdghPWgzmIFva_yCwAohjQCLcBGAsYHQ/s749/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.02%2BPM.jpeg)

8. Untuk membuat hostnya kalian dapat memasukkan dan menggunakan perintah nano /etc/ hostname

![https://1.bp.blogspot.com/-wMpWWOgJLKc/YBpUGk2ZXNI/AAAAAAAAAgs/39F2BiDNFQw1fOmfHDsdT5nQ0MzKISl8wCLcBGAsYHQ/s486/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.06%2BPM%2B%25281%2529.jpeg](https://1.bp.blogspot.com/-wMpWWOgJLKc/YBpUGk2ZXNI/AAAAAAAAAgs/39F2BiDNFQw1fOmfHDsdT5nQ0MzKISl8wCLcBGAsYHQ/s486/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.06%2BPM%2B%25281%2529.jpeg)

9. Dan masukkan juga perintah nano /etc/hosts agar dapat menambahkan host dan juga ip nya

![https://1.bp.blogspot.com/-W88p3q2RElM/YBpUHJD2I2I/AAAAAAAAAg0/4h6eXGk7PSkaXNmwhqNM-UY_Fp4ta003gCLcBGAsYHQ/s507/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.07%2BPM%2B%25281%2529.jpeg](https://1.bp.blogspot.com/-W88p3q2RElM/YBpUHJD2I2I/AAAAAAAAAg0/4h6eXGk7PSkaXNmwhqNM-UY_Fp4ta003gCLcBGAsYHQ/s507/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.07%2BPM%2B%25281%2529.jpeg)

10. Untuk menambahkan ip pada Enp0s8 kalian dapat menggunakan dan memasukkan perintah nano /etc/network/interfaces

![https://1.bp.blogspot.com/-jvxvxBtVMhQ/YBpUFAqp23I/AAAAAAAAAgQ/vhHsvA5YM30pWjy3Hluu9EtMyAhpySiPgCLcBGAsYHQ/s579/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.03%2BPM%2B%25281%2529.jpeg](https://1.bp.blogspot.com/-jvxvxBtVMhQ/YBpUFAqp23I/AAAAAAAAAgQ/vhHsvA5YM30pWjy3Hluu9EtMyAhpySiPgCLcBGAsYHQ/s579/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.03%2BPM%2B%25281%2529.jpeg)

11. Untuk menambahkan domain name dan ip nya, gunakan dan masukkan perintah nano /etc/named.conf.default-zones

![https://1.bp.blogspot.com/-ujv6RhqE3IU/YBpUFvRqZKI/AAAAAAAAAgY/hy_UROYpfK83qbLV-Pa7wW2qpRuPAQzsgCLcBGAsYHQ/s588/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.04%2BPM.jpeg](https://1.bp.blogspot.com/-ujv6RhqE3IU/YBpUFvRqZKI/AAAAAAAAAgY/hy_UROYpfK83qbLV-Pa7wW2qpRuPAQzsgCLcBGAsYHQ/s588/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.04%2BPM.jpeg)

12. Masukkan perintah cp db. 127 db. 192 dan perintah cp db. local db. (domain name)

![https://1.bp.blogspot.com/-9ocIReq7bEQ/YBpUGRkvMtI/AAAAAAAAAgk/HTIzpKDocuEjx1Ac5Vie4WE4SCvVv7VQwCLcBGAsYHQ/s431/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.05%2BPM%2B%25282%2529.jpeg](https://1.bp.blogspot.com/-9ocIReq7bEQ/YBpUGRkvMtI/AAAAAAAAAgk/HTIzpKDocuEjx1Ac5Vie4WE4SCvVv7VQwCLcBGAsYHQ/s431/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.05%2BPM%2B%25282%2529.jpeg)

13. Kemudian masukan perintah nano db. 192

![https://1.bp.blogspot.com/-kpzUi1ZTZpo/YBpUHSzht0I/AAAAAAAAAg8/uyPe6CsXYiE73W2iaoIDaNq9UDEI8GJRQCLcBGAsYHQ/s473/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.07%2BPM.jpeg](https://1.bp.blogspot.com/-kpzUi1ZTZpo/YBpUHSzht0I/AAAAAAAAAg8/uyPe6CsXYiE73W2iaoIDaNq9UDEI8GJRQCLcBGAsYHQ/s473/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.07%2BPM.jpeg)

14. Dan masukkan perintah db. (domain name)

![https://1.bp.blogspot.com/-Gyw4Y3HDp5g/YBpUGaFwS1I/AAAAAAAAAgo/hXKUP1SR84Uc7TlR96cXlC7DJQ9AjveeQCLcBGAsYHQ/s488/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.05%2BPM.jpeg](https://1.bp.blogspot.com/-Gyw4Y3HDp5g/YBpUGaFwS1I/AAAAAAAAAgo/hXKUP1SR84Uc7TlR96cXlC7DJQ9AjveeQCLcBGAsYHQ/s488/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.05%2BPM.jpeg) 

15. Untuk mengubah ip yang sesuai, gunakan dan masukkan perintah nano /etc/resolv.conf 

![https://1.bp.blogspot.com/-U83QdQHXXyQ/YBpUFxPY6GI/AAAAAAAAAgg/W-WMeEUzSCMlu0yNWBdMFLuEuUUfOfUfwCLcBGAsYHQ/s550/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.05%2BPM%2B%25281%2529.jpeg](https://1.bp.blogspot.com/-U83QdQHXXyQ/YBpUFxPY6GI/AAAAAAAAAgg/W-WMeEUzSCMlu0yNWBdMFLuEuUUfOfUfwCLcBGAsYHQ/s550/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.05%2BPM%2B%25281%2529.jpeg)

16. Untuk me restart gunakan dan masukkan perintah /etc/init.d/networking restart

![https://1.bp.blogspot.com/-WYnauRuK9UY/YBpUHRQiTbI/AAAAAAAAAg4/qrNHxu_H6L8AQQZR3BH-GAayIB01UWD4QCLcBGAsYHQ/s475/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.07%2BPM%2B%25282%2529.jpeg](https://1.bp.blogspot.com/-WYnauRuK9UY/YBpUHRQiTbI/AAAAAAAAAg4/qrNHxu_H6L8AQQZR3BH-GAayIB01UWD4QCLcBGAsYHQ/s475/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.07%2BPM%2B%25282%2529.jpeg)

17. Kemudian kita tes dengan menggunakan perintah nestat -tulpen, hal ini supaya kita tau bahwa sudah LISTEN atau belum nya

![https://1.bp.blogspot.com/-QOJeGhIyKtA/YBpUFOF5MvI/AAAAAAAAAgU/SYBYEtJU3Z8N3a_7EPFX3ZrxzrPfF4-WgCLcBGAsYHQ/s807/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.04%2BPM%2B%25281%2529.jpeg](https://1.bp.blogspot.com/-QOJeGhIyKtA/YBpUFOF5MvI/AAAAAAAAAgU/SYBYEtJU3Z8N3a_7EPFX3ZrxzrPfF4-WgCLcBGAsYHQ/s807/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.04%2BPM%2B%25281%2529.jpeg)

Melakukan PENGUJIAN 

18. masukkan perintah nslookup (domain name), kalau sudah muncul name, server, dan addressnya

![https://1.bp.blogspot.com/-lOweWlYTU6E/YBpUGpoGK-I/AAAAAAAAAgw/552HQCMsBLcr91eQR3T49JXUCzFWhcUQwCLcBGAsYHQ/s392/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.06%2BPM.jpeg](https://1.bp.blogspot.com/-lOweWlYTU6E/YBpUGpoGK-I/AAAAAAAAAgw/552HQCMsBLcr91eQR3T49JXUCzFWhcUQwCLcBGAsYHQ/s392/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.06%2BPM.jpeg)

19. Dan perintah nslookup (ip), apabila sudah kelihatan atu muncul name, server, dan addressnya, hak itu menandakan bahwa pengujian nya berhasil.

![https://1.bp.blogspot.com/-Tqs1Fbn3vnk/YBpUFzAfgQI/AAAAAAAAAgc/aaCH6QV6idQXtWjTLNghmPfqNKg-TKbBQCLcBGAsYHQ/s378/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.04%2BPM%2B%25282%2529.jpeg](https://1.bp.blogspot.com/-Tqs1Fbn3vnk/YBpUFzAfgQI/AAAAAAAAAgc/aaCH6QV6idQXtWjTLNghmPfqNKg-TKbBQCLcBGAsYHQ/s378/WhatsApp%2BImage%2B2021-02-02%2Bat%2B10.33.04%2BPM%2B%25282%2529.jpeg)