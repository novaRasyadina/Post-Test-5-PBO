# Post-Test-5-PBO

# **Manajemen Pre-Order Kain Songket**

Program ini dibuat dengan aplikasi Java untuk mengelola data pre-order kain songket dengan menerapkan konsep OOP. Struktur program dibagi menjadi beberapa package, yaitu model untuk menyimpan struktur data, service untuk logika CRUD, dan main untuk menu interaksi pengguna. Pada bagian model diterapkan inheritance, di mana terdapat superclass PreOrder yang menyimpan atribut umum seperti id, namaPelanggan, alamat, dan jumlah, serta dua subclass yaitu PreOrderSongket yang menambahkan atribut motif dan PreOrderEksklusif yang menambahkan atribut bahan. Fitur yang tersedia dalam program ini meliputi menambah pesanan, melihat daftar pesanan, memperbarui data, menghapus data, serta melakukan pencarian berdasarkan nama pelanggan. Semua data pesanan dikelola menggunakan ArrayList dan input pengguna divalidasi agar lebih aman. Program berjalan secara berulang menampilkan menu utama dan hanya akan berhenti jika pengguna memilih menu keluar.


# Penjelasan Package & Program (Untuk update post-test 5 PBO terdapat di penjelasan bagian bawah) #


<img width="406" height="284" alt="{8DC14FFD-3384-4DF1-8F63-399A05C4614F}" src="https://github.com/user-attachments/assets/70410aab-5cdc-43fa-9772-4bfd16efa76b" />


* Package Model 
Package ini berisi class-class yang mendefinisikan struktur data pesanan. Di dalamnya ada PreOrder.java yang menjadi superclass. Kelas ini menyimpan data umum seperti id, namaPelanggan, alamat, dan jumlah. Selain itu ada dua subclass. Pertama, PreOrderSongket.java yang merupakan subclass dari PreOrder. Kelas ini menambahkan atribut motif untuk membedakan pesanan kain songket. Kedua, PreOrderEksklusif.java juga merupakan subclass dari PreOrder. Kelas ini menambahkan atribut bahan yang khusus untuk kain eksklusif. Jadi, PreOrder adalah superclass, sedangkan PreOrderSongket dan PreOrderEksklusif adalah subclass-nya.

* Package Service 
package Service yang berisi Class PreOrderService.java. class ini bertugas sebagai pengelola semua data. Fungsinya antara lain menambah pesanan baru, menampilkan semua daftar pesanan, memperbarui pesanan, menghapus, serta mencari berdasarkan nama pelanggan. Service ini bekerja dengan cara menyimpan semua data di sebuah ArrayList yang isinya bisa berupa objek dari superclass PreOrder maupun subclass PreOrderSongket dan PreOrderEksklusif.

* Package Main 
Package ini isinya hanya satu file yaitu MainApp.java. File ini berisi method main yang menjadi titik awal program berjalan. Di sinilah menu ditampilkan ke layar, lalu pengguna bisa memilih aksi seperti tambah pesanan, tampilkan semua, update, hapus, atau cari data. Semua aksi itu tidak ditulis di sini, tapi dipanggil dari kelas layanan yang ada di package Service.

**# Update #**

terdat update dengan di tambahkan nya class abstract dan interface.

<img width="747" height="445" alt="{88D1C826-19C8-4633-9E0A-7A4531A47D19}" src="https://github.com/user-attachments/assets/8b25e3fd-1c32-453f-a784-6ede31af861e" />

class abstract ini berada di package model yang di mana abstract class BasePreOrder yang mendefinisikan aturan umum hitungTotal(double harga). Setiap subclass seperti PreOrderSongket dan PreOrderEksklusif wajib meng override method ini sesuai kebutuhan. Fungsinya untuk abstraction, agar detail perhitungan disembunyikan dan setiap jenis pre-order bisa memiliki logika harga masing-masing.


<img width="588" height="233" alt="{712ACB26-D832-4736-BDFB-7B0A4675B0C5}" src="https://github.com/user-attachments/assets/c9ea17dd-4852-44e2-881f-2af7a16178e6" />

selanjutnya adalah penaambahan kelas interface Pembayaran dengan method prosesPembayaran().
Semua kelas pre-order mengimplementasikan interface ini sehingga dipastikan bahwa setiap pesanan memiliki proses pembayaran yang konsisten.

<img width="761" height="116" alt="{1F4986DC-E406-4A8F-9FE4-53C511627B0F}" src="https://github.com/user-attachments/assets/28dbf7c9-b3d5-4733-ad90-b4efa0b81d98" />

