---
id: fungsi-aktivasi
vaultId: Machine-Learning
folderPath: Machine-Learning
title: Fungsi-Aktivasi
tags: [Fungsi-Aktivasi]
updatedAt: "2026-12-31T16:43:53.332Z"
---

# Aproksimasi Universal

## Masalah Awal

Masalahnya sederhana: kita punya fungsi target $f(x)$ atau data nyata, lalu ingin menyusun aproksimasi $\hat{f}(x)$ yang menirunya. Dari masalah ini muncul tiga hal yang harus diputuskan:

* **Cakupan:** Apakah aproksimasi cukup akurat di satu titik (lokal), atau harus menyatu di seluruh domain (global)?
* **Struktur data:** Apakah polanya berulang periodik (sinyal/gelombang), atau tidak periodik dan berdimensi tinggi (data dunia nyata)?
* **Cara mencari parameter & stabilitas:** Apakah koefisien bisa dihitung langsung lewat rumus/proyeksi, atau harus lewat optimasi iteratif agar tidak meledak karena *noise* dan jumlah dimensi?

Arah jawabannya: untuk data nyata multivariat dan non-periodik, **superposisi sigmoid** paling fleksibel; **Deret Fourier** cocok untuk data periodik; **Deret Taylor** lemah untuk *fitting* global karena sifatnya lokal.


## 1. Kerangka Umum: Kombinasi Linier Fungsi Basis

$$\hat{f}_N(x) = \sum_{k=0}^{N} c_k \, \phi_k(x)$$

Semua metode memakai pola penjumlahan ini, tetapi berbeda pada bentuk fungsi basis $\phi_k(x)$ dan cara menentukan bobot $c_k$.

## 2. Perbandingan Tiga Metode

### A. Deret Taylor (Basis Polinomial Lokal)

$$f(x) \approx \sum_{k=0}^{N} \frac{f^{(k)}(x_0)}{k!}(x - x_0)^k$$

* **Kelebihan:** Akurat di sekitar $x_0$ karena turunan menangkap kemiringan, kelengkungan, dan laju perubahan lokal secara langsung.
* **Kekurangan:** Butuh fungsi mulus/analitik ($C^\infty$); radius konvergensi terbatas sehingga pada $f(x)=\tanh(2x)$ di $[-\pi,\pi]$ meledak di luar $\vert{}x\vert{} > \pi/4$; turunan orde tinggi memperbesar *noise*; derajat tinggi memicu osilasi tepi (*fenomena Runge*).

### B. Deret Fourier (Basis Sinusoidal Ortogonal)

$$f(x) \approx \frac{a_0}{2} + \sum_{k=1}^{N} \left[ a_k \cos\left(\frac{k\pi x}{L}\right) + b_k \sin\left(\frac{k\pi x}{L}\right) \right]$$

* **Kelebihan:** Saling ortogonal di $[-L, L]$ sehingga koefisien bisa dihitung langsung (integral/FFT) dan optimal dalam norma $L^2$; pemotongan frekuensi tinggi meredam *noise*.
* **Kekurangan:** Mengasumsikan pola berulang di luar $[-L, L]$, sehingga batas yang tidak sama memicu osilasi (*fenomena Gibbs*); pada dimensi tinggi jumlah suku tumbuh eksponensial (*curse of dimensionality*).

### C. Superposisi Sigmoid dengan Input Linier

$$\hat{f}_N(x) = c_0 + \sum_{k=1}^{N} c_k \, \sigma(\mathbf{w}_k^\top \mathbf{x} + b_k)$$

* **Kelebihan:** Adaptif secara global maupun lokal tanpa syarat periodisitas; arah $\mathbf{w}_k$ dipelajari dari data sehingga lebih efisien di dimensi tinggi; terdiferensialkan untuk optimasi gradien (*Teorema Aproksimasi Universal Cybenko, 1989*).
* **Kekurangan:** Optimasi non-konveks sehingga bisa berhenti di minimum lokal dan bergantung pada *optimizer* (Adam/SGD/L-BFGS); interpretasi parameter rendah; mudah *overfitting* tanpa regularisasi.

