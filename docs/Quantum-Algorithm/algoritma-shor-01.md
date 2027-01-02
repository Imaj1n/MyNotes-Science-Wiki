---
id: algoritma-shor-01
vaultId: Quantum-Algorithm
folderPath: Quantum-Algorithm
title: Algoritma-Shor-01
tags: [catatan]
updatedAt: "2027-01-02T16:30:30.849Z"
---

# Algoritma Shor

$$
f(x) = a^x \pmod N
$$

misal ambil $N = 21$ : pilih angka acak contohnya $a = 8$ sehingga

$$
f(x) = 8^x \pmod{21}
$$

$$
x = 0 \rightarrow f(0) = 8^0 \pmod{21} = 1
$$

$$
x = 1 \rightarrow f(1) = 8^1 \pmod{21} = 8
$$

$$
x = 2 \rightarrow f(2) = 8^2 \pmod{21} = 1 \leftarrow a^r \pmod N = 1 \quad (r = 2)
$$

$$
x = 3 \rightarrow f(3) = 8^3 \pmod{21} = 8
$$

artinya $a^r \pmod N = 1$ atau $a^r - 1 \pmod N = 0$

$$
(a^r - 1) \pmod N = 0
$$

$$
(a^{\frac{r}{2}} + 1)(a^{\frac{r}{2}} - 1) \pmod N = 0
$$

pasti mengandung faktor prima dari $N$

$$
(8^{\frac{2}{2}} + 1)(8^{\frac{2}{2}} - 1) \pmod{21} = 0
$$

$$
7 \cdot 9 \pmod{21} = 0
$$

jika $(X \cdot Y) \pmod Z = 0$ maka $XY = kZ$ dengan $k$ bilangan bulat sehingga

$\text{FPB}(X, Z)$ & $\text{FPB}(Y, Z)$ adalah kelipatan dari $N$

$$
\text{FPB}(7, 21) = 7, \quad \text{FPB}(9, 21) = 3
$$

Kemudian masalah diatas akan kompleks jika $N$ angka yang sangat besar. Oleh karena itu, dikembangkan Algoritma Shor. Sebelum itu, perlu mengetahui beberapa sifat operasi matematika di dalam kuantum ini :

$$
\vert{}\psi_2\rangle = U \vert{}\psi_1\rangle
$$

$$
U^\dagger \vert{}\psi_2\rangle = U^\dagger U \vert{}\psi_1\rangle = \vert{}\psi_1\rangle
$$

bentuk ini memberikan makna bahwa proses transformasi uniter bersifat reversible, sedangkan dalam fungsi $f(x) = a^x \pmod N$ bersifat many to one (satu $f(x)$ memiliki banyak nilai $x$ yang berbeda) sehingga jika dipakai nanti :

$$
\begin{aligned} \vert{}x_1\rangle &\searrow \\ \vert{}x_2\rangle &\rightarrow \vert{}f(x)\rangle \\ \vert{}x_3\rangle &\nearrow \end{aligned}
$$

Hal ini tidak sesuai dengan proses transformasi uniter diatas, sehingga digunakan bentuk dimana :

$$
U_f (\vert{}x\rangle \vert{}y\rangle) = \vert{}x\rangle \vert{}y \oplus f(x)\rangle
$$

proses diatas jika diinverskan :

$$
U_f \vert{}x\rangle \vert{}y \oplus f(x)\rangle = \vert{}x\rangle \vert{}(y \oplus f(x)) \oplus f(x)\rangle
$$

$$
= \vert{}x\rangle \vert{}y \oplus (f(x) \oplus f(x))\rangle
$$

Sifat XOR : $(A \oplus B) \oplus B = A$

$$
= \vert{}x\rangle \vert{}y\rangle
$$

sehingga sifat $U_f^2 = I$

Kemudian sekarang masuk proses Algoritma Shor-nya :

1. preparasi $\vert{}\psi\rangle = \vert{}0\rangle^{\otimes n} \vert{}0\rangle^{\otimes m}$

   * $n\text{ qubit}$ (Register 1)
   * $m\text{ qubit}$ (Register 2)

kita ingin mensuperposisikan keadaan ground awal di register 1 :

$$
(H^{\otimes n} \otimes \mathbb{I}) \vert{}\psi\rangle = \vert{}\psi_1\rangle
$$

$$
\vert{}\psi_1\rangle = (H^{\otimes n} \vert{}0\rangle^{\otimes n}) \vert{}0\rangle^{\otimes m}
$$