gambar di atas merupakan override di kelas turunan PreOrderEksklusif dari abstract

<img width="737" height="107" alt="{0125A985-CA26-4611-B398-DD24CCF70593}" src="https://github.com/user-attachments/assets/72929c30-f6db-4f22-9c54-b1aa87ebb1fb" />

override dari class turunan PreOrderSongket.

**# Package Model (Superclass PreOrder) #**

<img width="361" height="29" alt="{99114B0C-1C85-4ED2-A804-45521843EB24}" src="https://github.com/user-attachments/assets/5f8cd0ed-1ba0-489e-9ec5-a065053453ee" />

Deklarasi kelas PreOrder yang berfungsi sebagai superclass untuk semua jenis pre-order.

<img width="556" height="22" alt="{9F19EA72-2269-403B-BA9B-7219D8ECF71B}" src="https://github.com/user-attachments/assets/a8b5e8d6-34c3-430c-8838-815cc35220ab" />

Variabel counter digunakan untuk membuat ID unik setiap kali objek baru dibuat. Nilainya bertambah otomatis.

<img width="448" height="98" alt="{FF92109B-7486-4035-9FFE-8AB7CEEF6733}" src="https://github.com/user-attachments/assets/e6bc09bc-d31e-433d-b0f8-aab412342e10" />

Atribut yang menyimpan informasi pesanan. Modifier private digunakan agar hanya bisa diakses lewat getter dan setter. Ini adalah penerapan encapsulation.

<img width="732" height="135" alt="{B8F594D6-25AF-4494-88AB-79478BB89DCA}" src="https://github.com/user-attachments/assets/ebc1f9d4-e233-4f5b-a7d8-8dd279355905" />

Constructor yang dijalankan setiap kali objek dibuat. ID otomatis bertambah, sedangkan nama pelanggan, alamat, dan jumlah diisi dari input pengguna

<img width="399" height="68" alt="{AAE5D259-B1DA-43CE-A978-57CD1D7F7218}" src="https://github.com/user-attachments/assets/fcb0fa5c-91e9-420c-aba7-c78c5bff3bdf" />

Getter untuk mengambil nilai ID. Tidak ada setter agar ID tetap konsisten.

<img width="603" height="166" alt="{972A5AA4-CF0C-45D1-8FB8-1B70B05CE3CA}" src="https://github.com/user-attachments/assets/6cba147f-0d5a-4d97-995c-3f5dd1ab4d99" />

Getter dan setter untuk namaPelanggan, digunakan untuk membaca dan mengubah nama.

<img width="611" height="164" alt="{009B03D2-695F-4140-BAF9-F0AFD154CF5E}" src="https://github.com/user-attachments/assets/f3982f58-e0d8-44f5-ae91-0cb025b8d4c3" />

Getter dan setter untuk alamat, sama seperti nama pelanggan.

<img width="562" height="153" alt="{570B50A5-EBDE-4BF3-BDAF-4AC3BFD7156D}" src="https://github.com/user-attachments/assets/0dd4f967-27c0-4cec-a40a-c75619d8f25f" />

Getter dan setter untuk jumlah, mengatur jumlah kain yang dipesan.

<img width="505" height="187" alt="{99646258-CDCF-49F0-990A-ACE022204CD7}" src="https://github.com/user-attachments/assets/451ad6b5-2824-4587-bbba-86819d8655ec" />

Method toString() dioverride agar saat objek dipanggil, langsung menampilkan informasi pesanan dalam format yang mudah dibaca.

**# update package model superclass (PreOrder) #**


pada package model terdapat penambahan implementasi dari class abstract yaitu BasePreOrder yang diguunakan karena class induk hanya mendefinisikan kontrak perhitungan tanpa detail, sementara class PreOrder memberikan implementasi konkret dengan mengalikan harga kain dengan jumlah pesanan.

<img width="806" height="180" alt="{CF91CED2-D4F4-43AA-8ABB-8B26CB8AFDEB}" src="https://github.com/user-attachments/assets/c3d13ef0-67c2-4978-9b4d-99f8eb8def19" />
<img width="1159" height="169" alt="{E26A1E88-0491-452E-899B-7C4BB9D26CD7}" src="https://github.com/user-attachments/assets/ca2f6280-3d9f-4515-9477-8c84bb283619" />

