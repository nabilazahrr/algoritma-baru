# Algoritma SubCPMK5
## Algoritma kelompok 1
### 3C - Ilmu Perpustakaan

|Nama|NIM|
|----|---|
|Ideta Aicida Nurhaliza|1251170019|
|Nabila Zahra|1251170089|
|Salsabila Lutfiyah Azizah|1251170094|
|Raisha Robiatus Sholihah|1251170096|

## Tujuan 
1. Memahami cara kerja algoritma linear search dan binary search.
2. Mengimplementasikan keduanya dalam program sederhana dengan bahasa C.
3. membandingkan jumlah langkah pencarian pada berbagai ukuran data dan posisi data.
4. menentukan kapan masing-masing algoritma sebaiknya digunakan.

## Algoritma Yang Digunakan 

### Linear Search 
1. Memulai dari elemen pertama.
2. Membandingkan dengan elemen dengan nilai yang dicari.
3. Jika sama, indeksnya dikembalikan.
4. Jika tidak, lanjut ke elemen berikutnya sampai data habis.
### Binary Search 
Binary Search digunakan untuk data yang sudah terurut. 
1. Menentukan batas kiri dan kanan.
2. Mengambil elemen tengah
3. Jika sama dengan nilai yang dicari, indeksnya dikembalikan.
4. Jika elemen tengah lebih kecil, cari di bagian kanan. Jika lebih besar, cari di bagian kiri.
5. Mengulangi sampai ditemukan atau rentang pencarian kosong 

## Tabel Perbandingan
![Tabel Perbandingan](Screenshot%202026-12-07%2018-40-29.png)


![Screenshot 2026-12-07 18-40-29](https://github.com)

## Kesimpulan dan Saran
Binary search lebih cepat, tetapi memakai sedikit  lebih banyak memori dan butuh data terurut. linear search lebih sederhama dan hemat memori, tetapi melambat seiring bertambahnya data. Untuk n=100 selisihnya kecil, tapi pada data jutaan, **binary search jauh lebih unggul**. 
