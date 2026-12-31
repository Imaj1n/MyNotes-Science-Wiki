---
id: catatan-baru-3
vaultId: Fisika-Statistik
folderPath: Fisika-Statistik
title: Pelemparan Koin
tags: [Koin, Probabilitas, PDF]
updatedAt: "2026-12-31T04:51:06.218Z"
---

Dalam model fisika pelemparan koin secara vertikal ke atas (sudut elevasi lintasan $\pi/2$) dari ketinggian awal $h$ dengan kecepatan linear awal $v_0$, kecepatan sudut konstan $\omega$, dan orientasi sudut awal koin $\theta_0$, ketinggian koin terhadap tanah setiap saat $t$ dinyatakan oleh persamaan kinematika:

$$
y(t) = h + v_0 t - \frac{1}{2}gt^2
$$

Koin akan menyentuh tanah ketika ketinggiannya mencapai $y = 0$. Dengan menyelesaikan persamaan kuadrat di atas untuk akar waktu positif, diperoleh total waktu terbang koin di udara sebesar:

$$
t = \frac{v_0 + \sqrt{v_0^2 + 2gh}}{g}
$$

Selama selang waktu tersebut, koin berputar dengan kecepatan sudut $\omega$ sehingga posisi sudut akhirnya saat menyentuh tanah adalah $\theta = \theta_0 + \omega t$, atau jika disubstitusikan secara lengkap menjadi:

$$
\theta = \theta_0 + \omega \left(\frac{v_0 + \sqrt{v_0^2 + 2gh}}{g}\right)
$$

Karena keadaan fisik koin yang mendarat bersifat periodik setiap satu putaran penuh, posisi sudut akhir ini dievaluasi dalam modulo $2\pi$ melalui nilai proyeksi kosinusnya ($\cos\theta$) yaitu pada posisi datar sempurna ditandai oleh $\cos\theta = +1$ atau $\cos\theta = -1$. Oleh karena itu, penentuan sisi koin didasarkan pada tanda pertidaksamaan $\cos\theta$ (orientasi permukaan yang menghadap ke atas saat menyentuh tanah):

1. **Kemunculan Sisi Gambar ($\cos\theta > 0$):** Kondisi ini terjadi apabila sudut akhir $(\theta \bmod 2\pi)$ berada di Kuadran I atau Kuadran IV, yakni pada rentang $0 \le (\theta \bmod 2\pi) < \frac{\pi}{2}$ atau $\frac{3\pi}{2} < (\theta \bmod 2\pi) < 2\pi$. Untuk sembarang bilangan bulat kelipatan putaran $n \in \mathbb{Z}$, koin akan mendarat pada sisi Gambar apabila kombinasi parameter $(v_0, \omega, \theta_0)$ memenuhi pertidaksamaan:

   $$
   2\pi n - \frac{\pi}{2} < \theta_0 + \omega \left(\frac{v_0 + \sqrt{v_0^2 + 2gh}}{g}\right) < 2\pi n + \frac{\pi}{2}
   $$
2. **Kemunculan Sisi Angka ($\cos\theta < 0$):** Kondisi ini terjadi apabila sudut akhir $(\theta \bmod 2\pi)$ berada di Kuadran II atau Kuadran III, yakni pada rentang $\frac{\pi}{2} < (\theta \bmod 2\pi) < \frac{3\pi}{2}$. Secara umum, koin akan mendarat pada sisi Angka apabila parameter memenuhi pertidaksamaan:

   $$
   2\pi n + \frac{\pi}{2} < \theta_0 + \omega \left(\frac{v_0 + \sqrt{v_0^2 + 2gh}}{g}\right) < 2\pi n + \frac{3\pi}{2}
   $$
3. **Keadaan Batas ($\cos\theta = 0$):** Kondisi tepat di antara kedua sisi terjadi saat $(\theta \bmod 2\pi) = \frac{\pi}{2}$ atau $\frac{3\pi}{2}$, yang secara fisik merepresentasikan koin mendarat dalam posisi berdiri tegak di atas sisinya.

Apabila keadaan batas $\cos\theta = 0$ dipetakan ke dalam ruang parameter hubungan antara kecepatan sudut ($\omega$) dan kecepatan awal ($v_0$), diperoleh persamaan kurva pemisah (batas transisi):

$$
\omega = \frac{g\left(\pi \left(n + \frac{1}{2}\right) - \theta_0\right)}{v_0 + \sqrt{v_0^2 + 2gh}}
$$

Kurva-kurva hiperbolik untuk setiap bilangan bulat $n$ ini membagi bidang $(\omega, v_0)$ menjadi pita-pita wilayah Gambar dan Angka secara bergantian. Setiap kali nilai parameter sistem melintasi salah satu garis kurva batas tersebut, hasil akhir lemparan koin akan berubah dari sisi Gambar menjadi sisi Angka, maupun sebaliknya.