Implenetasi interface pembayaran, method prosesPembayaran() memperlihatkan bagaimana sebuah class memenuhi kontrak interface, yaitu memberikan perilaku nyata berupa pesan bahwa pembayaran sedang diproses atas nama pelanggan tertentu.


**# Package Model (Subclass PreOrderSongket) #**

subclass ini juga berada di dalam package model yang dinamai PreOrderSongket

<img width="527" height="32" alt="{92458E66-5383-415E-8FCF-667BD190F40F}" src="https://github.com/user-attachments/assets/ef073451-cf38-4604-b480-bc2509d465e7" />

Deklarasi kelas PreOrderSongket yang mewarisi semua atribut dan method dari PreOrder.

<img width="336" height="20" alt="{15DC6237-35EB-4454-8FB1-62E1872EEADF}" src="https://github.com/user-attachments/assets/ccb7b044-7505-470f-9ad6-43a05d572aa3" />

Menambah atribut khusus untuk menyimpan motif kain songket.

<img width="948" height="88" alt="{A18037EF-A7D1-41E6-A33C-1C2645C4F6DB}" src="https://github.com/user-attachments/assets/14a25662-0a7d-411a-ab8c-90342d0c062d" />

Constructor subclass. Bagian super(...) memanggil constructor superclass agar atribut dasar tetap terisi, lalu atribut motif diisi sesuai input.

<img width="491" height="162" alt="{58238F44-470A-4C8A-8E61-F575D70743A8}" src="https://github.com/user-attachments/assets/82824fdb-fc59-41ae-9cf9-97553fc7a8f8" />

Getter dan setter untuk motif kain.

<img width="777" height="128" alt="{69FBD0A3-72DD-42F3-BD4C-793A8C603CE4}" src="https://github.com/user-attachments/assets/4914b81f-9c20-4d1d-88ea-43ad2064a6ba" />

Method toString() dioverride agar selain data dasar, juga menampilkan jenis kain songket dan motif. Override adalah proses ketika subclass (kelas turunan) menuliskan ulang method yang sudah ada di superclass (kelas induk) dengan tujuan menyesuaikan perilakunya. Jadi method dengan nama yang sama, parameter yang sama, tapi isinya berbeda antara superclass dan subclass.
Override dipakai agar objek dari subclass bisa memberikan hasil yang lebih spesifik sesuai kebutuhannya, tanpa mengubah kode superclass.


**# Package Model (Subclass PreOrderEkslusif) #**

subclass ini masih berada dalam package yang sama dengan subclasss sebelumnya yaitu dalam package model.

<img width="539" height="21" alt="{F0673702-AD98-421B-BD5A-49833B05E534}" src="https://github.com/user-attachments/assets/51d7e86b-dba4-4992-9bcc-4d41c106fd4a" />

Deklarasi subclass lain yaitu PreOrderEksklusif yang juga mewarisi superclass PreOrder.

<img width="298" height="22" alt="{6595D6BB-80D1-42A1-B900-2A275133DD9B}" src="https://github.com/user-attachments/assets/b9efff26-9b3f-4f15-93c5-60650c4d5c81" />

Menambah atribut baru bahan, hanya dimiliki kain eksklusif.

<img width="948" height="105" alt="{13358696-6B21-4C4E-9C49-FBF3EB738671}" src="https://github.com/user-attachments/assets/2d919a14-ca17-4ba1-b33b-13bbe471acc8" />

Constructor subclass, tetap memanggil constructor superclass lalu menambahkan inisialisasi atribut bahan.

<img width="556" height="160" alt="{20345EB7-CF5E-4CA6-94D7-F64163E57B01}" src="https://github.com/user-attachments/assets/0ab04771-7cb4-4cb1-aa79-50b0cf5a81b9" />

Getter dan setter untuk atribut bahan.

<img width="788" height="114" alt="{2E9183BF-36D1-4937-80A8-467B1999FBE7}" src="https://github.com/user-attachments/assets/571f8f12-93c6-47f4-9f74-c15f73c9c57d" />

Method toString() dioverride agar menampilkan data lengkap termasuk bahan.

**# Package Service (PreOrderService) #**

<img width="579" height="127" alt="{DF44A59F-091A-462D-9693-A1FB3A8C14D2}" src="https://github.com/user-attachments/assets/b7ed6900-8a1d-4a8c-b86e-df517b812e51" />

Mengimpor library Java yang dibutuhkan serta kelas dari package Model.