### Ringkasan Pilihan

| Kriteria | Deret Taylor | Deret Fourier | Superposisi Sigmoid |
| --- | --- | --- | --- |
| **Sifat aproksimasi** | Lokal (sekitar $x_0$) | Global (periodik) | Global & adaptif lokal |
| **Ketahanan *noise*** | Sangat buruk | Baik (filter frekuensi) | Baik (dengan regularisasi) |
| **Dimensi tinggi** | Buruk ($O(d^N)$) | Sangat buruk (eksponensial) | Sangat baik (adaptif) |
| **Penentuan parameter** | Turunan analitik | Proyeksi / FFT | Optimasi non-linier |
| **Interpretabilitas** | Tinggi | Tinggi | Rendah |


![image](docs/assets/ML/approx1.png)


* **Multivariat & non-periodik:** Pakai superposisi sigmoid (atau aktivasi modern seperti ReLU/GELU/SiLU) karena kapasitasnya bisa diarahkan ke wilayah data yang kompleks.
* **Sinyal/deret waktu periodik (1D/2D):** Pakai Deret Fourier karena ortogonalitasnya mendukung FFT dan pemisahan frekuensi yang bersih.
* **Data 1D ber-*noise* dengan target polinomial:** Hindari Taylor murni; pakai polinomial ortogonal (Polinomial Chebyshev/Polinomial Legendre) atau *spline*.

---

## 3. Proses Matematis: Konstruksi *Bump* & Teleskopik Sigmoid

Di ruang 1D ($\mathbf{x} = x \in \mathbb{R}$), konstruksi *bump* menunjukkan bagaimana bentuk standar $\hat{f}_N(x) = c_0 + \sum_{j=1}^{N} c_j \sigma(w_j x + b_j)$ dapat membentuk kurva bertingkat yang mulus.

### Langkah 1: Satu *Bump* Lokal = 2 Suku Sigmoid

$$h\,B(x) = h\big[\sigma(w(x - a)) - \sigma(w(x - b))\big]$$

Di kiri $a$ kedua sigmoid mendekati $0$ (selisih $\approx 0$); di antara $a$ dan $b$ sigmoid pertama mendekati $1$ dan yang kedua mendekati $0$ (selisih $\approx h$); di kanan $b$ keduanya mendekati $1$ sehingga saling meniadakan ($\approx 0$).

Dengan menulis $w(x-a) = wx + (-wa)$:

* Suku 1: $c_1 = +h,\; w_1 = w,\; b_1 = -wa$
* Suku 2: $c_2 = -h,\; w_2 = w,\; b_2 = -wb$

### Langkah 2: Penjumlahan $M$ *Bump* (Jumlah Teleskopik)

Partisi domain menjadi $x_0 < x_1 < \dots < x_M$ dengan tinggi segmen $h_k$:

$$S_M(x) = \sum_{k=0}^{M-1} h_k \big[\sigma(w(x - x_k)) - \sigma(w(x - x_{k+1}))\big]$$

Pecah menjadi dua sigma, lalu substitusi $m = k + 1$ pada sigma kedua:

$$S_M(x) = \sum_{k=0}^{M-1} h_k\,\sigma(w(x - x_k)) - \sum_{m=1}^{M} h_{m-1}\,\sigma(w(x - x_m))$$

Suku pada batas dalam $k = 1, \dots, M-1$ berbagi basis yang sama sehingga digabung:

$$S_M(x) = h_0\,\sigma(w(x - x_0)) + \sum_{k=1}^{M-1} (h_k - h_{k-1})\,\sigma(w(x - x_k)) - h_{M-1}\,\sigma(w(x - x_M))$$

### Langkah 3: Pemetaan ke $N = M + 1$ Neuron ($c_0 = 0$)