Pembagian ruang parameter $(\omega, v_0)$ menjadi pita-pita wilayah Gambar dan Angka tersebut memungkinkan kita menghitung peluang munculnya masing-masing sisi secara kuantitatif. Apabila parameter awal lemparan ($v_0$ dan $\omega$) diasumsikan sebagai peubah acak dengan sebaran peluang tertentu, peluang munculnya sisi Gambar dapat dicari dengan volume di bawah permukaan fungsi rapat peluang gabungan (PDF) $f(v_0, \omega)$ tepat di atas seluruh pita wilayah Gambar.

$$
P = \int_{dV} \underbrace{f(x)}_{\text{PDF}} \cdot d^3x
$$

### 1. Bentuk Umum Integral Peluang Gambar

Secara matematis, peluang munculnya sisi Gambar adalah integral lipat dua atas seluruh domain lantai $(v_0, \omega)$ yang memenuhi syarat $\cos\theta > 0$:

$$
P(\text{Gambar}) = \iint_{\cos\theta > 0} f(v_0, \omega)\,d\omega\,dv_0
$$

Karena kecepatan linear awal dan kecepatan sudut merupakan dua besaran yang saling bebas secara statistik, PDF gabungannya dapat difaktorkan menjadi perkalian PDF masing-masing, $f(v_0, \omega) = f_v(v_0) f_\omega(\omega)$, sehingga bentuk integralnya menjadi integral berulang:

$$
P(\text{Gambar}) = \int_{v_{\min}}^{v_{\max}} f_v(v_0) \left[ \int_{\text{wilayah Gambar}} f_\omega(\omega)\,d\omega \right] dv_0
$$

### 2. Penjabaran Batas Integral Berdasarkan Pita Putaran

Untuk mengintegrasikan bagian dalam terhadap $\omega$, kita gunakan kembali pertidaksamaan syarat sisi Gambar pada setiap kelipatan putaran ke-$n$ ($n = 0, 1, 2, \dots$) dengan mendefinisikan fungsi waktu terbang $t(v_0) = \frac{v_0 + \sqrt{v_0^2 + 2gh}}{g}$:

$$
2\pi n - \frac{\pi}{2} < \theta_0 + \omega \cdot t(v_0) < 2\pi n + \frac{\pi}{2}
$$

Dengan mengisolasi variabel $\omega$, diperoleh batas bawah dan batas atas untuk setiap pita ke-$n$:

$$
\omega_{\text{bawah},n}(v_0) = \frac{2\pi n - \frac{\pi}{2} - \theta_0}{t(v_0)}, \qquad \omega_{\text{atas},n}(v_0) = \frac{2\pi n + \frac{\pi}{2} - \theta_0}{t(v_0)}
$$

Karena wilayah Gambar tersusun atas kumpulan pita putaran $n$ yang terpisah, integral dalam merupakan penjumlahan dari masing-masing pita tersebut:

$$
P(\text{Gambar}) = \int_{v_{\min}}^{v_{\max}} f_v(v_0) \left[ \sum_{n} \int_{\omega_{\text{bawah},n}(v_0)}^{\omega_{\text{atas},n}(v_0)} f_\omega(\omega)\,d\omega \right] dv_0
$$

*(Catatan: Pada putaran awal $n = 0$, jika domain kecepatan sudut dimulai dari $\omega = 0$ dan sudut awal $\theta_0 = \frac{\pi}{2}$, batas bawah pita pertama akan terpotong tepat di $\omega = 0$).*

### 3. Penurunan Eksplisit pada Kasus Distribusi Seragam

Sebelum menyusun integral peluang, kita perlu merumuskan terlebih dahulu bentuk eksplisit dari fungsi rapat peluang gabungan $f(v_0, \omega)$. Penurunan ini berangkat dari dua prinsip dasar dalam teori probabilitas: syarat normalisasi dan independensi peubah acak.

### 1. Menentukan PDF Masing-Masing Parameter (Distribusi Seragam)

Apabila kita mengasumsikan bahwa tidak ada kecepatan tertentu yang lebih disukai—artinya setiap nilai kecepatan di dalam rentang batasnya memiliki peluang kemunculan yang sama rata—maka kedua parameter tersebut mengikuti **distribusi seragam kontinu** (*continuous uniform distribution*).

Secara geometris, fungsi rapat peluang $f(x)$ dari distribusi seragam berupa garis mendatar dengan tinggi konstan $c$ pada interval $[a, b]$, dan bernilai $0$ di luar interval tersebut. Berdasarkan **aksioma normalisasi peluang**, total luas daerah di bawah kurva PDF pada seluruh domainnya harus sama dengan $1$ (kepastian 100% bahwa nilai parameter berada di dalam rentang tersebut):

$$
\int_{a}^{b} f(x)\,dx = 1
$$

Dengan menerapkan syarat normalisasi ini pada masing-masing variabel kinematika koin:

* **Untuk kecepatan awal linear ($v_0$) pada rentang $[v_{\min}, v_{\max}]$:**
  Misalkan tinggi konstan fungsinya adalah $f_v(v_0) = c_v$. Maka:

  $$
  \int_{v_{\min}}^{v_{\max}} c_v\,dv_0 = 1 \implies c_v (v_{\max} - v_{\min}) = 1
  $$

  Dengan menyelesaikan persamaan untuk $c_v$, diperoleh fungsi rapat peluang marginal untuk $v_0$:

  $$
  f_v(v_0) = \frac{1}{v_{\max} - v_{\min}}
  $$