<img width="366" height="18" alt="{D04F9D1A-D0DA-4ED5-B7E3-A4E0FE1A91C6}" src="https://github.com/user-attachments/assets/346eadbf-7cf2-42f2-8034-7f42ef8774c2" />

Deklarasi kelas PreOrderService yang berisi semua logika CRUD.

<img width="722" height="45" alt="{E000040F-8B40-439D-8016-DA09758E6CA1}" src="https://github.com/user-attachments/assets/338a6eea-2c38-4876-a9d8-579e6bc945a7" />

ArrayList digunakan untuk menyimpan semua data pre-order dan Scanner digunakan untuk membaca input pengguna.

<img width="804" height="623" alt="{AC27DE49-999D-45D6-9568-FE4ECB8BDCCA}" src="https://github.com/user-attachments/assets/be7e99be-4420-43d1-bed1-9902bf64da0b" />
<img width="676" height="492" alt="{B4E64768-6B47-4543-98E6-F2F90D03C51D}" src="https://github.com/user-attachments/assets/376dd673-a652-44ec-b5a5-949138396938" />

Method ini menambah pesanan baru. Program meminta nama pelanggan, alamat, jumlah kain, lalu pilihan jenis kain. Jika memilih songket, diminta motif. Jika eksklusif, diminta bahan. Objek baru dibuat sesuai subclass lalu disimpan di listPreOrder.

<img width="657" height="246" alt="{22789A4D-406C-4758-83C8-DB519060132D}" src="https://github.com/user-attachments/assets/f8100702-c967-4c98-b9f9-486cffff2318" />

Method ini menampilkan semua data pesanan. Jika list kosong, ditampilkan pesan belum ada data.

<img width="879" height="650" alt="{9547A428-BEDC-4F47-87C6-60925FD00BCD}" src="https://github.com/user-attachments/assets/1a961451-42f6-4051-8785-5c6c3d553a76" />

Method ini memperbarui data berdasarkan ID. Jika ID ada, pengguna bisa mengubah nama, alamat, atau jumlah. Jika jumlah tidak valid, data lama tetap dipakai.

<img width="830" height="306" alt="{69C86FFA-C561-4180-866D-75284C9EBC00}" src="https://github.com/user-attachments/assets/6104ce3d-7946-48db-b850-b32bf4eeafb0" />

Method ini menghapus pesanan berdasarkan ID. Jika ID tidak ditemukan, program memberi pesan error.

<img width="761" height="345" alt="{576F547D-BAE6-4C81-9D41-6FF17E96294F}" src="https://github.com/user-attachments/assets/bfe41160-4e70-4fe3-b1fa-a076e1f24b38" />

Method ini mencari data berdasarkan nama pelanggan. Jika ada yang cocok, data ditampilkan. Jika tidak, muncul pesan tidak ada data.

<img width="612" height="217" alt="{FC8AC509-C87D-40CA-B026-39635D5AA078}" src="https://github.com/user-attachments/assets/6614a7e6-894c-4f27-b98a-d7ca36d28740" />

Method bantu untuk mencari objek pre order berdasarkan ID pelanggan.

**# Package Main (MainApp) #**

<img width="512" height="49" alt="{CFC4B210-AD55-42A2-9823-800889DC5F0A}" src="https://github.com/user-attachments/assets/079c3abd-34a5-4669-af60-920b248d8956" />

Deklarasi Class MainApp dan method main sebagai titik masuk program.

<img width="574" height="42" alt="{9AFBDF8F-67E9-4363-8EE0-7536887202A3}" src="https://github.com/user-attachments/assets/e7ae1b11-e2ac-4170-aaa6-88b9480911d8" />

Scanner dipakai untuk membaca input, sedangkan PreOrderService dipakai sebagai pengelola semua data.

<img width="682" height="246" alt="{1C3EA20F-CE9E-40A8-8E50-983EC1CAEB51}" src="https://github.com/user-attachments/assets/d46e11bd-c308-45dd-8e57-01988c606210" />

Menu utama yang ditampilkan terus meneerus dengan loop do while.

<img width="658" height="147" alt="{E826E6FC-45C1-4DA6-942A-8B0BC8545099}" src="https://github.com/user-attachments/assets/d592cd56-183b-4e36-9719-fb1cc30cc1ef" />

Validasi input agar hanya angka saja yang diterima, dan jika tidak valid atau menginpuy huruf dan karakter maka akan diset ke 1.

