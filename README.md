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


