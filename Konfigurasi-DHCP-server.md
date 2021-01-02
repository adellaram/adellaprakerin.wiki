1. Langkah pertama kita lakukan ping

![https://1.bp.blogspot.com/-9cQymKeFHME/X_CF0t6OZTI/AAAAAAAAAZI/WR45NwyCEtM0g-2FDBr-HrZ3NXdNX1JjwCLcBGAsYHQ/s320/Screenshot_3%2B%25281%2529.jpg](https://1.bp.blogspot.com/-9cQymKeFHME/X_CF0t6OZTI/AAAAAAAAAZI/WR45NwyCEtM0g-2FDBr-HrZ3NXdNX1JjwCLcBGAsYHQ/s320/Screenshot_3%2B%25281%2529.jpg)


2. lalu kita unduh dhcp servernya dengan menggunakan perintah **apt install isc-dhcp-server**

![https://1.bp.blogspot.com/-6usWHpSg2a4/X_CF3k4XITI/AAAAAAAAAZw/dRU2UcKPsNIRyf8PtnNafbcAueeEuTKWgCLcBGAsYHQ/s320/Screenshot_5.jpg](https://1.bp.blogspot.com/-6usWHpSg2a4/X_CF3k4XITI/AAAAAAAAAZw/dRU2UcKPsNIRyf8PtnNafbcAueeEuTKWgCLcBGAsYHQ/s320/Screenshot_5.jpg)

3. kemudian masukan perintah **nano /etc/network interfaces** dan ubah address, gateway, dan juga dns servernya, lalu ubah juga dengan ip yg terhubung ke internet.

![https://1.bp.blogspot.com/-G3KgfaPP4CU/X_CF4mmIGTI/AAAAAAAAAZ8/KUNHT2W_tkYPrhq0fyV9DShVsayxDGFXACLcBGAsYHQ/s320/Screenshot_6.jpg](https://1.bp.blogspot.com/-G3KgfaPP4CU/X_CF4mmIGTI/AAAAAAAAAZ8/KUNHT2W_tkYPrhq0fyV9DShVsayxDGFXACLcBGAsYHQ/s320/Screenshot_6.jpg)






4. Setelah itu kita dapat mengubah ip pada host nya dengan perintah **nano /etc/hosts**


![https://1.bp.blogspot.com/-kYbaEVSCxgw/X_CF3MLwF2I/AAAAAAAAAZo/a5JRnymc-dIxqktONQZVVnc5saHIvE1JgCLcBGAsYHQ/s320/Screenshot_5%2B%25281%2529.jpg](https://1.bp.blogspot.com/-kYbaEVSCxgw/X_CF3MLwF2I/AAAAAAAAAZo/a5JRnymc-dIxqktONQZVVnc5saHIvE1JgCLcBGAsYHQ/s320/Screenshot_5%2B%25281%2529.jpg)

6. kemudian kita restart dhcp nya dengan perintah **/etc/init.d/networking restart**

![https://1.bp.blogspot.com/-eD4KRMuRToM/X_CF2RQg4EI/AAAAAAAAAZc/HVpQS4LF3OQfi0O86n-qtqWkVosZe1t3QCLcBGAsYHQ/s320/Screenshot_4.jpg](https://1.bp.blogspot.com/-eD4KRMuRToM/X_CF2RQg4EI/AAAAAAAAAZc/HVpQS4LF3OQfi0O86n-qtqWkVosZe1t3QCLcBGAsYHQ/s320/Screenshot_4.jpg)

7.  setelah selesai melakukan restart dengan perintah **/etc/init.d/isc-dhcp-server restart**, kita cek status dhcp nya,kalau sudah aktif kita dapat melakukan pengujian

![https://1.bp.blogspot.com/-lVrATfy8WHY/X_CFzMgZHPI/AAAAAAAAAY0/ewxfMrwK44c4FNg4ld9kkeYIq95XKMlWQCLcBGAsYHQ/s320/Screenshot_10.jpg](https://1.bp.blogspot.com/-lVrATfy8WHY/X_CFzMgZHPI/AAAAAAAAAY0/ewxfMrwK44c4FNg4ld9kkeYIq95XKMlWQCLcBGAsYHQ/s320/Screenshot_10.jpg)


8. jika berhasil maka tampilan nya akan seperti ini

![https://1.bp.blogspot.com/-Hssxp8o1A_U/X_CFz63J8HI/AAAAAAAAAZA/2oFo8YLMI_MOVjD653PXwb3RBZRfSuxuwCLcBGAsYHQ/s320/Screenshot_11.jpg](https://1.bp.blogspot.com/-Hssxp8o1A_U/X_CFz63J8HI/AAAAAAAAAZA/2oFo8YLMI_MOVjD653PXwb3RBZRfSuxuwCLcBGAsYHQ/s320/Screenshot_11.jpg)