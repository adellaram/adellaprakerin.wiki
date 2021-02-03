1. Masuk/Login pada Debian

![https://1.bp.blogspot.com/-ROGD4dfah3U/YBpK2WveHnI/AAAAAAAAAcg/5YcIlB7J4TsLKmHJ9a0ZDgEjxxjsR5NIgCLcBGAsYHQ/s517/Screenshot_1.png](https://1.bp.blogspot.com/-ROGD4dfah3U/YBpK2WveHnI/AAAAAAAAAcg/5YcIlB7J4TsLKmHJ9a0ZDgEjxxjsR5NIgCLcBGAsYHQ/s517/Screenshot_1.png)

2. Untuk melihat pengaturan IP Address pada server, gunakan dan masukkan perintah ip a

![https://1.bp.blogspot.com/-UfEMpIMvXJ0/YBpK7zQBiqI/AAAAAAAAAdA/1M2Mu-ClO-4vs1qEB_mpC7hQmFrKXMEIQCLcBGAsYHQ/s732/Screenshot_2.png](https://1.bp.blogspot.com/-UfEMpIMvXJ0/YBpK7zQBiqI/AAAAAAAAAdA/1M2Mu-ClO-4vs1qEB_mpC7hQmFrKXMEIQCLcBGAsYHQ/s732/Screenshot_2.png)

3. Untuk mengunduh paket dari repositorynya, masukkan perintah apt-get update

![https://1.bp.blogspot.com/-Rplb3l9t3jQ/YBpK77euGFI/AAAAAAAAAdE/COAoLZXjfv0mZyue3Ht_JbhbDWyrpx2cgCLcBGAsYHQ/s641/Screenshot_3.png](https://1.bp.blogspot.com/-Rplb3l9t3jQ/YBpK77euGFI/AAAAAAAAAdE/COAoLZXjfv0mZyue3Ht_JbhbDWyrpx2cgCLcBGAsYHQ/s641/Screenshot_3.png)

4. Nah untuk menginstal proftpdnya, gunakan perintah apt-get install proftpd 

![https://1.bp.blogspot.com/-QgELkWHnMrQ/YBpOkvjrC9I/AAAAAAAAAe4/cCDCEbyTKksgyd8Iuiet2wq4T8gx5tsTwCLcBGAsYHQ/s1077/Screenshot_4.png](https://1.bp.blogspot.com/-QgELkWHnMrQ/YBpOkvjrC9I/AAAAAAAAAe4/cCDCEbyTKksgyd8Iuiet2wq4T8gx5tsTwCLcBGAsYHQ/s1077/Screenshot_4.png)

5. Dan masukkan perintah proftpd -v

![https://1.bp.blogspot.com/-vEB_dxE-v3s/YBpK8wfWMiI/AAAAAAAAAdI/SJInUpcZSB42ximS5LpXvl9Hh_VXi-q5gCLcBGAsYHQ/s257/Screenshot_5.png](https://1.bp.blogspot.com/-vEB_dxE-v3s/YBpK8wfWMiI/AAAAAAAAAdI/SJInUpcZSB42ximS5LpXvl9Hh_VXi-q5gCLcBGAsYHQ/s257/Screenshot_5.png)

6. Kemudian nasukkan perintah cd /etc/proftpd agar masuk ke direktori /etc/proftpd

![https://1.bp.blogspot.com/-KneFGzTLi0Q/YBpK9Frl5tI/AAAAAAAAAdM/WlFina3wZuYgss8Ei1urnYri_DBfLc1_wCLcBGAsYHQ/s294/Screenshot_6.png](https://1.bp.blogspot.com/-KneFGzTLi0Q/YBpK9Frl5tI/AAAAAAAAAdM/WlFina3wZuYgss8Ei1urnYri_DBfLc1_wCLcBGAsYHQ/s294/Screenshot_6.png)

7. Dan tambahkan user dengan perintah adduser (name user), setelah itu masukkan password dan enter kemudian pilih y

![https://1.bp.blogspot.com/-gVlAuV1a1Nk/YBpOWJxGCoI/AAAAAAAAAek/wNuYm1qkTBYX7WljyaQ9qqYQApKyle4qACLcBGAsYHQ/s369/Screenshot_7.png](https://1.bp.blogspot.com/-gVlAuV1a1Nk/YBpOWJxGCoI/AAAAAAAAAek/wNuYm1qkTBYX7WljyaQ9qqYQApKyle4qACLcBGAsYHQ/s369/Screenshot_7.png)

8. Untuk membuat file pada direktori, gunakan dan masukkan perintah mkdir ftpserver (name user) 

![https://1.bp.blogspot.com/-I755VdVKilE/YBpOlfudc-I/AAAAAAAAAfA/w_9GkKQB8QY-lIpbDdv6NYBxpHeW2VrmQCLcBGAsYHQ/s338/Screenshot_8.png](https://1.bp.blogspot.com/-I755VdVKilE/YBpOlfudc-I/AAAAAAAAAfA/w_9GkKQB8QY-lIpbDdv6NYBxpHeW2VrmQCLcBGAsYHQ/s338/Screenshot_8.png)

9. Gunakan dan masukkan perintah chmod 655 ftpserver (name user) 

![https://1.bp.blogspot.com/-eJ-o2zqQZSk/YBpOWsQqj1I/AAAAAAAAAeo/J5wjrUgeANYjNNF0C36wkDPIzuA7xOBfgCLcBGAsYHQ/s358/Screenshot_9.png](https://1.bp.blogspot.com/-eJ-o2zqQZSk/YBpOWsQqj1I/AAAAAAAAAeo/J5wjrUgeANYjNNF0C36wkDPIzuA7xOBfgCLcBGAsYHQ/s358/Screenshot_9.png)

10. Masukkan juga perintah addgroup (name group) 

![https://1.bp.blogspot.com/-R1Qdfd9aAdM/YBpOSSC_EjI/AAAAAAAAAd4/N76I0l9cYVc9PEXHcQxfpGBDvJWpT7_GgCLcBGAsYHQ/s304/Screenshot_10.png](https://1.bp.blogspot.com/-R1Qdfd9aAdM/YBpOSSC_EjI/AAAAAAAAAd4/N76I0l9cYVc9PEXHcQxfpGBDvJWpT7_GgCLcBGAsYHQ/s304/Screenshot_10.png)

11. Untuk me restart kita gunakan perintah systemctl restart proftpd

![https://1.bp.blogspot.com/-Ucl4bbNHuJo/YBpOSwhPuFI/AAAAAAAAAd8/KYeh31Lmn7gmDglR5Atfq1UtiboBt9KNACLcBGAsYHQ/s379/Screenshot_11.png](https://1.bp.blogspot.com/-Ucl4bbNHuJo/YBpOSwhPuFI/AAAAAAAAAd8/KYeh31Lmn7gmDglR5Atfq1UtiboBt9KNACLcBGAsYHQ/s379/Screenshot_11.png)

12. Untuk melihat apakah sudah running, kita gunakan perintah systemctl status proftpd, setelah sudah kita dapat melakukan pengujian 

![https://1.bp.blogspot.com/-757X3dDhlgE/YBpOkiwkVLI/AAAAAAAAAe0/zobItg4MLoUIxRdx9gpEoEBo6fh00K8swCLcBGAsYHQ/s590/Screenshot_12.png](https://1.bp.blogspot.com/-757X3dDhlgE/YBpOkiwkVLI/AAAAAAAAAe0/zobItg4MLoUIxRdx9gpEoEBo6fh00K8swCLcBGAsYHQ/s590/Screenshot_12.png)

              Pengujian! 
13. Agar dapat melakukan pengujian, Terlebih dahulu buka WinSCP yang sudah di install, setelah itu login dengan memasukkan ip, username, dan password, dan ubah juga port nya menjadi 21

![https://1.bp.blogspot.com/-SUHjay3yu14/YBpOTkcJagI/AAAAAAAAAeA/QMF9GUwQ1NIaZGXOyQsVmqfEf4z4agYeQCLcBGAsYHQ/s623/Screenshot_13.png](https://1.bp.blogspot.com/-SUHjay3yu14/YBpOTkcJagI/AAAAAAAAAeA/QMF9GUwQ1NIaZGXOyQsVmqfEf4z4agYeQCLcBGAsYHQ/s623/Screenshot_13.png)

14. Di langkah ke 14 ini kita akan coba men transfer file nya

![https://1.bp.blogspot.com/-HhqXSnfmenQ/YBpOUDf5dDI/AAAAAAAAAeE/Cuh5DxPBrog1XHf5zJDZA-pDnK_fUTTLQCLcBGAsYHQ/s1076/Screenshot_14.png](https://1.bp.blogspot.com/-HhqXSnfmenQ/YBpOUDf5dDI/AAAAAAAAAeE/Cuh5DxPBrog1XHf5zJDZA-pDnK_fUTTLQCLcBGAsYHQ/s1076/Screenshot_14.png)

          nah! tampilan dibawah Ini menunjukan bahwa berhasil melakukan pengujian 

![https://1.bp.blogspot.com/-G5Yo2pXwk4M/YBpOUYchtKI/AAAAAAAAAeI/Fcpjaxi1KHYPpELCW1_FCRYAX8ONpxkdgCLcBGAsYHQ/s1077/Screenshot_15.png](https://1.bp.blogspot.com/-G5Yo2pXwk4M/YBpOUYchtKI/AAAAAAAAAeI/Fcpjaxi1KHYPpELCW1_FCRYAX8ONpxkdgCLcBGAsYHQ/s1077/Screenshot_15.png)
              

15. Kemudian masuk ke browser untuk mendownload file nya, dan masukkan ftp:// ip address, setelah beberapa saat kita akan diminta untuk login dengan memasukkan username dan password

![https://1.bp.blogspot.com/-QHPKvf7cLXw/YBpOkqRZDiI/AAAAAAAAAe8/v5HhF0HAjnwDz66UDIAi1yUgPkli1eGfwCLcBGAsYHQ/s888/Screenshot_16.png](https://1.bp.blogspot.com/-QHPKvf7cLXw/YBpOkqRZDiI/AAAAAAAAAe8/v5HhF0HAjnwDz66UDIAi1yUgPkli1eGfwCLcBGAsYHQ/s888/Screenshot_16.png)

16. Terakhir kita akan coba klik file nya, maka akan kedownload otomatis

![https://1.bp.blogspot.com/-Qzuel57Cv7Y/YBpOUpCi13I/AAAAAAAAAeM/643zZ1N50xc3ppbMogJOl0zRKgVeMrGxwCLcBGAsYHQ/s494/Screenshot_17.png](https://1.bp.blogspot.com/-Qzuel57Cv7Y/YBpOUpCi13I/AAAAAAAAAeM/643zZ1N50xc3ppbMogJOl0zRKgVeMrGxwCLcBGAsYHQ/s494/Screenshot_17.png)

![https://1.bp.blogspot.com/-RiK9UBiCy9I/YBpOVMafmSI/AAAAAAAAAeU/3JrVKnYf6-wNIltpCCfg-BskGsO6NFZ5QCLcBGAsYHQ/s1326/Screenshot_18.png](https://1.bp.blogspot.com/-RiK9UBiCy9I/YBpOVMafmSI/AAAAAAAAAeU/3JrVKnYf6-wNIltpCCfg-BskGsO6NFZ5QCLcBGAsYHQ/s1326/Screenshot_18.png)