Ketahui bahwa $H\vert{}0\rangle = \frac{1}{\sqrt{2}}(\vert{}0\rangle + \vert{}1\rangle)$

$$
= \frac{1}{\sqrt{2^n}} ((\vert{}0\rangle + \vert{}1\rangle)(\vert{}0\rangle + \vert{}1\rangle)\dots) \vert{}0\rangle^{\otimes m}
$$

$$
= \frac{1}{\sqrt{2^n}} ((\vert{}00\rangle + \vert{}01\rangle + \vert{}10\rangle + \vert{}11\rangle)(\vert{}0\rangle + \vert{}1\rangle)(\vert{}0\rangle + \vert{}1\rangle)\dots) \vert{}0\rangle^{\otimes m}
$$

$$
= \frac{1}{\sqrt{2^n}} ((\vert{}000\rangle + \vert{}001\rangle + \vert{}010\rangle + \vert{}011\rangle + \vert{}100\rangle + \vert{}101\rangle + \vert{}110\rangle + \vert{}111\rangle)(\vert{}0\rangle + \vert{}1\rangle)\dots) \vert{}0\rangle^{\otimes m}
$$

bentuk qubit yang bersuperposisi ini membentuk struktur bilangan biner dan bisa dinyatakan dalam desimal :

$$
\vert{}\psi_1\rangle = \frac{1}{\sqrt{2^n}} (\vert{}0\rangle + \vert{}1\rangle + \vert{}2\rangle + \dots + \vert{}2^n - 1\rangle) \vert{}0\rangle^{\otimes m}
$$

misal $Q = 2^n$

$$
\vert{}\psi_1\rangle = \frac{1}{\sqrt{Q}} \left(\sum_{x=0}^{Q-1} \vert{}x\rangle\right) \vert{}0\rangle^{\otimes m}
$$

$$
\vert{}\psi_1\rangle = \frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} \vert{}x\rangle \vert{}0\rangle^{\otimes m}
$$

$$
U_f \vert{}\psi_1\rangle = \vert{}\psi_2\rangle = \frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} (U_f \vert{}x\rangle \vert{}0\rangle^{\otimes m})
$$

menggunakan operasi pada bitwise :

$$
U_f \vert{}x\rangle \vert{}y_1 y_2 y_3 \dots y_m\rangle = \vert{}x\rangle \vert{}(y_1 \oplus b_1)(y_2 \oplus b_2)\dots (y_m \oplus b_m)\rangle
$$

dan $y_1 = y_2 = y_3 = \dots = y_m = 0$

$$
U_f \vert{}x\rangle \vert{}000\dots 0\rangle = \vert{}x\rangle \vert{}(0 \oplus b_1)(0 \oplus b_2)\dots (0 \oplus b_m)\rangle
$$

$$
= \vert{}x\rangle \vert{}b_1 b_2 b_3 \dots b_m\rangle
$$

$$
= \underbrace{\vert{}x\rangle}_{\text{desimal}} \underbrace{\vert{}f(x)\rangle}_{\text{bit}}
$$

### Halaman 5

Sehingga :

$$
\vert{}\psi_2\rangle = \frac{1}{\sqrt{Q}} \sum_{x=0}^{Q-1} \vert{}x\rangle \vert{}f(x)\rangle
$$

$$
f(x) = a^x \pmod N
$$

Dalam contoh awal kita tadi :

$N = 21$

$$
f(0) = 1 \quad f(3) = 8 \quad f(6) = 1
$$

$$
f(1) = 8 \quad f(4) = 1 \quad f(7) = 8
$$

$$
f(2) = 1 \quad f(5) = 8
$$

sehingga :

$$
\vert{}\psi_2\rangle = \frac{1}{\sqrt{Q}} (\vert{}0\rangle \vert{}f(0)\rangle + \vert{}1\rangle \vert{}f(1)\rangle + \vert{}2\rangle \vert{}f(2)\rangle + \vert{}3\rangle \vert{}f(3)\rangle + \dots)
$$

$$
= \frac{1}{\sqrt{Q}} (\vert{}0\rangle \vert{}1\rangle + \vert{}1\rangle \vert{}8\rangle + \vert{}2\rangle \vert{}1\rangle + \vert{}3\rangle \vert{}8\rangle + \dots)
$$