<img width="911" height="215" alt="{9E553978-AFE1-46B2-9DD9-F44CE2271418}" src="https://github.com/user-attachments/assets/6564ee82-1eb5-4c24-8366-bd8fd3a781b7" />

Switch case menjalankan method sesuai menu yang dipilih.

<img width="452" height="115" alt="{600DDE6D-CAE0-4D6F-BD02-2B45791AA3B2}" src="https://github.com/user-attachments/assets/341fc0bc-bd44-4c27-81d8-769892e1630d" />

looping atau perulangan akan berhenti apabila pengguna memilih angka 6, dan Scanner.close di sini ditutup settelah program selesai berjalan.

**# Output dan update output #**

<img width="714" height="391" alt="{2AA0CA9C-3222-4B1D-92DF-FB7576057391}" src="https://github.com/user-attachments/assets/d7186009-b6af-4b79-a074-2216236ea480" />

Pengguna diminta untuk mengimput atau memilih angka yang ingin di tuju, di sini dipilih angka 1 untuk menambahkan pesanan dan detail nya. terdapat dua pilihan yaitu 1. dengan pilhan Songket dan 2. untuk pilohan Eksklusif. di sini dipilih songket atau angka 1.

<img width="706" height="391" alt="{E1F8EC37-637B-402B-8349-C25185AAC169}" src="https://github.com/user-attachments/assets/4f3635f7-76ae-4958-8efa-6f20bda20b35" />

kemudian menginput kembali angka satu untuk memilih menu eksklusif, di mana pada menu ini terdapat menu bahan eksklusif yaitu dapat memilih atau request jenis bahan sesuai keinginan pelanggan.

<img width="1227" height="287" alt="{BC04B3B6-F752-48BD-B3C9-8E8D79229948}" src="https://github.com/user-attachments/assets/f37b2dce-fb18-4943-a993-1cd2eb1fefec" />

menu nomor dua digunakan unutk menampilkan informasi dan detail pemesanan.

<img width="875" height="301" alt="{C6B88136-4D60-4A82-B88C-0025132A1F88}" src="https://github.com/user-attachments/assets/03570a41-dc17-4be7-9429-06e882745722" />

menu nomor tiga digunakan untuk mengupdate pesanan, dapat dilihat pada gambar di atas bahwa ketika kembali mengimoutkan angka dua maka detail pesanan telah berhasil di update.

<img width="948" height="235" alt="{B5CD8CB6-8023-4FAB-8A9B-D12455706FFB}" src="https://github.com/user-attachments/assets/8d0383fd-1d4a-4e32-a669-3dc8eb1b7d05" />

menu nomor empat digunakan untuk menghapus pesanan.

<img width="1241" height="261" alt="{2712460B-6762-4D62-A7E4-B81FCB9A8245}" src="https://github.com/user-attachments/assets/c7187d1d-ab07-4460-8a70-2c9c38a62537" />

Pesanan berhasil dihapus.

<img width="1252" height="240" alt="{0758610B-E361-4DA1-BE35-13F0C453842A}" src="https://github.com/user-attachments/assets/fcb71ba9-2709-4b25-8919-335cc5281cd2" />

menu nomor lima dapat digunakan apabila pelanggan ingin mencari pesaanan berdasarkan ID.

<img width="1001" height="210" alt="{5F8F009D-2BD8-451E-B072-97111A6A1460}" src="https://github.com/user-attachments/assets/82782a45-41f3-4e7a-b81b-51c3a3856a08" />

apabila ingin keluar dari program atau aplikasi pemesanan, pengguna dapat memilih menu nomor enam.

* Update

 <img width="793" height="446" alt="{2FD2BC06-1DF2-44DF-8581-4E617586B374}" src="https://github.com/user-attachments/assets/8874ffce-d5aa-4136-b713-91b05aeb8c9e" />

apabila di pilih menu nomor satu maka akan menampilkan tampilan seperti output sebelumnya, tetapi terdapat perubahan dalam output pesan yaitu perhitungan harga yang yang dilakukan berdasarkan immplementasi abstract dan interface yang sudah di tambahkan sebelumnya di class model di mana pada setiap subclass dapat mengeksekusi logika berpikir nya sendiri dan menghasilkan ouput yaitu total harga pesanan dan pesan "pembayaran untuk pesanan Novaaw sedang diproses". begitupun apabila memilih menu dua yaitu eksklusif seperti pada gambar di bawah ini.

<img width="756" height="435" alt="{A95E201C-6809-48CD-B84E-A20F79C00E8A}" src="https://github.com/user-attachments/assets/91dc26db-1e8a-4383-a765-1e1427c1caa1" />