* **Untuk kecepatan sudut ($\omega$) pada rentang $[\omega_{\min}, \omega_{\max}]$:**
  Dengan cara yang sama, misalkan tinggi konstan fungsinya adalah $f_\omega(\omega) = c_\omega$. Maka:

  $$
  \int_{\omega_{\min}}^{\omega_{\max}} c_\omega\,d\omega = 1 \implies c_\omega (\omega_{\max} - \omega_{\min}) = 1
  $$

  Sehingga diperoleh fungsi rapat peluang marginal untuk $\omega$:

  $$
  f_\omega(\omega) = \frac{1}{\omega_{\max} - \omega_{\min}}
  $$

### 2. Menyusun PDF Gabungan $f(v_0, \omega)$

Dalam proses pelemparan koin, besarnya dorongan ke atas ($v_0$) dan besarnya puntiran jari ($\omega$) diasumsikan sebagai dua kejadian yang **saling bebas secara statistik** (*independent*), artinya pemilihan nilai $v_0$ tidak membatasi atau memengaruhi peluang terpilihnya nilai $\omega$.

Untuk dua peubah acak kontinu yang saling bebas, fungsi rapat peluang gabungannya merupakan hasil kali langsung dari masing-masing PDF marginalnya:

$$
f(v_0, \omega) = f_v(v_0) \cdot f_\omega(\omega)
$$

Dengan mensubstitusikan kedua persamaan yang telah diturunkan sebelumnya, diperoleh:

$$
f(v_0, \omega) = \left( \frac{1}{v_{\max} - v_{\min}} \right) \left( \frac{1}{\omega_{\max} - \omega_{\min}} \right) = \frac{1}{(v_{\max} - v_{\min})(\omega_{\max} - \omega_{\min})}
$$

Secara geometris dalam ruang tiga dimensi $(v_0, \omega, f)$, fungsi $f(v_0, \omega)$ ini membentuk sebuah bidang datar (balok) di atas lantai persegi panjang dengan panjang $(v_{\max} - v_{\min})$ dan lebar $(\omega_{\max} - \omega_{\min})$, sehingga total volume balok seluruhnya tepat bernilai $1$. Kemudian ambil $v_{0,{\text{min}}}=\omega_{0,{\text{min}}}=0$ sehingga rapat peluang $f_v(v_0) = \frac{1}{v_{\max}}$, dan  $f_\omega(\omega) = \frac{1}{\omega_{\max}}$.

* **Integrasi satu pita ke-$n$:**

  $$
  \int_{\omega_{\text{bawah},n}}^{\omega_{\text{atas},n}} \frac{1}{\omega_{\max}}\,d\omega = \frac{\omega_{\text{atas},n} - \omega_{\text{bawah},n}}{\omega_{\max}} = \frac{1}{\omega_{\max}} \left( \frac{\pi}{t(v_0)} \right)
  $$
* **Penjumlahan seluruh pita dalam rentang $\omega_{\max}$:**
  Jumlah total pita penuh yang termuat dalam selang $[0, \omega_{\max}]$ adalah $N_{\text{pita}} \approx \frac{\omega_{\max} \cdot t(v_0)}{2\pi}$. Dengan mengabaikan sisa pecahan pita pada batas ujung $\omega_{\max}$ (berlaku akurat untuk $\omega_{\max}$ besar), penjumlahan sigmanya menghasilkan konstanta:

  $$
  \sum_{n} \frac{\pi}{\omega_{\max}\,t(v_0)} \approx \left( \frac{\omega_{\max}\,t(v_0)}{2\pi} \right) \left( \frac{\pi}{\omega_{\max}\,t(v_0)} \right) = \frac{1}{2}
  $$
* **Integrasi luar terhadap $v_0$:**
  Dengan mensubstitusikan hasil penjumlahan pita tersebut kembali ke integral luar, diperoleh peluang akhir:

  $$
  P(\text{Gambar}) \approx \int_{0}^{v_{\max}} \frac{1}{v_{\max}} \left( \frac{1}{2} \right) dv_0 = \frac{1}{2v_{\max}} \Big[ v_0 \Big]_{0}^{v_{\max}} = \frac{1}{2}
  $$

Hasil ini membuktikan secara analitis bahwa ketika rentang kecepatan sudut lemparan cukup lebar sehingga mencakup banyak putaran, peluang munculnya sisi Gambar akan konvergen menuju nilai seimbang sebesar $0{,}5$, terlepas dari bentuk eksplisit fungsi waktu terbang $t(v_0)$. Dengan syarat bahwa probabilitas harus kekal

$$
P_{\text{angka}} = 1 - P_{\text{Gambar}}=\frac{1}{2}
$$

didapatkan juga peluang angka juga sebesar $0.5$.