$$
= \frac{1}{\sqrt{Q}} ((\vert{}0\rangle + \vert{}2\rangle + \vert{}4\rangle + \dots)\vert{}1\rangle + (\vert{}1\rangle + \vert{}3\rangle + \vert{}5\rangle + \dots)\vert{}8\rangle)
$$

terapkan $\mathbb{I} \otimes \vert{}1\rangle\langle 1\vert{}$ sehingga :

$$
\vert{}\psi_3\rangle = (\mathbb{I} \otimes \vert{}1\rangle\langle 1\vert{}) \vert{}\psi_2\rangle
$$

$$
= \frac{1}{\sqrt{Q}} (\vert{}0\rangle + \vert{}2\rangle + \vert{}4\rangle + \dots)\vert{}1\rangle \quad \text{atau}
$$

$$
\vert{}\psi_3\rangle = \frac{1}{\sqrt{Q}} \sum_{j=0}^{Q'-1} \vert{}x_0 + j r\rangle \vert{}y_0\rangle
$$

$$
= \vert{}0 + 2j\rangle \vert{}1\rangle \quad \text{dengan } Q'\text{ ?}
$$

Gunakan syarat normalisasi ke $\vert{}\psi_3\rangle$ :

$$
\langle \psi_3 \vert{} \psi_3 \rangle = \frac{1}{Q} \sum_{p=0}^{Q'-1} \sum_{q=0}^{Q'-1} \langle 2p \vert{} 2q \rangle \langle 1 \vert{} 1 \rangle
$$

$$
= \frac{1}{Q} \sum_{p=0}^{Q'-1} \sum_{q=0}^{Q'-1} \delta_{pq} = \frac{1}{Q} (Q') = \frac{Q'}{Q}
$$

(Oleh karena itu $\vert{}\psi_3\rangle$ belum ternormalisasi)

hasil normalisasi $\vert{}\psi_3\rangle$ adalah :

$$
\vert{}\psi_4\rangle = \frac{\vert{}\psi_3\rangle}{\sqrt{\langle \psi_3 \vert{} \psi_3 \rangle}} = \frac{\frac{1}{\sqrt{Q}} \sum_{j=0}^{Q'-1} \vert{}2j\rangle \vert{}1\rangle}{\sqrt{\frac{Q'}{Q}}}
$$