* **Ujung kiri ($j = 1$):** $c_1 = h_0,\; w_1 = w,\; b_1 = -w x_0$ — menetapkan batas awal segmen pertama.
* **Interior ($j = k+1,\; k=1,\dots,M-1$):** $c_{k+1} = h_k - h_{k-1},\; w_{k+1} = w,\; b_{k+1} = -w x_k$ — menangkap selisih tinggi antar-segmen yang bersebelahan.
* **Ujung kanan ($j = M+1$):** $c_{M+1} = -h_{M-1},\; w_{M+1} = w,\; b_{M+1} = -w x_M$ — menutup batas akhir domain.

![image](docs/assets/ML/approx2.png)
Proses pembentukan aproksimasi fungsi dengan superposisi sigmoid bekerja dalam dua tahap: **menciptakan satu blok bangunan (*bump*)** dari selisih dua sigmoid, lalu **menyusun banyak *bump*** seperti tangga halus untuk meniru kurva target.
1. **Menggeser dan menajamkan satu sigmoid:**
Pada $\sigma(w(x - a))$, parameter $a$ menggeser titik tengah transisi (di mana $\sigma = 0{,}5$) ke posisi $x = a$, sedangkan $w > 0$ mengatur seberapa curam lerengnya. Jika $w \to \infty$, sigmoid berubah menjadi fungsi tangga (*step function*) $H(x - a)$.
2. **Membentuk satu *bump* lokal lewat pengurangan:**
Dengan mengurangkan dua sigmoid yang digeser ke $a$ dan $b$ (dengan $a < b$):
$$B(x) = \sigma(w(x - a)) - \sigma(w(x - b))$$
Di sebelah kiri $a$, keduanya bernilai $\approx 0$ sehingga $B(x) \approx 0$. Di antara $a$ dan $b$, sigmoid pertama sudah naik ke $\approx 1$ sementara yang kedua masih $\approx 0$, sehingga $B(x) \approx 1$. Di sebelah kanan $b$, keduanya bernilai $\approx 1$ sehingga saling meniadakan kembali menjadi $1 - 1 = 0$. Terbentuklah pulsa kotak/bukit terlokalisasi pada $[a, b]$.
3. **Menyusun kurva target dengan banyak *bump*:**
Domain dibagi menjadi $N$ segmen $[x_k, x_{k+1}]$, masing-masing diberi *bump* $B_k(x)$ yang diskalakan dengan tinggi $c_k \approx f\!\left(\frac{x_k + x_{k+1}}{2}\right)$. Secara aljabar, jumlah teleskopik dari $N$ *bump* ini tepat sama dengan satu *hidden layer* berisi $N+1$ neuron sigmoid:

$$\sum_{k=0}^{N-1} c_k \big[\sigma(w(x - x_k)) - \sigma(w(x - x_{k+1}))\big] = c_0\sigma(w(x-x_0)) + \sum_{k=1}^{N-1} (c_k - c_{k-1})\sigma(w(x-x_k)) - c_{N-1}\sigma(w(x-x_N))$$

Semakin besar $N$, semakin rapat dan akurat susunannya mengikuti kurva apa pun; dan dengan $w$ yang moderat, sudut-sudut tangga tersebut saling menyatu menjadi aproksimasi yang mulus.

Partisi seragam di atas adalah konstruksi eksplisit untuk membuktikan kapasitas representasi. Saat *training neural network*, *optimizer* mengubah $(w_j, b_j, c_j)$ secara bebas (termasuk tanda $w_j$ dan posisi batas), sehingga sering mencapai galat serupa dengan $N$ yang lebih kecil.

```glossary
# Polinomial Chebyshev | Chebyshev Polynomials
Keluarga polinomial ortogonal pada interval $[-1, 1]$ dengan bobot $w(x) = (1 - x^2)^{-1/2}$ yang didefinisikan lewat relasi $T_n(\cos\theta) = \cos(n\theta)$. Dalam aproksimasi fungsi, ekspansi Chebyshev meminimalkan galat maksimum (*minimax* / norma $L^\infty$) jauh lebih baik daripada Deret Taylor pada interval tertutup, sehingga sering menggantikan Taylor untuk *curve fitting* 1D yang stabil.

$$T_0(x) = 1,\quad T_1(x) = x,\quad T_{n+1}(x) = 2x\,T_n(x) - T_{n-1}(x)$$
```