# UPDATE DAN MODIFIKASI PROGRAM DENGAN JDBC DAN ORM #

# Package dan Class Tambahan #

<img width="482" height="108" alt="{DA860C0C-06C6-4095-9736-7823780A3330}" src="https://github.com/user-attachments/assets/c3c1f061-377e-4135-8b2a-4ebd5f4f3ce3" />

sebelumnya apabila ingin menyambungkan atau membuat koneksi antara java dengan database SQL maka perlu menambahkan Library SQL dan JAR ke dalam project dengan add Dependencies. 

<img width="742" height="683" alt="{2B0BEF5D-0E95-4978-B33F-20CACDAB00D9}" src="https://github.com/user-attachments/assets/1f82c0cb-e29b-4f8c-9b3d-9557aa0b97f4" />

kemudian pilih connector yang sesuai dengan versinya, di sini menggunakan versi 9.4.0

<img width="489" height="520" alt="{09D37BC5-24B7-489A-9FBA-BADB985153BE}" src="https://github.com/user-attachments/assets/8af1cac1-ba41-4a64-a313-6b04c112ab01" />


Terdapat package dan class tambahan pada program ini yaitu package Util dengan class DBConnection untuk menghubungkan mysql php my admin dengan java netbeans, pada package service yaitu class database viewer untuk melihat data yang berhasil di tambahkan ke database dengan query SELECT, dan terakhir pada Package main terdapat tambahan class TestKoneksi untuk mengetes saambungan java netbeans ke database.

<img width="1903" height="697" alt="{AAB77421-05E5-49EA-9219-028FB66C63B4}" src="https://github.com/user-attachments/assets/90ec759e-6e02-4cbc-becc-05ddf0e8701d" />

gambar di atas adalah hasil dari pembuatan tabel pada database db_preorder_kain dengan nama tabel preorder_songket dengan fitur tambahkan tabel dan jumlah kolom di database.

<img width="1422" height="893" alt="{1127CC52-9C3F-4610-BA74-F5B4D100E5CE}" src="https://github.com/user-attachments/assets/0a2260e4-9bcc-48b6-99e4-4077576165e2" />

selanjutnya pada gambar di atas adalah penambahan data awal pada menu insert

<img width="1671" height="556" alt="{4EF9A3AA-D61F-48E4-AA72-A97427092350}" src="https://github.com/user-attachments/assets/c811ab86-093f-4d7c-8dbb-d1e3e5240f08" />

hasilnya seperti gambar di atas.

<img width="991" height="598" alt="{D7F369AF-8800-4BBE-A7AA-B2202ACDE4FB}" src="https://github.com/user-attachments/assets/660b6c07-e110-48f4-8b5a-c6ac0dd219c5" />

di class ini adalah titik pusat unutk semua koneksi ke database mysql. ada URL yang menentukan alamat database yang akan dihubungkan, port default mysql, dan nama database. user dan password digunakan unutk autentikasi ke server mysql. dengan memanggil DriverManager.getConnection, java akan mencoba membuka koneksi ke database mennggunakan pernyataan yang diberikan. jika koneksi berhasil, objek Connection dibuat dan dicetak bahwa koneksi berhasil. Jika gagal, exception tertangkap dan ditampilkan, sehingga programmer bisa mengetahui kesalahan, misalnya server mysql tidak running atau pernyataan tugasnya salah. Objek Connection dikembalikan agar kelas lain bisa menggunakannya. Penutupan koneksi tidak dilakukan di sini, karena diatur oleh pemanggil, biasanya melalui try-with-resources untuk memastikan koneksi tertutup otomatis setelah selesai digunakan.

<img width="755" height="436" alt="{A61A65E4-0D6C-4369-A05A-E18F4A5813B0}" src="https://github.com/user-attachments/assets/4a054dc7-0b36-493c-a1e0-d32748e8943b" />

class ini dibuat untuk mengecek apakah koneksi ke database berhasil atau tidak. program memanggil getConnection() dari DBConnection, dan kemudian memeriksa apakah objek Connection yang dikembalikan tidak null. jika objek Connection tidak null, berarti database dapta diakses dan program siap menjalankan operasi SQL lainnya. jika null, berarti ada masalah pada koneksi, dan user akan diberitahu. 

#** Pada Package Service bagian PreOrderService ini adalah terjadinya penerapan Object Relational Mapping(ORM)**#