$$
\vert{}\psi_4\rangle = \frac{1}{\sqrt{Q'}} \sum_{j=0}^{Q'-1} \vert{}2j\rangle \vert{}1\rangle
$$

atau dalam bentuk umumnya :

$$
\vert{}\psi_4\rangle = \frac{1}{\sqrt{Q'}} \sum_{j=0}^{Q'-1} \vert{}x_0 + j r\rangle \vert{}y_0\rangle
$$

Kemudian lakukan QFT (Quantum Fourier Transform) dengan definisi :

$$
\mathcal{F}\vert{}a\rangle_{\text{dimensi } 2^n} = \frac{1}{\sqrt{2^n}} \sum_{p=0}^{2^n - 1} e^{\frac{2\pi i a p}{2^n}} \vert{}p\rangle
$$

$$
\mathcal{F}\vert{}x\rangle = \frac{1}{\sqrt{K}} \sum_{p=0}^{K-1} e^{\frac{2\pi i x p}{K}} \vert{}p\rangle
$$

dengan $K = 2^n$ sehingga QFT pada register 1 :

$$
\vert{}\psi_5\rangle = (\mathcal{F} \otimes \mathbb{I}) \vert{}\psi_4\rangle = \frac{1}{\sqrt{Q'}} \sum_{j=0}^{Q'-1} \mathcal{F}\vert{}x_0 + j r\rangle \vert{}y_0\rangle
$$

$$
= \frac{1}{\sqrt{K Q'}} \sum_{j=0}^{Q'-1} \sum_{l=0}^{K-1} e^{\frac{2\pi i (x_0 + j r) l}{K}} \vert{}l\rangle \vert{}y_0\rangle
$$

$$
= \frac{1}{\sqrt{K Q'}} \sum_{l=0}^{K-1} e^{\frac{2\pi i x_0 l}{K}} \left(\sum_{j=0}^{Q'-1} \left(e^{\frac{2\pi i r l}{K}}\right)^j\right) \vert{}l\rangle \vert{}y_0\rangle
$$

Kemudian ekstrak amplitudo register 1 :

$$
\vert{}\psi_6\rangle = (\mathbb{I} \otimes \langle y_0\vert{}) \vert{}\psi_5\rangle
$$

$$
= \frac{1}{\sqrt{K Q'}} \sum_{l=0}^{K-1} e^{\frac{2\pi i x_0 l}{K}} \left(\sum_{j=0}^{Q'-1} \left(e^{\frac{2\pi i r l}{K}}\right)^j\right) \vert{}l\rangle
$$

sehingga probabilitas di keadaan $l$ tertentu adalah :

$$
P(l) = \left\vert{} \frac{1}{\sqrt{K Q'}} \sum_{j=0}^{Q'-1} \left(e^{\frac{2\pi i r l}{K}}\right)^j \right\vert{}^2
$$

$$
P(l) = \left(\frac{1}{\sqrt{K Q'}} e^{\frac{2\pi i x_0 l}{K}} \sum_{j=0}^{Q'-1} \left(e^{\frac{2\pi i r l}{K}}\right)^j\right) \left(\frac{1}{\sqrt{K Q'}} e^{-\frac{2\pi i x_0 l}{K}} \sum_{j'=0}^{Q'-1} \left(e^{-\frac{2\pi i r l}{K}}\right)^{j'}\right)
$$

$$
= \frac{1}{K Q'} \left\vert{} \sum_{j=0}^{Q'-1} \left(e^{\frac{2\pi i r l}{K}}\right)^j \right\vert{}^2
$$

misalkan $\theta = \frac{r l}{K}$

$$
\sum_{j=0}^{Q'-1} (e^{2\pi i \theta})^j = \frac{1 - e^{2\pi i Q' \theta}}{1 - e^{2\pi i \theta}}
$$

$$
= \frac{e^{\pi i Q' \theta} \left(\frac{e^{-\pi i Q' \theta} - e^{\pi i Q' \theta}}{-2i}\right)}{e^{\pi i \theta} \left(\frac{e^{-\pi i \theta} - e^{\pi i \theta}}{-2i}\right)} = \frac{e^{\pi i Q' \theta} \sin(\pi Q' \theta)}{e^{\pi i \theta} \sin(\pi \theta)}
$$

$$
\left\vert{}\sum_{j=0}^{Q'-1} (e^{2\pi i \theta})^j\right\vert{}^2 = \frac{\sin^2(\pi Q' \theta)}{\sin^2(\pi \theta)}
$$

sehingga :

$$
P(l) = \frac{1}{K Q'} \frac{\sin^2(\pi Q' \theta)}{\sin^2(\pi \theta)}
$$

fungsi diatas adalah fungsi yang berosilasi sangat cepat dengan banyak puncak lokal dan lembah. Karena sistem kuantum dirancang agar interferensi destruktif mematikan hampir semua daerah di luar puncak, nilai integer $y$ yang berhasil terukur di detektor dengan probabilitas sangat tinggi yaitu di dekat titik stasioner maksimum

$$
\frac{dP}{dy} = 0 \quad \left(\text{atau } \frac{dP}{d\theta} = 0\right)
$$

Titik stasioner dengan nilai maksimum global terjadi tepat ketika pembilang dan penyebut sama-sama mendekati nol:

$$
\theta = \frac{r y}{2^n} \to k \quad (k \in \mathbb{Z})
$$

Dengan aturan L'Hôpital:

$$
\lim_{\theta \to k} \frac{\sin(\pi M \theta)}{\sin(\pi \theta)} = \lim_{\theta \to k} \frac{\pi M \cos(\pi M \theta)}{\pi \cos(\pi \theta)} = M \cdot (-1)^{k(M-1)}
$$

Sehingga nilai puncaknya melonjak menjadi $P_{\text{peak}} \approx \frac{M^2}{M \cdot 2^n} = \frac{M}{2^n} \approx \frac{1}{r}$.  Kemudian nilai $y$ saat stasioner adalah.

$$
y_{\text{stasioner}} = k \frac{2^n}{r}
$$

$$
\frac{y}{2^n} \approx \frac{k}{r}
$$

Menemukan posisi titik stasioner adalah langkah analitis untuk membuktikan bahwa rasio hasil ukur terhadap ukuran register ($\frac{y}{2^n}$) merupakan estimasi terbaik dari pecahan rasional $\frac{k}{r}$.

### 3. Mengukur Lebar Puncak untuk Menjamin Teorema Legendre

Selain titik puncak, mencari titik stasioner minimum pertama (titik nol pertama di kanan dan kiri puncak) digunakan untuk menentukan **lebar puncak**:

$$
\sin(\pi M \theta) = 0 \implies \pi M \Delta \theta = \pi \implies \Delta \theta = \frac{1}{M}
$$

Dalam koordinat basis pengukuran $y$:

$$
\Delta y = \frac{2^n}{r} \Delta \theta \approx \frac{2^n}{r} \cdot \frac{r}{2^n} \approx 1
$$

Analisis titik stasioner ini membuktikan bahwa:

* Puncak probabilitas terkonsentrasi sangat sempit ($\Delta y \approx 1$).
* Jarak simpangan pengukuran integer $y$ dari posisi stasioner ideal $y_k$ memenuhi $\vert{}y - y_k\vert{} \le \frac{1}{2}$.
* Simpangan tersebut langsung menjamin batas error aproksimasi:

  $$
  \left\vert{} \frac{y}{2^n} - \frac{k}{r} \right\vert{} \le \frac{1}{2 \cdot 2^n} \le \frac{1}{2r^2}
  $$

  yang merupakan syarat mutlak agar Teorema Pecahan Berlanjut Legendre bekerja.

  Catatan notasi: pada dokumen tulis tangan asli digunakan simbol $G = 2^n$ dan $G'$, yang bersesuaian langsung dengan $Q = 2^n$ dan $Q'$ pada bagian sebelumnya.

Bentuk fungsi $P(l)$ di atas memberikan puncak-puncak tajam di setiap nilai $\theta = 0, 1, 2, \dots$ ($\theta =$ bilangan bulat), dengan osilasi kecil di antara puncak-puncak utama tersebut. Lebar dan tinggi puncak ditentukan oleh $2^n$ (atau $n$, jumlah qubit register 1).

![image](docs/assets/Quantum-Algorithm/shor-01-a.png)

Sehingga titik stasioner (puncak utama) terjadi ketika:

$$
l_k = \theta \frac{2^n}{r} \rightarrow \frac{l_k}{2^n} = \frac{\theta}{r}
$$

Namun saat pengukuran register 1, kita mengatur sistem sedemikian rupa sehingga memberikan kemungkinan yang pasti untuk mendapatkan pecahan $\frac{\theta}{r}$ dari nilai $\frac{l_k}{2^n}$ di sekitar puncak-puncak utama tersebut.

> [!note] Catatan
> #### Lemma 1
>
> Bilangan bulat $l$ hasil pengukuran yang berada paling dekat dengan titik puncak $l_k$ memiliki hubungan:
>
> $$
> \vert{}l - l_k\vert{} \le \frac{1}{2}
> $$
>
> *(Wilayah* $\vert{}l - l_k\vert{} \le \frac{1}{2}$ *berada tepat di daerah puncak utama di sekitar* $l_k$*.)*

![image](docs/assets/Quantum-Algorithm/shor-01-b.png)

Dengan membagi kedua ruas pada Lemma 1 dengan $2^n$, diperoleh:

$$
\left\vert{}\frac{l}{2^n} - \frac{l_k}{2^n}\right\vert{} \le \frac{1}{2 \cdot 2^n}
$$

$$
\left\vert{}\frac{l}{2^n} - \frac{\theta}{r}\right\vert{} \le \frac{1}{2 \cdot 2^n}
$$

Untuk menyederhanakan pecahan $\frac{l}{2^n}$ ini, kita perlu menggunakan algoritma klasik **Continued Fraction** (pecahan berlanjut):

$$
\frac{l}{2^n} = a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \dots + \cfrac{1}{a_{n-1} + \frac{1}{a_n}}}} = [a_0, a_1, a_2, \dots, a_{n-1}, a_n]
$$

Dan beberapa kandidat pecahan (konvergen) terdekat dengan $\frac{l}{2^n}$ adalah:

$$
\frac{P_0}{Q_0} = \frac{a_0}{1} \rightarrow [a_0]
$$

$$
\frac{P_1}{Q_1} = a_0 + \frac{1}{a_1} \rightarrow [a_0, a_1]
$$

$$
\frac{P_2}{Q_2} = a_0 + \cfrac{1}{a_1 + \frac{1}{a_2}} \rightarrow [a_0, a_1, a_2]
$$

$$
\vdots
$$

$$
\frac{P_m}{Q_m} = [a_0, a_1, a_2, \dots, a_m]
$$

$$
\vdots
$$

Jika suatu konvergen memenuhi:

$$
\left\vert{}\frac{P_m}{Q_m} - \frac{\theta}{r}\right\vert{} \le \frac{1}{2 \cdot 2^n}
$$

maka $Q_m = r$, sehingga nilai $r$ ini akan dievaluasikan kembali ke:

$$
(a^{\frac{r}{2}} + 1)(a^{\frac{r}{2}} - 1) \bmod N = 0
$$

dan faktor prima dicari melalui:

$$
\text{FPB}\!\left(\left(a^{\frac{r}{2}} \pm 1\right), N\right)
$$

Kemudian untuk masalah penentuan ukuran register 1: diperlukan percobaan beberapa kali proses di atas sehingga didapatkan probabilitas sukses yang cukup, lalu membandingkan probabilitas sukses ini terhadap variasi ukuran qubit register 1 lainnya.

*(Dari persamaan probabilitas* $P = \frac{1}{K G'} \frac{\sin^2(\pi G' \theta)}{\sin^2(\pi \theta)}$*, diperoleh nilai* $\frac{l_k}{2^n}$ *sebagai pendekatan dari* $\frac{\theta}{r}$*.)*


```glossary
# Continued Fractions | pecahan berlanjut
berikut adalah bentuk umum dari continued fraction

$$
x = a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{a_3 + \dots + \cfrac{1}{a_{n-1} + \frac{1}{a_n}}}}} = [a_0, a_1, a_2, \dots, a_n]
$$

Pecahan $x$ dapat dinyatakan dalam barisan konvergen $\frac{P_k}{Q_k}$:

* Untuk $k = 0$:
  

  $$
  \frac{P_0}{Q_0} = \frac{a_0}{1} = [a_0] \implies \begin{cases} P_0 = a_0 \\ Q_0 = 1 \end{cases}
  $$

* Untuk $k = 1$:
  

  $$
  \frac{P_1}{Q_1} = a_0 + \frac{1}{a_1} = [a_0, a_1] = \frac{a_1 a_0 + 1}{a_1} \implies \begin{cases} P_1 = a_1 a_0 + 1 \\ Q_1 = a_1 \end{cases}
  $$

* Untuk $k = 2$:
  

  $$
  \begin{aligned} \frac{P_2}{Q_2} &= a_0 + \cfrac{1}{a_1 + \frac{1}{a_2}} = [a_0, a_1, a_2] \\ &= \frac{a_0\!\left(a_1 + \frac{1}{a_2}\right) + 1}{a_1 + \frac{1}{a_2}} = \frac{a_0(a_2 a_1 + 1) + a_2}{a_2 a_1 + 1} \\ &= \frac{a_2(a_0 a_1 + 1) + a_0}{a_2 a_1 + 1} = \frac{a_2 P_1 + P_0}{a_2 Q_1 + Q_0} \implies \begin{cases} P_2 = a_2 P_1 + P_0 \\ Q_2 = a_2 Q_1 + Q_0 \end{cases} \end{aligned}
  $$

### Continued Fractions 

* Untuk $k = 3$:
  

  $$
  \begin{aligned} \frac{P_3}{Q_3} &= a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \frac{1}{a_3}}} = \frac{a_0\!\left(a_1 + \frac{a_3}{a_2 a_3 + 1}\right) + 1}{a_1 + \frac{a_3}{a_3 a_2 + 1}} \\ &= \frac{a_0\big(a_1(a_2 a_3 + 1) + a_3\big) + (a_2 a_3 + 1)}{a_1(a_3 a_2 + 1) + a_3} \\ &= \frac{(a_2 a_3 + 1)(a_0 a_1 + 1) + a_0 a_3}{a_3(a_2 a_1 + 1) + a_1} \\ &= \frac{a_3\big(a_2(a_0 a_1 + 1) + a_0\big) + (a_0 a_1 + 1)}{a_3(a_2 a_1 + 1) + a_1} \\ &= \frac{a_3 P_2 + P_1}{a_3 Q_2 + Q_1} \end{aligned}
  $$

* Bentuk umum untuk $n \ge 2$:
  

  $$
  \frac{P_n}{Q_n} = \frac{a_n P_{n-1} + P_{n-2}}{a_n Q_{n-1} + Q_{n-2}}
  $$

Sehingga didapatkan **relasi rekursif** konvergen pecahan berlanjut:

$$
P_n = a_n P_{n-1} + P_{n-2}
$$

$$
Q_n = a_n Q_{n-1} + Q_{n-2}
$$
```
