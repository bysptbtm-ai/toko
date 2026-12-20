html memeiliki 3 element yaitu 
1 tag =  penanda elemen seperti<p></p>
2 atribut= informasi tambahan di dalam teks atau intruksi di dalam taq seperti herf img video src audio style
3 nilai = nilai adalah  isi dari kata kerja atribur itu misalnya style=teks-align atau img src="dadaad"
kerangka wajib hatml bisa kita tulis dengan html:5
atau kasarnya 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Judul Tab Browser</title>
</head>
<body>
    <!-- Semua isi halaman di sini -->
</body>
</html>
taq html yang sudah saya pelajari 
1 <h>-<6> sebagai heading atau judul dan <h1>hanya bisa di pakek satu kali pada satu halaman 
2 <p>ini sebaai texs paragraf
3 <br>sebagai untuk kek spasi ke bawah satu block
4 <cite>sebagai garis miring tulisan 
5 <mark>sebagai penanda berwarna dalam tulisan 
6 <q>sebagai kutipan dalam tulisan 
7 <ol> untuk kayak nomor ke bawah dengan membutuhkan tag <li>
dan <ul>sebagai tag yang nggak ber urutan ke bawah dengan membutuhkan atribut tag <li>
dan <dl>sebagai tag deskripsi dan membutuhkan <dt> dan isinya <dd>
8 <a herf="" target="_blank,_self"></a>sebagai untuk link
9 <img src="" alt="">
10 <video src="" controls >
11 <audio src="" controls >
<table> untuk memebuat table dan <tr> sebagai judul table nya
dan <th>dan <td>sebagai ke isi ke bawah dari judul nya 
<caption>sebagai judul table nya


dan css yang sudah di pelajari 
css membutuhkan style untuk memanggil atribut css 
aturan wajib css nama dan nilai  harus huruf kecil
pakai titik dua: untuk memanggil nilai dan ; untuk menambahkan nilai lain 
atribut css
1 color; sebagai wanrna teks
2 bakcground-color sebagai pewarna bakcground
3 teks-align sebgai intruksi perata teks
4 teks-decoration sebagai pengedit teks 
5 front-size sebagai ukuran font teks
6 front-wight sebagai ketebalan teks
7 widht dan haight untuk mengatur lebar dan tinggi 
maxk-widht sebagai lebar maksimum 
8 border untuk membikin border membukunhkus teks tulisan 
9 border-radius untuk sudut melengkung border

┌──────────────────────────────┐  ← margin (luar, transparan)
│  ┌────────────────────────┐  │  ← border (garis tepi)
│  │  padding (dalam, kena  │  │
│  │  warna background)     │  │
│  │    [ TEKS / ISI ]      │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
padding = jarak dalam (tepi kotak ke isi). Kena warna background.

margin = jarak luar (kotak ini ke elemen sekitarnya). Transparan.

Aturan TRBL (Atas, Kanan, Bawah, Kiri) — berlaku buat margin & padding:

10px ➔ semua sisi 10px
10px 20px ➔ atas-bawah 10px, kiri-kanan 20px
10px 20px 30px ➔ atas 10, kiri-kanan 20, bawah 30
10px 20px 30px 40px ➔ atas 10, kanan 20, bawah 30, kiri 40
margin: 0 auto; ➔ bikin kotak yang punya lebar tertentu jadi ke tengah otomatis (kiri-kanan dibagi rata).

<p> dan <h1> punya margin bawaan browser. Kalau masuk ke dalam flex sering melorot, kasih margin: 0; buat ngilangin jarak bawaannya.

Display & Flexbox

block	= Makan 1 baris penuh (bawaan div, p, h1). Bisa diatur width/height/margin.
inline	= Selebar isinya, bisa berjejer (bawaan a, span). Nggak bisa width/height.
inline-block	= Gabungan: berjejer ke samping + bisa diatur ukuran.
flex	= Ngatur anak langsung biar fleksibel (horizontal/vertikal, rata, jarak).
none	= Sembunyiin tota
contoh pemakaian <div style="display:flex;justify-content:space-arround;padding:10px;margin:0 auto;bakcgroun-color:bblack;align-item:center;gap:10px;">
display: flex	Mengaktifkan flexbox	—
justify-content	Atur posisi kiri-kanan	flex-start, center, flex-end, space-between, space-around, space-evenly
align-items	Atur posisi atas-bawah	flex-start, center (bukan flex-center!), flex-end, stretch
gap	Jarak antar anak	1 nilai (20px) atau 2 nilai (10px 20px = baris kolom). Cuma jalan di flex/grid.
Flexbox di Elemen Anak (Child):
flex: 1; ➔ bikin semua anak yang punya flex: 1 membagi rata lebar ruang (sama lebar otomatis). Cocok buat 3 kartu sejajar.

Tips Flexbox:
display: flex cuma ngatur anak langsung, bukan cucu.
Default flex-direction itu row (kiri-kanan). Kalau mau atas-bawah pakai flex-direction: column;.
Default align-items itu stretch (semua anak disamain tingginya).
Jangan pakai display: flex di <p> kalau isinya cuma teks biasa.