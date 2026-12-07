# Redis Data Structure
[https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI](https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI)

---

# Pengenalan Redis Data Structure
## Redis Data Structure
Pada kelas Redis Dasar, kita sudah belajar tentang struktur data String
Sebenarnya, masih banyak struktur data yang bisa kita gunakan di Redis, dan di kelas ini kita akan bahas tuntas struktur data apa saja yang bisa kita gunakan
Tiap jenis Struktur Data memiliki kegunaan masing-masing, sehingga kita bisa gunakan pada kasus-kasus yang berbeda untuk tiap struktur data

## Struktur Data di Redis
| Struktur Data | Keterangan |
|---|---|
| Lists | Struktur data Linked List yang berisi data string |
| Sets | Koleksi data string yang tidak berurut |
| Hashes | Struktur data key-value |
| Sorted Sets | Struktur data seperti Sets, namun berurut |
| Stream | Struktur data seperti log yang selalu bertambah dibelakang |
| Geospatial | Struktur data koordinat |
| HyperLogLog | Struktur data untuk melakukan estimasi kardinalitas dari Set |


---

# Lists
## Lists
- Lists adalah struktur data berupa Linked List yang berisi data string
- Lists mirip seperti Array, dimana tiap data yang terdapat di Lists memiliki nomor index
- Lists biasa digunakan untuk membuat Queue (antrian) atau Stack (tumpukan)

## Diagram : Linked List