```glossary
# Polinomial Legendre | Legendre Polynomials
Keluarga polinomial ortogonal pada interval $[-1, 1]$ dengan bobot seragam $w(x) = 1$, sehingga hasil kali dalamnya memenuhi $\int_{-1}^{1} P_m(x) P_n(x)\,dx = 0$ untuk $m \neq n$. Metode ini ideal untuk proyeksi norma $L^2$ (kuadrat terkecil) dan integrasi numerik (*Gauss-Legendre quadrature*) tanpa asumsi periodisitas.

$$P_n(x) = \frac{1}{2^n n!} \frac{d^n}{dx^n}\left[(x^2 - 1)^n\right]$$
```


```glossary
# Spline | Spline Interpolation & Regression
Fungsi *piecewise* (potongan-potongan) polinomial yang disambung pada titik-titik simpul (*knots*) dengan syarat kontinuitas turunan tertentu agar hasilnya mulus tanpa osilasi global. *Cubic spline* (derajat 3 dengan kontinuitas $C^2$) sangat populer untuk *fitting* data 1D ber-*noise* karena menghindari ledakan polinomial derajat tinggi.

$$S(x) = S_i(x) \quad \text{untuk } x \in [t_i, t_{i+1}], \quad S_i^{(r)}(t_{i+1}^-) = S_{i+1}^{(r)}(t_{i+1}^+) \;\; (r=0,1,2)$$
```


```glossary
# Fenomena Runge | Runge Phenomenon
Osilasi liar yang membesar di dekat ujung interval $[-1, 1]$ saat fungsi mulus (seperti fungsi Runge $f(x) = \frac{1}{1 + 25x^2}$) diinterpolasi dengan polinomial berderajat tinggi pada titik-titik berjarak sama (*equispaced nodes*). Solusinya adalah memakai simpul Chebyshev, *spline*, atau aproksimasi adaptif seperti *neural network*.

$$f(x) = \frac{1}{1 + 25x^2}, \quad \max_{x \in [-1,1]} \left|f(x) - P_n(x)\right| \xrightarrow{n \to \infty} \infty$$
```

```glossary
# Fenomena Gibbs | Gibbs Phenomenon
Osilasi *overshoot* dan *undershoot* (~9% dari tinggi lompatan) yang bertahan di dekat titik diskontinuitas atau batas domain yang tidak periodik ($f(-L) \neq f(L)$) pada aproksimasi Deret Fourier, meski jumlah suku $N$ diperbesar. Pada aproksimasi $f(x) = \tanh(2x)$ di $[-\pi, \pi]$, efek ini muncul karena asumsi periodisitas memaksa sambungan lompat di tepi.

$$\lim_{N \to \infty} \text{overshoot}_N \approx \frac{1}{\pi}\int_{0}^{\pi}\frac{\sin t}{t}\,dt - \frac{1}{2} \approx 0{,}08949 \times \text{lompatan}$$
```

```glossary
# Multivariat | Multivariate
Kondisi ketika input atau variabel target memiliki lebih dari satu dimensi ($\mathbf{x} = (x_1, x_2, \dots, x_d) \in \mathbb{R}^d$ dengan $d > 1$). Pada ruang multivariat, basis *grid* seperti Fourier atau polinomial tensor mengalami *curse of dimensionality* (jumlah suku tumbuh eksponensial terhadap $d$), sedangkan superposisi aktivasi seperti sigmoid/ReLU belajar arah proyeksi $\mathbf{w}_k$ secara adaptif.

$$\hat{f}_N(\mathbf{x}) = c_0 + \sum_{k=1}^{N} c_k \, \sigma\left(\mathbf{w}_k^\top \mathbf{x} + b_k\right), \quad \mathbf{x} \in \mathbb{R}^d$$

```
