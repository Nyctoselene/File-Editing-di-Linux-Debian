# File Editing di Linux Debian

Sebelumnya, kamu telah mengetahui cara mengelola file sebagai objek, tapi belum mengetahui cara mengeditnya dan menambah konten ke dalamnya

`nano` merupakan salah satu Text editor umum pada Linux dan cocok untuk pemula. program ini beroperasi dengan cara yang agak serupa dengan program `less` yang dibicarakan sebelumnya, program ini memenuhi seluruh terminal dalam waktu penggunaannya

`nano` editor dapat membuka file yang sudah ada ataupun membuat file baru. Jika ingin membuat file baru, kamu bisa memberikan nama saat menjaankan `nano` editor, atau setelah menyimpan file.

Kamu bisa membuka `file1` untuk diedit dengan mengetik:

```
$ cd
$ nano file1
```
program `nano` akan membuka file (yang di mana saat ini blank). Akan muncul tampilan seperti ini:

```
  GNU nano 4.8                       file1                                         








                                  [ New File ]
^G Get Help   ^O WriteOut   ^R Read File  ^Y Prev Page  ^K Cut Text   ^C Cur Pos
^X Exit       ^J Justify    ^W Where Is   ^V Next Page  ^U UnCut Text ^T To Spell
```

Pada bagian atas, terdapat nama dari aplikasi dan nama dari file yang sedang diedit. Pada bagian tengah merupakan isi dari file, saat ini tidak ada isinya(blank). Pada bagian bawah, terdapat kombinasi key yang mengindikasikan beberapa kontrol untuk editor. karakter `^` berarti key `CTRL`. 

Untuk membuka bantuan pada editor, tekan `Ctrl+G`.

Setelah selesai mencari bantuan, tekan `Ctrl+X` untuk kembali ke file.

Sebagai contoh, kamu bisa ketik 2 kata ini:

```
Hai.

Saya bisa mengedit file.
```

Untuk menyimpan, tekan `Ctrl+O`.

```
File Name to Write: file1                                                            
^G Get Help          M-D DOS Format       M-A Append           M-B Backup File
^C Cancel            M-M Mac Format       M-P Prepend
```
Seperti yang bisa dilihat, opsi pada bagian bawah telah berubah. Ini adalah opsi konstektial, yang artinya opsi ini akan berubah tergantung apa yang akan dilakukan. Untuk mengonfirmasi menulis di file1, tekan `Enter` 

Setelah menyimpan, jika kamu melakukan perubahan dan mencoba untuk keluar dari program, akan muncul prompt. Tambahkan line, lalu coba untuk keluar dari `nano` dengan menekan `Ctrl+X`

Jika tidak tersimpan, kamu akan diminta untuk menyimpan perubahan yang telah dibuat:

```
Save modified buffer (ANSWERING "No" WILL DESTROY CHANGES) ?                         
 Y Yes
 N No           ^C Cancel
```

Tekan `Y` untuk menyimpan perubahan, `N` untuk membuang perubahan dan keluar, atau `Ctrl+C` untuk membatalkan keluar. Jika kamu pilih untuk menyimpan, kamu akan diberikan prompt yang sama seperti sebelumnya, mengonfirmasi nbahwa kamu ingin menyimpan perbuahan pada file yang sama. Tekan `Enter` untuk mentimpan file dan keluar dari editor.

Kamu bisa melihat isi dari file yang telah kamu buat dengan program `cat` untuk menampilkan isi, atau program `less` untuk membuka file untuk dilihat. Setelah melihat menggukanan `less`, tekan `q` untuk kembali ke terminal.

```
$ less File1
```
```
Output
Hai.

Saya bisa mengedit file.

line.
```

Editor lain yang mungkin ditemui dalam beberapa tuorial adalah `vim` atau `vi`. Ini adalah editor tingkat lanjut yang sangat powerful, tetapi dalam pembelajarannya dibutuhkan effort lebih.

Sekian yang dapat saya sampaikan, mohon maaf apabila ada salah kata atau kekurangan dalam penyampaian. Akhir kata, Wassalam