[https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI/edit?slide=id.g248b63ed91d_0_0#slide=id.g248b63ed91d_0_0](https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI/edit?slide=id.g248b63ed91d_0_0#slide=id.g248b63ed91d_0_0)



## Lists Commands

- Terdapat banyak sekali perintah-perintah yang bisa kita gunakan untuk struktur data List
- Kita bisa lihat semua perintahnya di halaman dokumentasi :
[https://redis.io/commands/?group=list](https://redis.io/commands/?group=list)


contoh :

```
<!-- lists as queue -->
127.0.0.1:6379> ping
PONG
127.0.0.1:6379> lpush queue "kk ungkung" <!-- masukin antrian ke kiri index 0 -->
(integer) 1
127.0.0.1:6379> lpush queue "kungfu fa fa" <!-- masukin antrian ke kiri geser kk ungkung -->
(integer) 2
127.0.0.1:6379> lpush queue "resbob" <!-- masukin antrian ke kiri geser kungfu fa fa -->
(integer) 3
127.0.0.1:6379> lrange queue 0 2 <!-- lihat semua data dari index 0-2 -->
1) "resbob"
2) "kungfu fa fa"
3) "kk ungkung"
127.0.0.1:6379> rpush queue "rio" <!-- nambahin data ke antrian index terbaru/ke-3 -->
(integer) 4
127.0.0.1:6379> lrange queue 0 10
1) "resbob"
2) "kungfu fa fa"
3) "kk ungkung"
4) "rio" <!-- rpop -->
127.0.0.1:6379> rpop queue 1 <!-- ambil & hapus data queue 1 aja dari kanan -->
1) "rio"
127.0.0.1:6379> rpop queue 1 <!-- ambil & hapus data queue 1 aja dari kanan -->
1) "kk ungkung"
127.0.0.1:6379> rpop queue 1 <!-- ambil & hapus data queue 1 aja dari kanan -->
1) "kungfu fa fa"
127.0.0.1:6379> rpop queue 1 <!-- ambil & hapus data queue 1 aja dari kanan -->
1) "resbob"
127.0.0.1:6379> lrange queue 0 10 <!-- lihat data queue index 0-10 -->
(empty array) <!-- kosong karna data sudah out pake rpop. konsep FIFO -->
127.0.0.1:6379> 
```

```
<!-- lists as stack -->
127.0.0.1:6379> lpush stack "bapak"
(integer) 1
127.0.0.1:6379> lpush stack "ketik"
(integer) 2
127.0.0.1:6379> lpush stack "di google"
(integer) 3
127.0.0.1:6379> lpush stack "resbob"
(integer) 4
127.0.0.1:6379> lrange stack 0-3
(error) ERR wrong number of arguments for 'lrange' command
127.0.0.1:6379> lrange stack 0 3
1) "resbob"
2) "di google"
3) "ketik"
4) "bapak"
127.0.0.1:6379> 
127.0.0.1:6379> lpop stack 1 <!-- ambil & hapus data index pertama/0 -->
1) "resbob"
127.0.0.1:6379> lpop stack 1 <!-- ambil & hapus data index pertama/0 -->
1) "di google
127.0.0.1:6379> lpop stack 1 <!-- ambil & hapus data index pertama/0 -->
1) "ketik"
127.0.0.1:6379> lpop stack 1 <!-- ambil & hapus data index pertama/0 -->
1) "bapak"
127.0.0.1:6379> lrange stack 0 3 
(empty array)
127.0.0.1:6379> 
<!--  -->
```

---

# Sets
## Sets
- Sets adalah struktur data mirip seperti Lists, namun yang membedakan adalah, pada Sets, isi data harus unik
- Jika kita memasukkan data yang sebelumnya sudah ada, maka otomatis data tersebut tidak akan diterima
- Data di Sets itu tidak berurutan sesuai waktu kita memasukkan data ke Sets, jadi kita tidak bisa menjamin urutan data di dalam Sets, hal ini dikarenakan data Sets akan 


## Sets Commands
- Terdapat banyak sekali perintah-perintah yang bisa kita gunakan untuk struktur data Sets
- Kita bisa lihat semua perintahnya di halaman dokumentasi :
[https://redis.io/commands/?group=set](https://redis.io/commands/?group=set)


contoh :

```
<!-- nambah data sets -->
127.0.0.1:6379> sadd race "res" "bob" "pitt" <!-- nambah data sets ke key race -->
(integer) 3
127.0.0.1:6379> sadd race "pitt" "res" "bob" <!-- di tolak karna data sets nya sudah ada di dalam race, harus unique -->
(integer) 0
127.0.0.1:6379> scard race <!-- melihat jumlah data sets di dalam race -->
(integer) 3
127.0.0.1:6379> smembers race <!-- melihat semua data sets di dalam race -->
1) "res"
2) "bob"
3) "pitt"
127.0.0.1:6379> 
```

```
<!-- cara menghapus data di sets -->
127.0.0.1:6379> srem race "bob" "rio" "achyar" <!-- ingin menghapus 3 data -->
(integer) 1 <!-- yang berhasil di hapus cuma 1(bob) sisanya tidak ada datanya di dalam key race -->
127.0.0.1:6379> smembers race <!-- hasil setelah hapus data -->
1) "res"
2) "pitt"
127.0.0.1:6379> 
```



## Membandingkan Set
- Karena Sets adalah struktur data yang berisi nilai-nilai yang unik, jadi terdapat operasi yang bisa kita gunakan untuk membandingkan antar Sets
- SDIFF digunakan untuk melihat perbedaan (different) dari Sets pertama dengan Sets lainnya
- SINTER digunakan untuk melihat kesamaan (intersect) dari beberapa Sets
- SUNION digunakan untuk melihat gabungan unik (union) dari beberapa Sets

contoh:

```
<!-- compare sets -->
127.0.0.1:6379> sadd race2 "bob" "sayidina" "ali" <!-- tambah data sets ke race2 -->
(integer) 3
127.0.0.1:6379> sadd race3 "bob" "sadino" "hilman" <!-- tambah data sets ke race3 -->
(integer) 3
127.0.0.1:6379> sdiff race2 race3 <!-- bandingin perbedaan data dari 2 key by key pertama(race2) -->
1) "ali"
2) "sayidina"
127.0.0.1:6379> sdiff race3 race2 <!-- bandingin perbedaan data dari 2 key by key pertama(race3) -->
1) "sadino"
2) "hilman"
127.0.0.1:6379> sinter race2 race3 <!-- bandingin kesamaan data antar 2 key -->
1) "bob"
127.0.0.1:6379> sunion race2 race3 <!-- gabungin semua data yang beda dari 2 key(data yang sama tampilin 1 aja, bob) -->
1) "sadino"
2) "ali"
3) "sayidina"
4) "hilman"
5) "bob"
127.0.0.1:6379> 
```


---


# Hashes
## Hashes
- Hashes adalah struktur data berbentuk pair (key-value)
- Dengan menggunakan struktur data Hashes ini, kita bisa menentukan key untuk value yang kita ingin gunakan
- Berbeda dengan Lists yang menggunakan index, pada Hashes, kita bisa menggunakan key apapun yang kita mau

## Hashes Commands
- Terdapat banyak sekali perintah-perintah yang bisa kita gunakan untuk struktur data Hashes
- Kita bisa lihat semua perintahnya di halaman dokumentasi :
[https://redis.io/commands/?group=hash](https://redis.io/commands/?group=hash)

contoh :
```
<!-- tambah hashes by key + value -->
127.0.0.1:6379> hset "siswa:1" name "bob" umur 25 alamat "jakarta" <!-- set hash dengan key(siswa:1) dengan field(name=bob, umur=25, alamat=jakarta)-->
(integer) 3
127.0.0.1:6379> hset "siswa:2" name "mo" umur 24 alamat "jaktim" <!-- set hash dengan key(siswa:2) dengan field(name=mo, umur=24, alamat=jaktim)-->
(integer) 3
127.0.0.1:6379> hset "siswa:3" name "rio" umur 19 alamat "paskempruy" <!-- set hash dengan key(siswa:3) dengan field(name=rio, umur=19, alamat=paskempruy)-->
(integer) 3
127.0.0.1:6379> hget "siswa:1" name <!-- lihat data name dari key(siswa:1) -->
"bob"
127.0.0.1:6379> hget "siswa:3" name <!-- lihat data name dari key(siswa:3) -->
"rio"
127.0.0.1:6379> hgetall "siswa:2" <!-- lihat semua data field & value dari key(siswa:2) -->
1) "name"
2) "mo"
3) "umur"
4) "24"
5) "alamat"
6) "jaktim"
127.0.0.1:6379> hset "siswa:1" umur 20 <!-- mengganti value umur yang sudah ada -->
(integer) 0
127.0.0.1:6379> hget "siswa:1" umur
"20" <!-- sebelumnya 25 -->
127.0.0.1:6379> 
```


## Increment & Decrement
- Redis memiliki perintah yang bisa digunakan untuk melakukan increment dan decrement pada value yang terdapat pada Hashes
- Kita bisa menggunakan perintah HINCRBY

contoh :
```
<!-- hash increment decrement -->
127.0.0.1:6379> hincrby "siswa:1" umur 100 <!-- nambahin umur +100 -->
(integer) 120 <!-- hasil increment -->
127.0.0.1:6379> hincrby "siswa:1" umur -10 <!-- kurangin umur -10 -->
(integer) 110 <!-- hasil decrement -->
127.0.0.1:6379> hincrby "siswa:2" umur -5 <!-- kurangin umur -6 -->
(integer) 19 <!-- hasil decrement -->
127.0.0.1:6379> hincrby "siswa:3" umur 1 <!-- nambahin umur +1 -->
(integer) 20 <!-- hasil increment -->
127.0.0.1:6379> 
```

---

# Sorted Sets
## Sorted Sets
- Sorted Sets adalah struktur data mirip Sets, namun datanya diurutkan sesuai nilai score yang kita tentukan
- Jika terdapat score dengan nilai yang sama, secara otomatis akan diurutkan secara lexicographically(abjad)
- Dalam Sorted Sets, data dikatakan unik jika Value dan Score nya sama, artinya kita masih bisa menambahkan Value sama, jika Score nya berbeda
- Score bernilai number, dan diurutkan secara ascending (dari terkecil ke terbesar)

## Sorted Sets Command
- Terdapat banyak sekali perintah-perintah yang bisa kita gunakan untuk struktur data Hashes
- Kita bisa lihat semua perintahnya di halaman dokumentasi :
[https://redis.io/commands/?group=sorted-set](https://redis.io/commands/?group=sorted-set)


contoh :
```
<!-- cara nambah dan lihat data ke sorted set -->
127.0.0.1:6379> zadd rank 100 "rio" <!-- tambah data di key rank dengan score & value -->
(integer) 1
127.0.0.1:6379> zadd rank 90 "bob" <!-- tambah data di key rank dengan score & value -->
(integer) 1
127.0.0.1:6379> zadd rank 95 "res" <!-- tambah data di key rank dengan score & value -->
(integer) 1
127.0.0.1:6379> zcard rank <!-- melihat ada berapa data di key rank -->
(integer) 3
127.0.0.1:6379> zrange rank 0 3 <!-- lihat data index 1-4 di key rank -->
1) "bob" <!-- di tampilkan urut secara ascending(score terendah) -->
2) "res"
3) "rio"
127.0.0.1:6379> zrange rank 95 100 byscore <!-- munculin data di key rank tapi filter by score di antara 95 & 100 -->
1) "res"
2) "rio"
127.0.0.1:6379> 
```

```
<!-- ambil/hapus data sorted set -->
127.0.0.1:6379> zrem rank rio <!-- hapus sorted set value nya rio -->
(integer) 1
127.0.0.1:6379> zremrangebyscore rank 0 90 <!-- hapus semua sorted set di antara score 0-90 -->
(integer) 1
127.0.0.1:6379> zrange rank 0 -1 withscores <!-- lihat semua data sorted set beserta score nya -->
1) "res"
2) "95"
127.0.0.1:6379> 
```


---


# Streams
## Streams
- Streams adalah struktur data seperti log, dimana data akan bertambah terus di belakang (append-only)
- Streams cocok untuk menyimpan data kejadian yang biasanya berurut
- Setiap data yang kita masukkan ke dalam Streams, Redis akan membuatkan id unik jika tidak kita tentukan id nya
- Data yang kita masukkan ke dalam Streams adalah data berupa key-value, seperti Hash


## Streams Command
- Terdapat banyak sekali perintah-perintah yang bisa kita gunakan untuk struktur data Streams
- Kita bisa lihat semua perintahnya di halaman dokumentasi :
[https://redis.io/commands/?group=stream](https://redis.io/commands/?group=stream)

contoh :
```
<!-- cara add dan lihat streams -->
127.0.0.1:6379> ping
PONG
127.0.0.1:6379> xadd app.log * level "info" message "contoh log info" <!-- tambah stream di key app.log dengan * id bebas dan field(level & message) beserta value nya -->
"1796597428348-0"
127.0.0.1:6379> xadd app.log * level "warning" message "contoh log warning" <!-- tambah stream di key app.log dengan * id bebas dan field(level & message) beserta value nya -->
"1796597444970-0"
127.0.0.1:6379> xadd app.log * level "error" message "contoh log error" <!-- tambah stream di key app.log dengan * id bebas dan field(level & message) beserta value nya -->
"1796597454763-0"
127.0.0.1:6379> xread streams app.log 0 <!-- lihat data stream semenjak atau dari id 0 -->
1) 1) "app.log"
   2) 1) 1) "1796597428348-0"
         2) 1) "level"
            2) "info"
            3) "message"
            4) "contoh log info"
      2) 1) "1796597444970-0"
         2) 1) "level"
            2) "warning"
            3) "message"
            4) "contoh log warning"
      3) 1) "1796597454763-0"
         2) 1) "level"
            2) "error"
            3) "message"
            4) "contoh log error"
            <!-- kebaca semua streamnya -->
127.0.0.1:6379> 
```


## Masalah dengan Stream
- Saat kita membuat aplikasi, biasanya kita akan menjalankan di beberapa server, untuk menjaga high availability
- Apa yang terjadi jika misal kita membaca data dari Redis Stream ketika aplikasi kita berjalan di beberapa Server?
- Yang terjadi adalah, data yang sama akan dibaca oleh aplikasi di tiap Server, artinya bisa terjadi duplikasi ketika kita membaca Stream di aplikasi yang berjalan di beberapa Server

[https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI/edit?slide=id.g2478bb4ed57_0_0#slide=id.g2478bb4ed57_0_0](https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI/edit?slide=id.g2478bb4ed57_0_0#slide=id.g2478bb4ed57_0_0)

[https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI/edit?slide=id.g2478bb4ed57_0_34#slide=id.g2478bb4ed57_0_34](https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI/edit?slide=id.g2478bb4ed57_0_34#slide=id.g2478bb4ed57_0_34)

contoh :
```
<!-- terminal 1 -->
127.0.0.1:6379> xadd masalah * test masalah
"1796598079398-0"
127.0.0.1:6379> xadd masalah * test rio <!-- stream baru/id yang akan datang  -->
"1796598168348-0"
127.0.0.1:6379> 
```
contoh :
```
<!-- terminal 2 -->
127.0.0.1:6379> xread streams masalah 0
1) 1) "masalah"
   2) 1) 1) "1796598079398-0"
         2) 1) "test"
            2) "masalah"
127.0.0.1:6379> xread block 0 streams masalah 1796598079398-0 <!-- baca stream dengan waktu tunggu unimited di key masalah pada id baru yang akan datang -->
1) 1) "masalah"
   2) 1) 1) "1796598168348-0"
         2) 1) "test"
            2) "rio"
(23.45s)
127.0.0.1:6379> 
```
contoh :
```
<!-- terminal 3 -->
127.0.0.1:6379> xread streams masalah 0
1) 1) "masalah"
   2) 1) 1) "1796598079398-0"
         2) 1) "test"
            2) "masalah"
127.0.0.1:6379> xread block 0 streams masalah 1796598079398-0 <!-- baca stream dengan waktu tunggu unimited di key masalah pada id baru yang akan datang -->
1) 1) "masalah"
   2) 1) 1) "1796598168348-0"
         2) 1) "test"
            2) "rio"
(23.45s)
127.0.0.1:6379> 
```

* note : terminal 2 & 3 akan langsung consume data yang dikirim oleh terminal 1



## Consumer Group

- Dalam Stream, yang membaca data kita sebut Consumer, artinya jika terdapat beberapa aplikasi membaca data ke Stream, artinya adalah Multiple Consumer
- Pada masalah Multiple Consumer ini, kita bisa tangani dengan fitur bernama Consumer Group
- Consumer Group akan memastikan bahwa dalam satu Group, data hanya akan dikirim ke salah satu Consumer saja, sehingga tidak terjadi data di baca lebih dari satu kali oleh Consumer yang berbeda

[https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI/edit?slide=id.g2478bb4ed57_0_10#slide=id.g2478bb4ed57_0_10](https://docs.google.com/presentation/d/1HW3WTptJk3mkz-8fYbxBIHf1X4cnfFQelyFHWxnj5qI/edit?slide=id.g2478bb4ed57_0_10#slide=id.g2478bb4ed57_0_10)


## Menggunakan Consumer Group
- Untuk menggunakan fitur Consumer Group, kita harus membuat Group terlebih dahulu menggunakan perintah XGROUP CREATE
- Selanjutnya artinya saat kita ingin membaca data dari Stream, kita harus menyebutkan Group dan juga nama consumer nya, dengan perintah XREADGROUP


contoh :

```
<!-- terminal 1 -->
127.0.0.1:6379> xgroup create regist member $ mkstream <!-- membuat stream(regist) dan group consumer(member) $(baca id paling akhir) mkstream(paksa buat, walaupun gak ada data di dalam stream regist) -->
OK
127.0.0.1:6379> xgroup createconsumer regist member member-consumer-1 <!-- membuat consumer untuk stream(regist) pada group consumer(member) dengan nama(member-consumer-1) -->
(integer) 1
127.0.0.1:6379> xgroup createconsumer regist member member-consumer-2 <!-- membuat consumer untuk stream(regist) pada group consumer(member) dengan nama(member-consumer-2) -->
(integer) 1
127.0.0.1:6379> xadd regist * useId 1 <!-- menambahkan data ke stream(regist) -->
"1796598847817-0"
127.0.0.1:6379> xadd regist * useId 2 <!-- menambahkan data ke stream(regist) -->
"1796598850066-0"
127.0.0.1:6379> xadd regist * useId 2 <!-- menambahkan data ke stream(regist) -->
"1796598851413-0"
127.0.0.1:6379> xadd regist * useId 3 <!-- menambahkan data ke stream(regist) -->
"1796598858018-0"
127.0.0.1:6379> xadd regist * useId 4 <!-- menambahkan data ke stream(regist) -->
"1796598860328-0"
127.0.0.1:6379> 

```

```
<!-- terminal 2 -->
127.0.0.1:6379> xreadgroup group member member-consumer-1 count 1 block 0 streams regist > 
<!-- baca group(member) dengan nama member(member-consumer-1) count(baca data 1 aja) block 0(tungguin sampe kapan pun) streams(pada stream regist) >(data yang belum pernah di baca consumer lain)-->
1) 1) "regist"
   2) 1) 1) "1796598847817-0"
         2) 1) "useId"
            2) "1"
127.0.0.1:6379> xreadgroup group member member-consumer-1 count 1 block 0 streams regist > 
<!-- baca group(member) dengan nama member(member-consumer-1) count(baca data 1 aja) block 0(tungguin sampe kapan pun) streams(pada stream regist) >(data yang belum pernah di baca consumer lain)-->
1) 1) "regist"
   2) 1) 1) "1796598851413-0"
         2) 1) "useId"
            2) "2"
127.0.0.1:6379> xreadgroup group member member-consumer-1 count 1 block 0 streams regist > 
<!-- baca group(member) dengan nama member(member-consumer-1) count(baca data 1 aja) block 0(tungguin sampe kapan pun) streams(pada stream regist) >(data yang belum pernah di baca consumer lain)-->
1) 1) "regist"
   2) 1) 1) "1796598860328-0"
         2) 1) "useId"
            2) "4"
127.0.0.1:6379> 
```

```
<!-- terminal 3 -->
127.0.0.1:6379> xreadgroup group member member-consumer-1 count 1 block 0 streams regist >
<!-- baca group(member) dengan nama member(member-consumer-2) count(baca data 1 aja) block 0(tungguin sampe kapan pun) streams(pada stream regist) >(data yang belum pernah di baca consumer lain)-->
1) 1) "regist"
   2) 1) 1) "1796598850066-0"
         2) 1) "useId"
            2) "2"
127.0.0.1:6379> xreadgroup group member member-consumer-1 count 1 block 0 streams regist >
<!-- baca group(member) dengan nama member(member-consumer-2) count(baca data 1 aja) block 0(tungguin sampe kapan pun) streams(pada stream regist) >(data yang belum pernah di baca consumer lain)-->
1) 1) "regist"
   2) 1) 1) "1796598858018-0"
         2) 1) "useId"
            2) "3"
127.0.0.1:6379> 
```

---


# Geospatial
## Geospatial
- Struktur data geospatial digunakan untuk menyimpan data koordinat
- Struktur data ini sangat bagus untuk mencari koordinat terdekat, jarak, radius dan lain-lain

## Geospatial Command
- Terdapat banyak sekali perintah-perintah yang bisa kita gunakan untuk struktur data Geospatial
- Kita bisa lihat semua perintahnya di halaman dokumentasi :
[https://redis.io/commands/?group=geo](https://redis.io/commands/?group=geo)


contoh :

```
<!-- cara tambah geoloaction longitude latitude -->
127.0.0.1:6379> geoadd warkop.loc 106.1759838 -6.1209248 pakj <!-- tambah geo dengan key(warkop.loc) dengan(long & latitude) dan nama user(pakj)-->
(integer) 1
127.0.0.1:6379> geoadd warkop.loc 106.7967773 -6.1888675 gusfring <!-- tambah geo dengan key(warkop.loc) dengan(long & latitude) dan nama user(gusfring)-->
(integer) 1
127.0.0.1:6379> geopos warkop.loc pakj <!-- lihat longitude & latitude dari key dan user -->
1) 1) "106.1759814620018"
   2) "-6.120924499288215"
127.0.0.1:6379> geopos warkop.loc gusfring <!-- lihat longitude & latitude dari key dan user -->
1) 1) "106.79677873849869"
   2) "-6.188867699964298"
127.0.0.1:6379> 
```


```
<!-- compare jarak antara 2 tempat -->
127.0.0.1:6379> geodist warkop.loc pakj gusfring km <!-- compare jarak 2 tempat berdasarkan kilometer -->
"69.0656"
127.0.0.1:6379> geodist warkop.loc pakj gusfring m <!-- compare jarak 2 tempat berdasarkan meter -->
"69065.6425"
127.0.0.1:6379> geosearch warkop.loc fromlonlat 106.177293 -6.119095 byradius 1 km <!-- cari tempat terdekat 1 km dari lokasi saya -->
1) "pakj"
127.0.0.1:6379> geosearch warkop.loc fromlonlat 106.177293 -6.119095 byradius 70 km <!-- cari tempat terdekat 70 km dari lokasi saya -->
1) "pakj"
2) "gusfring"
```

---

# HyperLogLog
## HyperLogLog
- HyperLogLog adalah struktur data probabilistik untuk melakukan estimasi kardinalitas (jumlah data unik) dari Set
- Struktur data probabilistik biasanya digunakan untuk membuat memory penyimpanan lebih efisien
- Untuk menghitung jumlah data unik menggunakan Set, biasanya kita akan menggunakan struktur data Set, namun semakin banyak datanya, semakin besar ukuran Set nya
- Dengan menggunakan HyperLogLog, kita bisa mengestimasi jumlah data unik Set, hanya dengan menggunakan maksimal 12KB memory, dan standar error 0,81%

## Geospatial Command
- Terdapat banyak sekali perintah-perintah yang bisa kita gunakan untuk struktur data HyperLogLog
- Kita bisa lihat semua perintahnya di halaman dokumentasi :
[https://redis.io/commands/?group=hyperloglog](https://redis.io/commands/?group=hyperloglog)

contoh :
```
127.0.0.1:6379> pfadd pengunjung rio bob mo joko owi <!-- tambah data ke key pengunjung -->
(integer) 1
127.0.0.1:6379> pfadd pengunjung mentari rindu rach joko owi <!-- tambah data ke key pengunjung -->
(integer) 1
127.0.0.1:6379> pfcount pengunjung <!-- melihat jumlah data pengunjung, tidak bisa lihat detail data pengunjung -->
(integer) 8
127.0.0.1:6379> del pengunjung <!-- delete key pengunjung -->
(integer) 1
127.0.0.1:6379> pfcount pengunjung
(integer) 0
127.0.0.1:6379> 
```

---

# Struktur Data Lainnya
## Struktur Data Lainnya

- Selain struktur data yang sudah kita bahas, masih ada struktur data yang mungkin jarang kita gunakan, namun didukung oleh Redis
- Bitmaps : [https://redis.io/docs/data-types/bitmaps/](https://redis.io/docs/data-types/bitmaps/)
- Bitfields : [https://redis.io/docs/data-types/bitfields/](https://redis.io/docs/data-types/bitfields/)
- Ini adalah struktur data untuk menyimpan data dalam tipe bit

## Struktur Data Redis Stack / Enterprise


- Di kelas ini, kita hanya membahas struktur data di Redis versi Open Source. Jika kita menggunakan Redis versi yang bukan Open Source atau versi Enterprise, terdapat struktur data lain yang didukung, seperti :
- JSON : [https://redis.io/docs/data-types/json/](https://redis.io/docs/data-types/json/)
- TimeSeries : [https://redis.io/docs/data-types/timeseries/](https://redis.io/docs/data-types/timeseries/)
- Probabilistic : [https://redis.io/docs/data-types/probabilistic/](https://redis.io/docs/data-types/probabilistic/)
