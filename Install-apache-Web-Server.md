1. Di langkah pertama ini kita harus login, karena saya menggunakan debian teman saya jd di root nya terdapat nama teman saya 

![https://1.bp.blogspot.com/-WPRNanIyQK8/X_LGPs7PybI/AAAAAAAAAcI/vvwMjfSiLXIaXaZBvzhWry8mL2uvx7ajwCLcBGAsYHQ/s592/Screenshot_1.png](https://1.bp.blogspot.com/-WPRNanIyQK8/X_LGPs7PybI/AAAAAAAAAcI/vvwMjfSiLXIaXaZBvzhWry8mL2uvx7ajwCLcBGAsYHQ/s592/Screenshot_1.png)

                                         Kemudian cek IP dengan menggunakan perintah **ip a**

![https://1.bp.blogspot.com/-QTGbM3lmvFs/X_LFkTk5C1I/AAAAAAAAAbA/EW4fDPSPedotINtAi0rNeuQmmEbzuG43gCLcBGAsYHQ/s802/Screenshot_3.png](https://1.bp.blogspot.com/-QTGbM3lmvFs/X_LFkTk5C1I/AAAAAAAAAbA/EW4fDPSPedotINtAi0rNeuQmmEbzuG43gCLcBGAsYHQ/s802/Screenshot_3.png)

2. Setelah login kita juga harus sambungkan jaringan caranya yaitu gunakan perintah **ping google.com**

![https://1.bp.blogspot.com/-irzn2SxxC0A/X_LFkvJaa7I/AAAAAAAAAbE/fTXfOUyNgpYMZlLw2s-TZMaReuuWt9dggCLcBGAsYHQ/s540/Screenshot_4.png](https://1.bp.blogspot.com/-irzn2SxxC0A/X_LFkvJaa7I/AAAAAAAAAbE/fTXfOUyNgpYMZlLw2s-TZMaReuuWt9dggCLcBGAsYHQ/s540/Screenshot_4.png)

3. Setelah itu gunakan perintah **apt install apache2 -y** perintah tersebut berfungsi untuk meng-install packet apache web server

![https://1.bp.blogspot.com/-4r1KnPFi5VQ/X_LF6CltL4I/AAAAAAAAAb4/4tj6r4OiFyg5ECO0VJYstV2lKJiVAbRdACLcBGAsYHQ/s799/Screenshot_4.png](https://1.bp.blogspot.com/-4r1KnPFi5VQ/X_LF6CltL4I/AAAAAAAAAb4/4tj6r4OiFyg5ECO0VJYstV2lKJiVAbRdACLcBGAsYHQ/s799/Screenshot_4.png)

4. Seterusnya kita dapat mengecek status apakah sudah siap atau belum untuk mengkoneksikan, untuk ini kita harus mengguankan perintah **systemctl status apache2** dan harus sudah ter-install yah

![https://1.bp.blogspot.com/-eb2hi2aiCrw/X_LFlaBbABI/AAAAAAAAAbM/nbzpUKA30xUfFnRj4iOepaYtIQwyXrj5wCLcBGAsYHQ/s797/Screenshot_6.png](https://1.bp.blogspot.com/-eb2hi2aiCrw/X_LFlaBbABI/AAAAAAAAAbM/nbzpUKA30xUfFnRj4iOepaYtIQwyXrj5wCLcBGAsYHQ/s797/Screenshot_6.png)

5. Lalu masukan IP Address Server kalian dan pastikan bahwa semua sudah berfungsi dengan baik dan benar. 

![https://1.bp.blogspot.com/-8_yQeqhha7w/X_LFlXzgUPI/AAAAAAAAAbQ/iytnGoA1SKsl1hL_HbA_y9w8ytVWJGObwCLcBGAsYHQ/s1365/Screenshot_7.png](https://1.bp.blogspot.com/-8_yQeqhha7w/X_LFlXzgUPI/AAAAAAAAAbQ/iytnGoA1SKsl1hL_HbA_y9w8ytVWJGObwCLcBGAsYHQ/s1365/Screenshot_7.png)


6. Agar dapat menampilkan seluruh file yg berbeda pada folder itu tersebut, kalian terutama masuk ke dalam folder apache dan jangan lupa masukan perintah** cd /etc/apache2** dan **ls -lah **

![https://1.bp.blogspot.com/-NRBqpKyL2hA/X_LFltehH-I/AAAAAAAAAbU/xhpCEW6TdAEYG_mbvferQRIpYQ9X3tqgQCLcBGAsYHQ/s468/Screenshot_8.png](https://1.bp.blogspot.com/-NRBqpKyL2hA/X_LFltehH-I/AAAAAAAAAbU/xhpCEW6TdAEYG_mbvferQRIpYQ9X3tqgQCLcBGAsYHQ/s468/Screenshot_8.png)


7. Langkah ke- tujuh kita masih bahas folder yah, ada dua perintah untuk menampilkan seluruh file yg ada di dalam nya yaitu perintah **cd sites-available** dan perintah **Is - lah**

![https://1.bp.blogspot.com/-8UTXbaQWCi0/X_LFl6Kt6dI/AAAAAAAAAbY/GD4yqUM7AaQssIEQOcgOucY-3qHXopX_ACLcBGAsYHQ/s470/Screenshot_9.png](https://1.bp.blogspot.com/-8UTXbaQWCi0/X_LFl6Kt6dI/AAAAAAAAAbY/GD4yqUM7AaQssIEQOcgOucY-3qHXopX_ACLcBGAsYHQ/s470/Screenshot_9.png)

8. Kemudian mesuk ke perintah **less 000-default.conf** perintah ini berfungsi untuk menampilkan sebuah konten file atau output dari suatu perintah yg ada dalam halaman 000-default.conf tersebut 

![https://1.bp.blogspot.com/-w58McQj31dw/X_LFiU6X5DI/AAAAAAAAAak/tN4AJdTnj28uQgnBZ97IuMub3_6iXBj4gCLcBGAsYHQ/s667/Screenshot_10.png](https://1.bp.blogspot.com/-w58McQj31dw/X_LFiU6X5DI/AAAAAAAAAak/tN4AJdTnj28uQgnBZ97IuMub3_6iXBj4gCLcBGAsYHQ/s667/Screenshot_10.png)


9. Kita juga dapat memasukkan perintah  **less default-ssl.conf**  perintah ini berfungsi untuk adanya tampilan sebuah konten juga yang file output nya dari suatu perintah di dalam halaman 

![https://1.bp.blogspot.com/-7Ea5sWLwDpk/X_LFiQIE6DI/AAAAAAAAAao/3TIYRmXMaaY6z1JF4tnC7_JmwKERf8nywCLcBGAsYHQ/s533/Screenshot_11.png](https://1.bp.blogspot.com/-7Ea5sWLwDpk/X_LFiQIE6DI/AAAAAAAAAao/3TIYRmXMaaY6z1JF4tnC7_JmwKERf8nywCLcBGAsYHQ/s533/Screenshot_11.png)

Tampilan tersebut seperi pada gambar dibawah ini!

![https://1.bp.blogspot.com/-5O73F2Wi3To/X_LFjXtw_aI/AAAAAAAAAas/-VMT9JVKle8Oq-woBHMzIwio2d_epHAXwCLcBGAsYHQ/s712/Screenshot_12.png](https://1.bp.blogspot.com/-5O73F2Wi3To/X_LFjXtw_aI/AAAAAAAAAas/-VMT9JVKle8Oq-woBHMzIwio2d_epHAXwCLcBGAsYHQ/s712/Screenshot_12.png) 

10. Agar dapat keluar dari folder sites-avaliable kita dapat menggunakan perintah **cd ..** dan asuk perintah **Is -lah** agar seluruh tampilah file nya kelihatan 


![https://1.bp.blogspot.com/-GzKR_W3CRnM/X_LFjta9TqI/AAAAAAAAAaw/TSQMFm-RDbAYsfRG8eg-qEb4nzgzpf4ngCLcBGAsYHQ/s460/Screenshot_13.png](https://1.bp.blogspot.com/-GzKR_W3CRnM/X_LFjta9TqI/AAAAAAAAAaw/TSQMFm-RDbAYsfRG8eg-qEb4nzgzpf4ngCLcBGAsYHQ/s460/Screenshot_13.png)

11. Dan agar dapat masik ke dalam folder sites-enable , kalian bisa menggunakan perintah **cd sites-enabled** lalu gunakan juga perintah **Is -lah** supaya dapat terlihat teampilan seluruh file yg ada di dalam folder tersebut 

![https://1.bp.blogspot.com/-YwO2DAdrpSQ/X_LFjgt7oOI/AAAAAAAAAa0/qLk7nN5KXrsK85U6mli6GR4-MJirBBU8ACLcBGAsYHQ/s783/Screenshot_14.png](https://1.bp.blogspot.com/-YwO2DAdrpSQ/X_LFjgt7oOI/AAAAAAAAAa0/qLk7nN5KXrsK85U6mli6GR4-MJirBBU8ACLcBGAsYHQ/s783/Screenshot_14.png)


12. Di langkah terakhir ini caranya agar dapat melihat isi file 000-default.conf kalian bisa gunakan perintah **cat 000-default.conf**

![https://1.bp.blogspot.com/-6fHc-l4vlks/X_LFj2s82jI/AAAAAAAAAa4/TY5rq2zlrGsnsdJRSspSn5t7jGK5aXegQCLcBGAsYHQ/s662/Screenshot_15.png](https://1.bp.blogspot.com/-6fHc-l4vlks/X_LFj2s82jI/AAAAAAAAAa4/TY5rq2zlrGsnsdJRSspSn5t7jGK5aXegQCLcBGAsYHQ/s662/Screenshot_15.png)

