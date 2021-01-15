1. Langkah pertama ini kita atur dahulu Network di adapter 1 dan 2 menjadi Bridge Adapter

![https://1.bp.blogspot.com/-7llJfDyr1mU/YAElCTsLXbI/AAAAAAAABjo/ke-K4prb2-QxsABsD24RmAL51FKEnZ8egCLcBGAsYHQ/s918/Screenshot_1.png](https://1.bp.blogspot.com/-7llJfDyr1mU/YAElCTsLXbI/AAAAAAAABjo/ke-K4prb2-QxsABsD24RmAL51FKEnZ8egCLcBGAsYHQ/s918/Screenshot_1.png)

2. Lalu login, seperti biasa dengan  debian 

![https://1.bp.blogspot.com/-m4sxrRKgGtc/YAElF5RU3fI/AAAAAAAABkQ/RgL1Sr5kXaAU_7DArUFbeHCvWXn0OS0JwCLcBGAsYHQ/s594/Screenshot_2.png](https://1.bp.blogspot.com/-m4sxrRKgGtc/YAElF5RU3fI/AAAAAAAABkQ/RgL1Sr5kXaAU_7DArUFbeHCvWXn0OS0JwCLcBGAsYHQ/s594/Screenshot_2.png)

3. Masukkan menggunakan perintah ip a supaya dapat melihat pengaturan ip address yg ada di server nya tersebut

![https://1.bp.blogspot.com/-vf08636aBbs/YAElImqaOHI/AAAAAAAABk8/_P4Lby8rn8EJKh998FdD6R44Uu05i-N-ACLcBGAsYHQ/s803/Screenshot_3.png](https://1.bp.blogspot.com/-vf08636aBbs/YAElImqaOHI/AAAAAAAABk8/_P4Lby8rn8EJKh998FdD6R44Uu05i-N-ACLcBGAsYHQ/s803/Screenshot_3.png)

4. Gunakan perintah cd / var/www agar masuk ke direktori /var/www dan perintah Is -lah agar dapat melihat file yang ada di direktori

![https://1.bp.blogspot.com/-RKUYXh3FWqo/YAElJOtQ7uI/AAAAAAAABlA/kN922_zFkIc4yejoPExk6ex1aOCrMOH9wCLcBGAsYHQ/s398/Screenshot_4.png](https://1.bp.blogspot.com/-RKUYXh3FWqo/YAElJOtQ7uI/AAAAAAAABlA/kN922_zFkIc4yejoPExk6ex1aOCrMOH9wCLcBGAsYHQ/s398/Screenshot_4.png)

5. Setelah itu kita dapat memasukkan perintah mkdir -p atau nama file, perintah ini berfungsi untuk membuat file pada direktori

![https://1.bp.blogspot.com/-p_ym5bGpl8I/YAElJfd8PyI/AAAAAAAABlE/QWt8K6LJrrUBLm9jqanvsqKqmOxfOGLyQCLcBGAsYHQ/s324/Screenshot_5.png](https://1.bp.blogspot.com/-p_ym5bGpl8I/YAElJfd8PyI/AAAAAAAABlE/QWt8K6LJrrUBLm9jqanvsqKqmOxfOGLyQCLcBGAsYHQ/s324/Screenshot_5.png)

6. Kemudian kita  juga harus memasukkan perintah cd /etc/apache2/ supaya dapat masuk ke direktori /etc/apache2

![https://1.bp.blogspot.com/-7Re_VSmJhxc/YAElJV_xsqI/AAAAAAAABlI/yt-rxc2YU7Un3p5UWyhNS1EytXDDeDFAgCLcBGAsYHQ/s328/Screenshot_6.png](https://1.bp.blogspot.com/-7Re_VSmJhxc/YAElJV_xsqI/AAAAAAAABlI/yt-rxc2YU7Un3p5UWyhNS1EytXDDeDFAgCLcBGAsYHQ/s328/Screenshot_6.png)

7. Di langkah ke tujuh ini, untuk masuk ke direktori sites-avaliable kalian gunakan perintah cd sites-avaliable dan untuk melihat file yg ada di direktori tersebut kalian harus masukkan perintah Is -lah

![https://1.bp.blogspot.com/-iOxv01CcEpU/YAElJ34aCSI/AAAAAAAABlM/Bd01JEXLhCgd1bp5RpDUKEzXGTt4YX09QCLcBGAsYHQ/s478/Screenshot_7.png](https://1.bp.blogspot.com/-iOxv01CcEpU/YAElJ34aCSI/AAAAAAAABlM/Bd01JEXLhCgd1bp5RpDUKEzXGTt4YX09QCLcBGAsYHQ/s478/Screenshot_7.png)

8. Setelah itu masukan perintah cp 000-default.conf

![https://1.bp.blogspot.com/-v_pCRJeUnwI/YAElKJTP3qI/AAAAAAAABlQ/fY23vflrAUkROrOWmKIthCJXJ6p2JMP6QCLcBGAsYHQ/s626/Screenshot_8.png](https://1.bp.blogspot.com/-v_pCRJeUnwI/YAElKJTP3qI/AAAAAAAABlQ/fY23vflrAUkROrOWmKIthCJXJ6p2JMP6QCLcBGAsYHQ/s626/Screenshot_8.png)

9. Agar dapat mengedit file yang ada di direktori, kalian bisa masukkan perintah nano (nama file). conf

![https://1.bp.blogspot.com/--0NJKPWt9FI/YAElKOHe-zI/AAAAAAAABlU/48v6sINqYJAtqyYOklElYn1RIOICC_sUACLcBGAsYHQ/s668/Screenshot_9.png](https://1.bp.blogspot.com/--0NJKPWt9FI/YAElKOHe-zI/AAAAAAAABlU/48v6sINqYJAtqyYOklElYn1RIOICC_sUACLcBGAsYHQ/s668/Screenshot_9.png)

10. Untuk masuk ke direktori /var/www kalian dapat menggunakan perintah cd /var/www

![https://1.bp.blogspot.com/-Kfa83Gi2Wh8/YAElCX5AJDI/AAAAAAAABjs/-4SnQYzGiTk11yq_SqDct1BM1uRu2ZfhwCLcBGAsYHQ/s439/Screenshot_10.png](https://1.bp.blogspot.com/-Kfa83Gi2Wh8/YAElCX5AJDI/AAAAAAAABjs/-4SnQYzGiTk11yq_SqDct1BM1uRu2ZfhwCLcBGAsYHQ/s439/Screenshot_10.png)

11. Perintah chamod -R 755 /var/www digunakan untuk mengubah hak akses direktori
 /var/www supaya menjadi 755

![https://1.bp.blogspot.com/-ka9MvqkF-eI/YAElCOXcLzI/AAAAAAAABjk/9Gd49GSIDuwYkOxVRXlPNwO2q86jNP2zACLcBGAsYHQ/s402/Screenshot_11.png](https://1.bp.blogspot.com/-ka9MvqkF-eI/YAElCOXcLzI/AAAAAAAABjk/9Gd49GSIDuwYkOxVRXlPNwO2q86jNP2zACLcBGAsYHQ/s402/Screenshot_11.png)

12. Dan seperti biasa untuk masuk ke direktori kita dapat menggunakan perintah cd (nama file) 

![https://1.bp.blogspot.com/-RQTwHFqz04g/YAElDGTLBSI/AAAAAAAABjw/PB7z5qlJlJMLAMjEm6ZR5GavhwqbErkWwCLcBGAsYHQ/s252/Screenshot_12.png](https://1.bp.blogspot.com/-RQTwHFqz04g/YAElDGTLBSI/AAAAAAAABjw/PB7z5qlJlJMLAMjEm6ZR5GavhwqbErkWwCLcBGAsYHQ/s252/Screenshot_12.png)

13. Kemudian masukkan perintah touch (nama file). dan txt untuk membuat file kosong 

![https://1.bp.blogspot.com/-TLOHbHMEZ3U/YAElDlG55FI/AAAAAAAABj0/vjBHlGhlitofVCk1iX2YiC9j52DZI1I2QCLcBGAsYHQ/s366/Screenshot_14.png](https://1.bp.blogspot.com/-TLOHbHMEZ3U/YAElDlG55FI/AAAAAAAABj0/vjBHlGhlitofVCk1iX2YiC9j52DZI1I2QCLcBGAsYHQ/s366/Screenshot_14.png)

14. Untuk mengedit teks, gunakan dan masukkan perintah nano (nama file). txt

![https://1.bp.blogspot.com/-cZH4fGwxHTo/YAElDr7_pHI/AAAAAAAABj4/s36lb-Us9gkTJLbF57HqBJkVd2m4-2Y_gCLcBGAsYHQ/s528/Screenshot_13.png](https://1.bp.blogspot.com/-cZH4fGwxHTo/YAElDr7_pHI/AAAAAAAABj4/s36lb-Us9gkTJLbF57HqBJkVd2m4-2Y_gCLcBGAsYHQ/s528/Screenshot_13.png)

15. Untuk keluar dari file, kalian dapat memasukkan perintah cd ..

![https://1.bp.blogspot.com/-hoeN_CwC8eo/YAElD2DbO_I/AAAAAAAABj8/hShKFaJSBOI8GvTDWMnLUTvXTBA7BI81wCLcBGAsYHQ/s276/Screenshot_15.png](https://1.bp.blogspot.com/-hoeN_CwC8eo/YAElD2DbO_I/AAAAAAAABj8/hShKFaJSBOI8GvTDWMnLUTvXTBA7BI81wCLcBGAsYHQ/s276/Screenshot_15.png)

16. Dan untuk masuk ke direktori, kalian dapat memasukkan perintah cd training

![https://1.bp.blogspot.com/-4axO6Ido7eY/YAElEahXIjI/AAAAAAAABkA/Kt1VNjVr49cvRi0eoDBAMWJVO0o9WZBywCLcBGAsYHQ/s276/Screenshot_16.png](https://1.bp.blogspot.com/-4axO6Ido7eY/YAElEahXIjI/AAAAAAAABkA/Kt1VNjVr49cvRi0eoDBAMWJVO0o9WZBywCLcBGAsYHQ/s276/Screenshot_16.png) 

17. Untuk membuat file kosong, gunakan dan masukkan perintah touch (nama file). txt

![https://1.bp.blogspot.com/-ea-ElB-lgas/YAElEYeicCI/AAAAAAAABkE/dv48Wn_FJRsBAHvHwWFeQwmho5GdC3SNACLcBGAsYHQ/s409/Screenshot_17.png](https://1.bp.blogspot.com/-ea-ElB-lgas/YAElEYeicCI/AAAAAAAABkE/dv48Wn_FJRsBAHvHwWFeQwmho5GdC3SNACLcBGAsYHQ/s409/Screenshot_17.png)

18. Untuk mengedit teks, kita gunakan dan masukkan perintah nano (nama file). txt

![https://1.bp.blogspot.com/-z5Wb2VCD0Xs/YAElEolIoLI/AAAAAAAABkI/0YzOMeXYcG0cxEE0eITeTv9vtTl6OndJgCLcBGAsYHQ/s506/Screenshot_18.png](https://1.bp.blogspot.com/-z5Wb2VCD0Xs/YAElEolIoLI/AAAAAAAABkI/0YzOMeXYcG0cxEE0eITeTv9vtTl6OndJgCLcBGAsYHQ/s506/Screenshot_18.png)

19. Untuk masuk ke direktori /etc/apache2/ kita gunakan dan masukkan perintah cd /etc/apache2 dan untuk melihat file yang ada pada direktori kita dapat memasukkan perintah Is 

![https://1.bp.blogspot.com/-eCSPVZ01tFc/YAElFkb9SnI/AAAAAAAABkM/_ZgBVEf-dWoc6AUnTHJgxJFtmqw8QTjugCLcBGAsYHQ/s620/Screenshot_19.png](https://1.bp.blogspot.com/-eCSPVZ01tFc/YAElFkb9SnI/AAAAAAAABkM/_ZgBVEf-dWoc6AUnTHJgxJFtmqw8QTjugCLcBGAsYHQ/s620/Screenshot_19.png)

20. Untuk menambhkan virtual host tersebut menjadi Listen 8001 kita masukkan perintah nano ports.conf 

![https://1.bp.blogspot.com/-rG9W5jQn7wU/YAElGQ_R1oI/AAAAAAAABkU/6ncwT4EynUEKulPpV-VLWBOsoXoD78GeQCLcBGAsYHQ/s600/Screenshot_20.png](https://1.bp.blogspot.com/-rG9W5jQn7wU/YAElGQ_R1oI/AAAAAAAABkU/6ncwT4EynUEKulPpV-VLWBOsoXoD78GeQCLcBGAsYHQ/s600/Screenshot_20.png)

21. Kemudian masuk juga ke perintah cd sites-avaliable nah perintah ini berfungsi untuk masuk ke direktori sites-avaliable dan untuk melihat file yang ada di direktori kita juga gunakan perintah Is -lah

![https://1.bp.blogspot.com/-urZhLKTY_xo/YAElGaD2JNI/AAAAAAAABkY/Dui9ItRtSRUsdtjVw_GzW1RDStNXbBrAACLcBGAsYHQ/s479/Screenshot_21.png](https://1.bp.blogspot.com/-urZhLKTY_xo/YAElGaD2JNI/AAAAAAAABkY/Dui9ItRtSRUsdtjVw_GzW1RDStNXbBrAACLcBGAsYHQ/s479/Screenshot_21.png)

22. Untuk mengedit teks, kita dapat memasukkan perintah nano (nama file).conf

![https://1.bp.blogspot.com/-ywJwtwPMzFw/YAElGlEnmFI/AAAAAAAABkc/GMrlGAQaRlkY4fcU_zpexfxHM8WEOCgOgCLcBGAsYHQ/s667/Screenshot_22.png](https://1.bp.blogspot.com/-ywJwtwPMzFw/YAElGlEnmFI/AAAAAAAABkc/GMrlGAQaRlkY4fcU_zpexfxHM8WEOCgOgCLcBGAsYHQ/s667/Screenshot_22.png)

23. Kita juga perlu mengaktifkan virtual host, untuk itu kita dapat memasukkan perintah a2ensite (nama file). conf agar virtual host tersebut aktif

![https://1.bp.blogspot.com/-fOOhWUslU0M/YAElHK8LS0I/AAAAAAAABkg/Zu5GOWav3u0Z4UwjOb6PvT3BNwxFl8NEQCLcBGAsYHQ/s531/Screenshot_23.png](https://1.bp.blogspot.com/-fOOhWUslU0M/YAElHK8LS0I/AAAAAAAABkg/Zu5GOWav3u0Z4UwjOb6PvT3BNwxFl8NEQCLcBGAsYHQ/s531/Screenshot_23.png)

                                               Lalu aktifkan dengan perintah systemctl reload apache2

![https://1.bp.blogspot.com/-EzQoPElcHP4/YAElHH92ZaI/AAAAAAAABkk/jeU-zWVI4tIY7Ix91JtmpufEObGlS9W8gCLcBGAsYHQ/s541/Screenshot_24.png](https://1.bp.blogspot.com/-EzQoPElcHP4/YAElHH92ZaI/AAAAAAAABkk/jeU-zWVI4tIY7Ix91JtmpufEObGlS9W8gCLcBGAsYHQ/s541/Screenshot_24.png)

24. Setelah itu bukalah browser dan tidak lupa memasukkan ip nya, dan masuk ke file yg sudah di buat

![https://1.bp.blogspot.com/-9u-fri_p-nM/YAElHloj9II/AAAAAAAABks/L-YaxTr97-g5ujgb2XVKZX88PU6BSFkpgCLcBGAsYHQ/s458/Screenshot_25.png](https://1.bp.blogspot.com/-9u-fri_p-nM/YAElHloj9II/AAAAAAAABks/L-YaxTr97-g5ujgb2XVKZX88PU6BSFkpgCLcBGAsYHQ/s458/Screenshot_25.png)

                                         Dan jika dibuka filenya maka terlihat teks seperti dibawah ini

![https://1.bp.blogspot.com/-Q05KXeII0Pg/YAElHoP2XsI/AAAAAAAABko/vaSGRy7YOSEfJoZpA03HDDrqfS_YsRg1ACLcBGAsYHQ/s388/Screenshot_26.png](https://1.bp.blogspot.com/-Q05KXeII0Pg/YAElHoP2XsI/AAAAAAAABko/vaSGRy7YOSEfJoZpA03HDDrqfS_YsRg1ACLcBGAsYHQ/s388/Screenshot_26.png)

25. Kemudian tab di browser dan juga masukkan ip nya kembali lalu tambahkan host 8001, dan masuk ke file yang sudah tertera atau sudah dibuat.

![https://1.bp.blogspot.com/-gSvUU4yZRFU/YAElINM0F7I/AAAAAAAABkw/od4cYs0Z3nYR8dxlkvQv9af4_zOsuREXACLcBGAsYHQ/s456/Screenshot_27.png](https://1.bp.blogspot.com/-gSvUU4yZRFU/YAElINM0F7I/AAAAAAAABkw/od4cYs0Z3nYR8dxlkvQv9af4_zOsuREXACLcBGAsYHQ/s456/Screenshot_27.png)

                                         Dan jika dibuka filenya maka terlihat teks seperti dibawah ini

![https://1.bp.blogspot.com/-WrpwDpFejrA/YAElIWyrGrI/AAAAAAAABk0/YdPwxIUmIaAEvPR5l19bdCLVj0g-VoC1gCLcBGAsYHQ/s461/Screenshot_28.png](https://1.bp.blogspot.com/-WrpwDpFejrA/YAElIWyrGrI/AAAAAAAABk0/YdPwxIUmIaAEvPR5l19bdCLVj0g-VoC1gCLcBGAsYHQ/s461/Screenshot_28.png)