<img width="1387" height="739" alt="{8E00CB6C-C48A-4D88-8342-EF373F5818BD}" src="https://github.com/user-attachments/assets/28a5b0eb-3de9-48ad-8645-81da0258e8bf" />

di sini program meminta input dari user unutk semua field preorder seperti nama pelanggan, alamat, jenis kain, jumlah dan total harga. kemudian dibuat query SQL unutk insert data ke tabel preorder_songket dengan menggunakan PreparedStatement. PreparedStatement digunakan agar query lebih aman dari SQL Injection, dengan tanda ? sebagai placeholder parameter yang nantinya diisi menggunakan stmt.setString, stmt.setInt, atau stmt.setDouble sesuai tipe data masing-masing. executeUpdate() mengeksekusi query dan menambahkan data ke database. Karena menggunakan try-with-resources, objek Connection dan PreparedStatement otomatis ditutup setelah selesai, sehingga tidak ada memory leak atau koneksi yang bocor. Jika terjadi kesalahan, SQLException ditangkap dan dicetak untuk mengetahui masalahnya.

<img width="805" height="723" alt="{0696AAB8-8533-4843-9442-B371819909E9}" src="https://github.com/user-attachments/assets/1dff2c37-4191-4711-8f17-ff5fa8dc46aa" />

pada bagian tampilkan data seperti gambar di atas, program mengeksekusi dengan query SELECT untuk menampilkan semua data preoreder. statement digunakan karena query tidak memiliki parameter. ResultSet menampung hasil query dan dibaca baris per baris dengan rs.next(). Setiap baris kemudian dipetakan ke objek PreOrderSongket, yang merupakan representasi Java dari tabel database. Mapping ini adalah proses Object Relational Mapping (ORM), karena setiap baris database diubah menjadi objek Java sehingga mudah digunakan dalam aplikasi. Hasilnya ditambahkan ke list, dan kemudian ditampilkan di console. Dengan try with resources, Connection, Statement, dan ResultSet akan otomatis tertutup setelah selesai digunakan.

<img width="973" height="522" alt="{1DE28E9F-A57A-49FA-8041-648B6D52F6AC}" src="https://github.com/user-attachments/assets/c37a3075-f3bd-4ae5-9867-d9a4cbd5e267" />

pada gambar di atas adalah metode yang meminta user memasukan id data yang ingin diupdate beserta nama dan alamat baru. query UPDATE dibuat menggunakan PrparedStatement agar aman. penempatan tanda tanya diisi sesuai input userr. executeUpdate() mengeksekusi update dan mengembalikan jumlah baris yang berhasil diubah. Jika id ditemukan, output menampilkan bahwa data berhasil diupdate. Connection dan PreparedStatement ditutup otomatis karena menggunakan try with resources.

<img width="971" height="392" alt="{D33D2E3A-911A-44B9-9EA0-331FA4D6F9BE}" src="https://github.com/user-attachments/assets/8af4366f-e4b1-4b96-91da-be95c7ac34d7" />

di sini user memasukan id data yang ingin dihapus. PreparedStatement digunakan untuk meastikan query aman. executeUpdate() dijalankan dan mengembalikan jumlah baris yang dihapus. Jika ada baris yang terhapus, output memberitahu user bahwa penghapusan berhasil. Semua resource ditutup otomatis setelah blok try selesai.

<img width="1038" height="506" alt="{4A96A260-611D-4375-8F49-9D8110705BF7}" src="https://github.com/user-attachments/assets/3cdd1e87-8951-4747-aa4d-608f18b7acec" />

ResultSet digunakan untuk membaca hasil query. Setiap baris dicetak di console dengan format rapi menggunakan printf. Connection, Statement, dan ResultSet otomatis ditutup karena try with resources.

<img width="991" height="725" alt="{A5A3CD02-A39E-4BC9-B098-21494528BAD8}" src="https://github.com/user-attachments/assets/14c938a8-a1ca-4442-8e03-13e221e43ff1" />

pada package service ada class yang bernama DatbaseViewer yang pada class ini hanya menampilkan data dari tabel preorder. statement digunakan karena query tidak ada parameter. ResultSet menampung hasil query dan dibaca baris per baris. setiap kolom dicetak di console. Connectioon dan statement ditutup otomatis karna menggunakan Try With Resources, sehingga tidak ada koneksi yang bocor.

<img width="944" height="723" alt="{8D127F17-A700-4F75-A411-97BE1C58DE2F}" src="https://github.com/user-attachments/assets/348803ef-9572-432c-b581-1f0fde27ce45" />

pada class MainApp ini guanya untuk menampilkan menu interaktif menggunakan console. User bisa memilih opsi CRUD atau melihat data. Setiap pilihan memanggil method yang sesuai di PreOrderService. Scanner membaca input dari user. Loop while berjalan terus-menerus sampai user memilih keluar. Dengan cara ini tampilan dan input dipisahkan dari logika (CRUD), membuat kode lebih rapi dan mudah di pelihara programnya.

# Output 

<img width="561" height="393" alt="{F4138443-0278-4009-A96F-A2E0985782CD}" src="https://github.com/user-attachments/assets/3d2c64b8-58c2-4212-8079-d466892db7c7" />

Pengguna diminta unutk memasukan menu yang di inginkan, apabila memilih menu satu yaitu tambah pre order dan semua input yang di minta maka akan terdapat pesan "koneksi ke database berhasil" "data berhasil ditambahkan", artinya data berhasil masuk ke dalam database di sql nya. berikut merupakan hasil data yang di input pada java dan masuk ke dalam databse yang berarti java dengan databse saling teknokesi.

<img width="1129" height="238" alt="{86481CFC-E480-4211-8776-440ABC882E1C}" src="https://github.com/user-attachments/assets/b3080db2-9d74-4e4e-afe2-886927e7a0dc" />

dapat dilihat pada gambar di atas yang menunjukan bahwa data yang di input di java telah masuk ke dalam database yaitu pelanggan atas nama Ponyo.

<img width="1234" height="290" alt="{E7DC3548-A39E-4A59-9177-2357CA8ADC48}" src="https://github.com/user-attachments/assets/4cef88a9-7bee-4889-b665-303577733f58" />

untuk menu nomor dua adalah menampilkan semua data yang ada dari database yang sebelumnya sudah ditambahkan seperti gambar di atas.

<img width="705" height="310" alt="{8CD48F43-191A-433E-8F46-484132226261}" src="https://github.com/user-attachments/assets/b33d2fa2-043a-4447-b76a-266b79aad41d" />

selanjutnya adalah menu nomor tiga yang digunakan apabila ingin melakukan update terhadap preorder yang sudah ditambahkan seperti halnya yang dilakukan pada gambar di atas yaitu mengubah nama pelanggan Ponyo menjadi Ponyo Lucu, setelah nya akan muncul pesan "data berhasil diupdate". pada database juga akan terupdate yang dapat dilihat pada gambar di bawah ini:

<img width="1054" height="158" alt="{AEAB1F48-214E-4CC5-A1F4-246975B71D16}" src="https://github.com/user-attachments/assets/fe1c0270-fb3c-4cc9-92b1-9e23d39234a1" />

data berhasil terupdate di database.

<img width="805" height="262" alt="{B3A5B3CF-CEC5-4049-B56A-31D0B23352C9}" src="https://github.com/user-attachments/assets/6b594cff-a74b-4490-80ed-a69ef1133f7a" />

dapat dilihat bahwa pada gambar sebelumnya, terdapat tida baris data pada tabel preorder_songket, tetapi pada terminal di pilih menu nomor empat yang digunakan unutk menghapus data preorder. terdapat pesan "data berhasil dihapus", hasil nya pada database adalah seperti gambar di bawah berikut:

<img width="1159" height="198" alt="{D95D497C-5959-4798-BBB7-B7F572437F1A}" src="https://github.com/user-attachments/assets/8eb16301-9306-4ee1-af45-4549d363b9b4" />

pada gambar di atas, data preorder dengan pelanggan atas nama Nova Chan sudah tidak ada lagi atau berhasil dihapus dari databse melalui java.

<img width="863" height="293" alt="{CE4DCFCC-D254-434F-BF51-04746C9E2C9B}" src="https://github.com/user-attachments/assets/3e9fa101-2a43-4715-8ecb-cf117bdbac57" />

menu nomor lima digunakan unutk meelihat data preorder dengan Statement Viewer yang sebelumnya sudah ditambahkan method tersebut di program PreOrderSongket.

<img width="910" height="265" alt="{38077DD7-56F4-4FC1-8464-78FED7A4F9C0}" src="https://github.com/user-attachments/assets/6767e691-d26e-426e-9dbd-c2429009794f" />

Menu nomor enam digunakan unutk keluar dari program dan keluar dari perulangan.
