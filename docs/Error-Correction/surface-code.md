---
id: surface-code
vaultId: Error-Correction
folderPath: Error-Correction
title: surface-code
tags: [surface-code]
updatedAt: "2027-01-02T16:31:11.838Z"
---

# Rotated Surface Code pada 9 Qubit

## 1. Fondasi Stabilizer Code: 3 Syarat, Komutasi, dan Dimensi $2^{n-r}$

### 1.1 Definisi Stabilizer Code (3 Syarat)

Untuk $n$ qubit fisik (dimensi ruang Hilbert total $2^n$), kita memilih $r$ buah operator Pauli $\{g_1, g_2, \dots, g_r\}$ yang memenuhi:

1. **Involutif:** $g_i^2 = I$ untuk semua $i$. Karena setiap operator Pauli juga Hermitian ($g_i^\dagger = g_i$) dan ber-*trace* nol (kecuali $I$), nilai eigennya hanya $+1$ dan $-1$ dengan multiplisitas sama besar ($2^{n-1}$ untuk masing-masing cabang).
2. **Saling komut:** $g_i g_j = g_j g_i$ (atau $[g_i, g_j] = 0$) untuk semua $i, j$.
3. **Saling independen:** tidak ada $g_i$ yang dapat ditulis sebagai hasil kali generator lainnya ($g_i \neq \pm \prod_{j \neq i} g_j^{a_j}$).

*Code space* $\mathcal{C}$ adalah himpunan semua vektor keadaan $\vert\psi\rangle$ yang memenuhi secara serentak:

$$
g_i \vert\psi\rangle = +\vert\psi\rangle \qquad \forall\, i \in \{1, \dots, r\}.
$$

### 1.2 Alasan Aljabar Syarat 2 ($g_i g_j = g_j g_i$)

Misalkan $\vert\psi\rangle \in \mathcal{C}$, sehingga $g_1\vert\psi\rangle = \vert\psi\rangle$ dan $g_2\vert\psi\rangle = \vert\psi\rangle$. Jika keduanya tidak komut (antikomut: $g_1 g_2 = -g_2 g_1$), maka:

$$
\vert\psi\rangle = g_1 (g_2 \vert\psi\rangle) = (g_1 g_2)\vert\psi\rangle = -(g_2 g_1)\vert\psi\rangle = -g_2 (g_1 \vert\psi\rangle) = -\vert\psi\rangle \implies 2\vert\psi\rangle = 0 \implies \vert\psi\rangle = 0.
$$

Artinya tidak ada vektor tak-nol di dalam $\mathcal{C}$.

Untuk sepasang operator murni tipe $Z$ dan murni tipe $X$, yaitu $g_1 = \prod_{i \in A} Z_i$ dan $g_2 = \prod_{j \in B} X_j$, berlaku $Z_i X_i = -X_i Z_i$ pada setiap indeks yang beririsan dan $Z_i X_j = X_j Z_i$ untuk $i \neq j$. Setiap indeks dalam irisan $A \cap B$ menyumbang satu faktor $(-1)$, sehingga:

$$
g_1 g_2 = (-1)^{\vert A \cap B\vert}\, g_2 g_1.
$$

Dengan demikian, syarat 2 untuk pasangan operator tipe $Z$ dan tipe $X$ ekivalen dengan: **$\vert A \cap B\vert$ genap**.

### 1.3 Makna $r = n - k$ dan Dimensi Ruang Kode

- $n$ adalah jumlah qubit fisik, sehingga dimensi ruang Hilbert total adalah $2^n$. (Untuk $n = 9$: $2^9 = 512$.)
- $k$ adalah jumlah qubit logis yang ingin disimpan, sehingga ruang kode $\mathcal{C}$ harus berdimensi $2^k$ (direntang oleh $\vert 0_L\rangle$ dan $\vert 1_L\rangle$ saat $k = 1$, sehingga $2^1 = 2$).

Untuk setiap generator stabilizer independen $g_i$, didefinisikan proyektor ke cabang nilai eigen $+1$:

$$
\Pi_i \equiv \frac{I + g_i}{2}.
$$

Dari $g_i^2 = I$ dan $g_i^\dagger = g_i$, proyektor ini bersifat idempoten ($\Pi_i^2 = \frac{I + 2g_i + g_i^2}{4} = \frac{2I + 2g_i}{4} = \Pi_i$) dan Hermitian ($\Pi_i^\dagger = \Pi_i$). Penerapan $\Pi_i$ membuang cabang nilai eigen $-1$ dan hanya menyisakan cabang $+1$, sehingga **memotong dimensi ruang menjadi setengahnya**.

Jika kita menerapkan $r$ generator independen secara berurutan (karena saling komut, urutan perkaliannya bebas), dimensi ruang yang tersisa adalah:

$$
\dim(\mathcal{C}) = \operatorname{Tr}\!\left(\prod_{i=1}^{r} \Pi_i\right) = \frac{2^n}{2^r} = 2^{n - r}.
$$

Agar dimensi ruang kode tepat $2^k$:

$$
2^{n - r} = 2^k \implies n - r = k \implies r = n - k.
$$

Untuk $n = 9$ dan $k = 1$, kita membutuhkan tepat **$r = 9 - 1 = 8$ generator stabilizer independen**.

---

## 2. Shor Code vs. Rotated Surface Code ($n = 9, k = 1 \implies r = 8$)

Tidak ada aturan yang memaksa surface code "dibentuk dari" Shor code. Keduanya hanyalah **dua pilihan berbeda** untuk himpunan 8 operator Pauli $\{g_1, \dots, g_8\}$ pada 9 qubit yang sama-sama memenuhi syarat 1, 2, dan 3.

| Indeks | Pilihan 1 — Shor Code            | Bobot | Pilihan 2 — Rotated Surface Code ($d = 3$)  | Bobot |
| :----: | :-------------------------------- | :---: | :--------------------------------------------- | :---: |
|   1   | $g_1 = Z_1 Z_2$                 |   2   | $s_1 = Z_1 Z_2 Z_4 Z_5$ (plaket kiri-atas)   |   4   |
|   2   | $g_2 = Z_2 Z_3$                 |   2   | $s_2 = Z_5 Z_6 Z_8 Z_9$ (plaket kanan-bawah) |   4   |
|   3   | $g_3 = Z_4 Z_5$                 |   2   | $s_3 = Z_2 Z_3$ (batas atas)                 |   2   |
|   4   | $g_4 = Z_5 Z_6$                 |   2   | $s_4 = Z_7 Z_8$ (batas bawah)                |   2   |
|   5   | $g_5 = Z_7 Z_8$                 |   2   | $s_5 = X_2 X_3 X_5 X_6$ (plaket kanan-atas)  |   4   |
|   6   | $g_6 = Z_8 Z_9$                 |   2   | $s_6 = X_4 X_5 X_7 X_8$ (plaket kiri-bawah)  |   4   |
|   7   | $g_7 = X_1 X_2 X_3 X_4 X_5 X_6$ |   6   | $s_7 = X_1 X_4$ (batas kiri)                 |   2   |
|   8   | $g_8 = X_4 X_5 X_6 X_7 X_8 X_9$ |   6   | $s_8 = X_6 X_9$ (batas kanan)                |   2   |

Indeks qubit $\{1, 2, \dots, 9\}$ pada Pilihan 2 hanyalah pelabelan pada kisi $3 \times 3$:

$$
\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{pmatrix}
$$

sehingga setiap $s_i$ hanya melibatkan qubit-qubit yang bertetangga di kisi tersebut.

**Verifikasi cepat ketiga syarat pada Rotated Surface Code ($d = 3$):**

- **Syarat 1 ($s_i^2 = I$):** terpenuhi oleh semua operator Pauli.
- **Syarat 2 (komut):** setiap pasangan $s_Z$ dan $s_X$ memiliki irisan berukuran $0$ atau $2$ (genap). Misalnya:
  - $\vert\{1,2,4,5\} \cap \{2,3,5,6\}\vert = \vert\{2,5\}\vert = 2$ (genap)
  - $\vert\{1,2,4,5\} \cap \{4,5,7,8\}\vert = \vert\{4,5\}\vert = 2$ (genap)
  - $\vert\{1,2,4,5\} \cap \{1,4\}\vert = \vert\{1,4\}\vert = 2$ (genap)
  - $\vert\{5,6,8,9\} \cap \{2,3,5,6\}\vert = \vert\{5,6\}\vert = 2$ (genap)
  - $\vert\{5,6,8,9\} \cap \{4,5,7,8\}\vert = \vert\{5,8\}\vert = 2$ (genap)
  - $\vert\{5,6,8,9\} \cap \{6,9\}\vert = \vert\{6,9\}\vert = 2$ (genap)
  - $\vert\{2,3\} \cap \{2,3,5,6\}\vert = \vert\{2,3\}\vert = 2$ (genap)
  - $\vert\{7,8\} \cap \{4,5,7,8\}\vert = \vert\{7,8\}\vert = 2$ (genap)
- **Syarat 3 (independen):** Sekumpulan generator $\{g_1, g_2, \dots, g_r\}$ disebut **saling independen** jika **tidak ada satu pun generator yang merupakan "duplikat" atau hasil kali dari generator lainnya**.
  Secara aljabar, dengan pangkat $a_i \in \{0, 1\}$ (artinya $g_i$ tidak ikut dikalikan jika $a_i = 0$, dan ikut dikalikan jika $a_i = 1$), persamaan:
$$
g_1^{a_1} g_2^{a_2} \cdots g_r^{a_r} = \pm I
$$ 
dan semua solusi $a_1 = a_2 = ... = a_r = 0$ sehingga semua bentuk generator 
diatas saling independen.

> [!calc] Rincian Perhitungan
> Mari kita bangun dari kasus paling kecil ($r = 3$) sebelum memakai bentuk umum untuk $r$ generator.
> ### 1. Kasus Paling Kecil ($r = 3$) dan Aturan Dasar
>
> Misalkan kita punya tiga operator Pauli $g_1, g_2, g_3$ yang sudah memenuhi dua aturan:
>
> * $g_i^2 = I$ untuk setiap $i \in \{1, 2, 3\}$,
> * $g_i g_j = g_j g_i$ untuk setiap pasangan $i, j$.
>
> Keadaan kode $\vert\psi\rangle$ didefinisikan sebagai vektor tak-nol yang memenuhi tiga persamaan serentak:
>
> $$g_1\vert\psi\rangle = +\vert\psi\rangle, \qquad g_2\vert\psi\rangle = +\vert\psi\rangle, \qquad g_3\vert\psi\rangle = +\vert\psi\rangle.$$
>
> ---
>
> ### 2. Aksi Aljabar Ketika Satu Generator Bergantung pada Yang Lain
>
> Andaikan $g_3$ ternyata sama dengan hasil kali $g_1$ dan $g_2$:
>
> $$g_3 = g_1 g_2.$$
>
> Akibatnya, syarat ketiga sudah otomatis terpenuhi dari dua syarat pertama:
>
> $$g_3\vert\psi\rangle = (g_1 g_2)\vert\psi\rangle = g_1(g_2\vert\psi\rangle) = g_1\vert\psi\rangle = +\vert\psi\rangle.$$
>
> Sekarang kalikan kedua ruas $g_3 = g_1 g_2$ dengan $g_3$ dari kiri:
>
> $$g_3 g_3 = g_3 g_1 g_2.$$
>
> Gunakan $g_3^2 = I$ di ruas kiri, dan sifat komut $g_3 g_1 g_2 = g_1 g_2 g_3$ di ruas kanan:
>
> $$I = g_1 g_2 g_3.$$
>
> Jika hubungan awalnya bertanda negatif ($g_3 = -g_1 g_2$), perkalian dengan $g_3$ dari kiri menghasilkan:
>
> $$I = -g_1 g_2 g_3 \implies g_1 g_2 g_3 = -I.$$
>
> Pada keadaan kode $\vert\psi\rangle$, hasil $-I$ juga meruntuhkan ruang kode karena:
>
> $$(g_1 g_2 g_3)\vert\psi\rangle = -I\vert\psi\rangle \implies (+1)(+1)(+1)\vert\psi\rangle = -\vert\psi\rangle \implies \vert\psi\rangle = -\vert\psi\rangle \implies \vert\psi\rangle = 0.$$
>
> ---
>
> ### 3. Mengapa Pangkat Hanya $\{0, 1\}$ dan Mengapa $a_1$ Tidak Boleh Dikunci di $1$
>
> Untuk menuliskan apakah suatu generator $g_i$ ikut dikalikan atau tidak, kita perkenalkan pangkat $a_i \in \{0, 1\}$:
>
> * $g_i^0 = I$ (tidak ikut dikalikan),
> * $g_i^1 = g_i$ (ikut dikalikan satu kali).
>
> Pangkat yang lebih tinggi tidak diperlukan karena sifat $g_i^2 = I$ membuat setiap kemunculan ganda hilang kembali ke $I$ ($g_i^2 = g_i^0$, $g_i^3 = g_i^2 g_i = g_i^1$, dan seterusnya).
>
> Sekarang perhatikan apa yang terjadi jika kita **mengunci $a_1 = 1$**, yaitu hanya menguji:
>
> $$g_1^1 g_2^{a_2} g_3^{a_3} = \pm I.$$
>
> Uji pada tiga operator Pauli berikut:
>
> $$g_1 = Z_1, \qquad g_2 = Z_2, \qquad g_3 = Z_2.$$
>
> Jelas $g_2$ dan $g_3$ sama persis. Cek seluruh empat kemungkinan $(a_2, a_3)$ pada bentuk terkunci:
>
> * $(a_2, a_3) = (0, 0) \implies Z_1 \cdot I \cdot I = Z_1 \neq \pm I$,
> * $(a_2, a_3) = (1, 0) \implies Z_1 \cdot Z_2 \cdot I = Z_1 Z_2 \neq \pm I$,
> * $(a_2, a_3) = (0, 1) \implies Z_1 \cdot I \cdot Z_2 = Z_1 Z_2 \neq \pm I$,
> * $(a_2, a_3) = (1, 1) \implies Z_1 \cdot Z_2 \cdot Z_2 = Z_1 Z_2^2 = Z_1 \neq \pm I$.
>
> Keempatnya gagal mendeteksi bahwa $g_2 = g_3$, karena operator $Z_1$ dari $g_1^1$ tidak pernah bisa dihilangkan oleh perkalian $Z_2$.
>
> ---
>
> ### 4. Membuka Semua Pangkat, Arah Sebaliknya, dan Perluasan ke $r$ Generator
>
> Sekarang biarkan ketiga pangkat $a_1, a_2, a_3 \in \{0, 1\}$ bebas:
>
> $$g_1^{a_1} g_2^{a_2} g_3^{a_3} = \pm I.$$
>
> Pada contoh $g_1 = Z_1, g_2 = Z_2, g_3 = Z_2$, kombinasi $(a_1, a_2, a_3) = (0, 1, 1)$ langsung tertangkap:
>
> $$g_1^0 g_2^1 g_3^1 = I \cdot Z_2 \cdot Z_2 = Z_2^2 = I.$$
>
> Arah sebaliknya juga selalu berlaku: setiap kali muncul solusi selain $(0, 0, 0)$, pasti ada minimal satu pangkat bernilai $1$ (misalkan $a_k = 1$). Dengan menarik $g_k$ menggunakan sifat komut lalu mengalikan kedua ruas dengan $g_k$ (karena $g_k^2 = I$):
>
> * dari $(0, 1, 1)$: $g_2 g_3 = I \implies g_2^2 g_3 = g_2 \implies g_3 = g_2$,
> * dari $(1, 1, 1)$: $g_1 g_2 g_3 = \pm I \implies g_1 g_2 g_3^2 = \pm g_3 \implies g_3 = \pm g_1 g_2$.
>
> Pola yang sama pada $r$ buah generator $\{g_1, g_2, \dots, g_r\}$ kemudian ditulis sebagai satu syarat uji:
>
> $$g_1^{a_1} g_2^{a_2} \cdots g_r^{a_r} = \pm I, \qquad a_i \in \{0, 1\}.$$
>
> * $g_1, \dots, g_r$: seluruh generator stabilizer yang sedang diuji serentak.
> * $a_i \in \{0, 1\}$: menentukan apakah $g_i$ tidak ikut ($0$) atau ikut dikalikan ($1$).
> * $\pm I$: kedua hasil terlarang ($+I$ menandakan ada generator yang duplikat dari yang lain; $-I$ menandakan duplikat bertanda negatif sekaligus memaksa $\vert\psi\rangle = 0$).
> * **Saling independen** berarti satu-satunya solusi persamaan di atas adalah $a_1 = a_2 = \dots = a_r = 0$.

**Perbedaan terukur dari kedua pilihan:**

- Pada **Shor code**, bobot maksimum operatornya adalah **6**.
- Pada **Rotated Surface Code**, bobot maksimum operatornya adalah **4** (dan tetap **4** ketika diperluas ke $n = d^2$ untuk $d = 5, 7, 9, \dots$).

---

## 3. Penurunan Matematis Lengkap Proyektor Shor Code (Sektor $X$ dan $Z_L = X^{\otimes 9}$)

> **Catatan konsistensi notasi:** Dengan basis kode $\vert 0_L\rangle = \vert +\rangle_B \vert +\rangle_B \vert +\rangle_B$ dan $\vert 1_L\rangle = \vert -\rangle_B \vert -\rangle_B \vert -\rangle_B$, di mana $\vert\pm\rangle_B = \frac{\vert 000\rangle \pm \vert 111\rangle}{\sqrt{2}}$, operator logis $Z_L = X^{\otimes 9}$ memiliki nilai eigen $+1$ pada $\vert 0_L\rangle$ dan $-1$ pada $\vert 1_L\rangle$, sedangkan $X_L = Z_1 Z_4 Z_7$ menukar $\vert +\rangle_B \leftrightarrow \vert -\rangle_B$. Perhatikan pula bahwa $(X_1 X_2 X_3)\, g_8 = X^{\otimes 9}$, sehingga $X_1 X_2 X_3$ dan $X^{\otimes 9}$ setara sebagai $Z_L$ modulo stabilizer $g_8$.

Kita tulis aksi ketiga operator terhadap tiga blok 3-qubit:

- $g_7 = (X_1 X_2 X_3)(X_4 X_5 X_6)$ membalik Blok 1 dan Blok 2.
- $g_8 = (X_4 X_5 X_6)(X_7 X_8 X_9)$ membalik Blok 2 dan Blok 3.
- $Z_L = X^{\otimes 9} = (X_1 X_2 X_3)(X_4 X_5 X_6)(X_7 X_8 X_9)$ membalik ketiga blok sekaligus.

(Dengan aturan $X\vert 0\rangle = \vert 1\rangle$, $X\vert 1\rangle = \vert 0\rangle$, dan $X^2 = I$.)

### Langkah A — Terapkan $\dfrac{I + g_7}{2}$ pada $\vert 000\,000\,000\rangle$

$$
g_7\vert 000\,000\,000\rangle = \vert 111\,111\,000\rangle
$$

sehingga:

$$
\vert\phi_1\rangle \equiv \frac{I + g_7}{2}\vert 000\,000\,000\rangle = \frac{1}{2}\big(\vert 000\,000\,000\rangle + \vert 111\,111\,000\rangle\big).
$$

### Langkah B — Terapkan $\dfrac{I + g_8}{2}$ pada $\vert\phi_1\rangle$

Hitung aksi $g_8$ pada masing-masing suku di $\vert\phi_1\rangle$:

- $g_8\vert 000\,000\,000\rangle = \vert 000\,111\,111\rangle$
- $g_8\vert 111\,111\,000\rangle = \vert 111\,000\,111\rangle$ *(Blok 2 berubah `111` $\to$ `000`, Blok 3 berubah `000` $\to$ `111`)*

Substitusikan ke $\vert\phi_2\rangle$:

$$
\begin{aligned}
\vert\phi_2\rangle \equiv \frac{I + g_8}{2}\vert\phi_1\rangle &= \frac{1}{4}\Big[\big(\vert 000\,000\,000\rangle + \vert 111\,111\,000\rangle\big) + \big(\vert 000\,111\,111\rangle + \vert 111\,000\,111\rangle\big)\Big] \\
&= \frac{1}{4}\big(\vert 000\,000\,000\rangle + \vert 111\,111\,000\rangle + \vert 000\,111\,111\rangle + \vert 111\,000\,111\rangle\big)\\
&=\frac{\vert 0_L\rangle + \vert 1_L\rangle}{\sqrt{2}}
\end{aligned}
$$

Perhatikan bahwa keempat suku ini seluruhnya memiliki **jumlah blok `111` genap** ($0, 2, 2, 2$). Karena itu proyektor $\frac{I + g_8}{2}\frac{I + g_7}{2}$ belum cukup untuk menghasilkan semua 8 suku.

### Langkah C — Terapkan $\dfrac{I + X^{\otimes 9}}{2}$ pada $\vert\phi_2\rangle$

Operator $X^{\otimes 9}$ membalik semua bit ($0 \leftrightarrow 1$) pada keempat suku di $\vert\phi_2\rangle$:

- $X^{\otimes 9}\vert 000\,000\,000\rangle = \vert 111\,111\,111\rangle$
- $X^{\otimes 9}\vert 111\,111\,000\rangle = \vert 000\,000\,111\rangle$
- $X^{\otimes 9}\vert 000\,111\,111\rangle = \vert 111\,000\,000\rangle$
- $X^{\otimes 9}\vert 111\,000\,111\rangle = \vert 000\,111\,000\rangle$

Keempat suku baru ini melengkapi semua **jumlah blok `111` ganjil** ($3, 1, 1, 1$). Gabungkan seluruhnya:

$$
\begin{aligned}
\vert\phi_3\rangle \equiv \frac{I + X^{\otimes 9}}{2}\vert\phi_2\rangle = \frac{1}{8}\Big(&\vert 000\,000\,000\rangle + \vert 111\,000\,000\rangle + \vert 000\,111\,000\rangle + \vert 000\,000\,111\rangle \\
&+ \vert 111\,111\,000\rangle + \vert 111\,000\,111\rangle + \vert 000\,111\,111\rangle + \vert 111\,111\,111\rangle\Big).
\end{aligned}
$$

### Langkah D — Normalisasi dan Pemfaktoran

Kedelapan suku saling ortogonal dengan amplitudo masing-masing $\frac{1}{8}$, sehingga:

$$
\langle\phi_3\vert\phi_3\rangle = 8 \times \left(\frac{1}{8}\right)^2 = \frac{1}{8} \implies \mathcal{N} = \frac{1}{2\sqrt{2}}.
$$

Bagi $\vert\phi_3\rangle$ dengan $\mathcal{N}$, sehingga tiap koefisien menjadi $\frac{1}{8} \div \frac{1}{2\sqrt{2}} = \frac{1}{2\sqrt{2}} = \left(\frac{1}{\sqrt{2}}\right)^3$:

$$
\begin{aligned}
\vert 0_L\rangle = \frac{1}{\mathcal{N}}\vert\phi_3\rangle &= \left(\frac{\vert 000\rangle + \vert 111\rangle}{\sqrt{2}}\right) \otimes \left(\frac{\vert 000\rangle + \vert 111\rangle}{\sqrt{2}}\right) \otimes \left(\frac{\vert 000\rangle + \vert 111\rangle}{\sqrt{2}}\right) \\
&= \vert +\rangle_B \vert +\rangle_B \vert +\rangle_B.
\end{aligned}
$$

*(Dengan cara yang sama, jika kita memakai $\frac{I - X^{\otimes 9}}{2}$ pada Langkah C, keempat suku ganjil akan bertanda minus sehingga hasil akhirnya terfaktor tepat menjadi $\vert -\rangle_B \vert -\rangle_B \vert -\rangle_B = \vert 1_L\rangle$.*

---

## 4. Keadaan Logis $\vert 0_L\rangle$ dan $\vert 1_L\rangle$ pada Rotated Surface Code ($d = 3$)

Operator logis untuk kisi $3 \times 3$ dipilih sebagai:

$$
\bar{Z} = Z_1 Z_4 Z_7, \qquad \bar{X} = X_1 X_2 X_3.
$$

Keduanya komut dengan seluruh $s_1, \dots, s_8$ dan saling antikomut ($\{\bar{Z}, \bar{X}\} = 0$) karena berpotongan tepat di 1 titik, yaitu qubit 1. Keadaan $\vert 0_L\rangle$ dan $\vert 1_L\rangle$ **didefinisikan** sebagai vektor yang memenuhi 9 persamaan nilai eigen sekaligus:

$$
s_i \vert 0_L\rangle = +\vert 0_L\rangle \quad (i = 1,\dots,8), \qquad \bar{Z}\vert 0_L\rangle = +\vert 0_L\rangle
$$

$$
s_i \vert 1_L\rangle = +\vert 1_L\rangle \quad (i = 1,\dots,8), \qquad \bar{Z}\vert 1_L\rangle = -\vert 1_L\rangle
$$

### 4.1 Mengapa $\vert 0_L\rangle$ Tidak Cukup $\vert 000000000\rangle$ Saja?

Pada $\vert 000000000\rangle$, semua operator tipe $Z$ ($s_1, s_2, s_3, s_4$, dan $\bar{Z}$) sudah otomatis bernilai eigen $+1$. Namun jika dikalikan $s_7 = X_1 X_4$:

$$
s_7\vert 000000000\rangle = \vert 100100000\rangle \neq \vert 000000000\rangle.
$$

Jadi $\vert 000000000\rangle$ **bukan** eigenvektor dari $s_7$.

### 4.2 Mengapa $\vert 0_L\rangle$ Berupa Penjumlahan 16 Suku?

Untuk menjadikan $\vert 000000000\rangle$ eigenvektor $+1$ dari $s_7$, kita jumlahkan dengan $s_7\vert 000000000\rangle$:

$$
\vert v\rangle = \vert 000000000\rangle + \vert 100100000\rangle \implies s_7\vert v\rangle = \vert 100100000\rangle + \underbrace{s_7^2}_{I}\vert 000000000\rangle = +\vert v\rangle.
$$

Proses yang sama dilakukan untuk ketiga stabilizer $X$ sisanya ($s_8, s_5, s_6$). Setiap kali satu operator independen ditambahkan, jumlah suku berlipat dua:

$$
1 \xrightarrow{I+s_7} 2 \xrightarrow{I+s_8} 4 \xrightarrow{I+s_5} 8 \xrightarrow{I+s_6} 16 \text{ suku.}
$$

Dengan normalisasi $\frac{1}{\sqrt{16}} = \frac{1}{4}$:

$$
\vert 0_L\rangle = \frac{1}{4}\,(I + s_5)(I + s_6)(I + s_7)(I + s_8)\,\vert 000000000\rangle.
$$

### 4.3 Daftar Lengkap Seluruh 16 Suku Basis $\vert 0_L\rangle$

| No | Kombinasi Stabilizer$X$             | Qubit Terbalik (bit = 1) | Ket Basis$\vert q_1 q_2 q_3 q_4 q_5 q_6 q_7 q_8 q_9\rangle$ |
| :-: | :------------------------------------ | :----------------------- | :-----------------------------------------------------------: |
| 1 | $I$                                 | —                       |                  $\vert 000000000\rangle$                  |
| 2 | $s_5$                               | $\{2, 3, 5, 6\}$       |                  $\vert 011011000\rangle$                  |
| 3 | $s_6$                               | $\{4, 5, 7, 8\}$       |                  $\vert 000110110\rangle$                  |
| 4 | $s_7$                               | $\{1, 4\}$             |                  $\vert 100100000\rangle$                  |
| 5 | $s_8$                               | $\{6, 9\}$             |                  $\vert 000001001\rangle$                  |
| 6 | $s_5 \cdot s_6$                     | $\{2, 3, 4, 6, 7, 8\}$ |                  $\vert 011101110\rangle$                  |
| 7 | $s_5 \cdot s_7$                     | $\{1, 2, 3, 4, 5, 6\}$ |                  $\vert 111111000\rangle$                  |
| 8 | $s_5 \cdot s_8$                     | $\{2, 3, 5, 9\}$       |                  $\vert 011010001\rangle$                  |
| 9 | $s_6 \cdot s_7$                     | $\{1, 5, 7, 8\}$       |                  $\vert 100010110\rangle$                  |
| 10 | $s_6 \cdot s_8$                     | $\{4, 5, 6, 7, 8, 9\}$ |                  $\vert 000111111\rangle$                  |
| 11 | $s_7 \cdot s_8$                     | $\{1, 4, 6, 9\}$       |                  $\vert 100101001\rangle$                  |
| 12 | $s_5 \cdot s_6 \cdot s_7$           | $\{1, 2, 3, 6, 7, 8\}$ |                  $\vert 111001110\rangle$                  |
| 13 | $s_5 \cdot s_6 \cdot s_8$           | $\{2, 3, 4, 7, 8, 9\}$ |                  $\vert 011100111\rangle$                  |
| 14 | $s_5 \cdot s_7 \cdot s_8$           | $\{1, 2, 3, 4, 5, 9\}$ |                  $\vert 111110001\rangle$                  |
| 15 | $s_6 \cdot s_7 \cdot s_8$           | $\{1, 5, 6, 7, 8, 9\}$ |                  $\vert 100011111\rangle$                  |
| 16 | $s_5 \cdot s_6 \cdot s_7 \cdot s_8$ | $\{1, 2, 3, 7, 8, 9\}$ |                  $\vert 111000111\rangle$                  |

### 4.4 Bukti Aljabar $\vert 1_L\rangle = \bar{X}\vert 0_L\rangle$

Untuk memperoleh $\vert 1_L\rangle$, kita butuh state yang tetap $+1$ terhadap seluruh $s_i$, namun berubah menjadi $-1$ terhadap $\bar{Z}$:

- $s_i(\bar{X}\vert 0_L\rangle) = \bar{X}(s_i\vert 0_L\rangle) = +\bar{X}\vert 0_L\rangle$ (karena $[s_i, \bar{X}] = 0$)
- $\bar{Z}(\bar{X}\vert 0_L\rangle) = -\bar{X}(\bar{Z}\vert 0_L\rangle) = -\bar{X}\vert 0_L\rangle$ (karena $\{\bar{Z}, \bar{X}\} = 0$)

Dan untuk sembarang qubit logis:

$$
\vert\psi_L\rangle = \alpha\vert 0_L\rangle + \beta\vert 1_L\rangle.
$$

---

## 5. Deteksi Error : $X_5$

Kita mulai dari keadaan logis $\vert\psi_L\rangle$ yang memenuhi $s_i\vert\psi_L\rangle = +\vert\psi_L\rangle$ untuk semua $i = 1, \dots, 8$. Sekarang terjadi error **$X_5$** pada qubit ke-5:

$$
\vert\psi_{\text{err}}\rangle = X_5\vert\psi_L\rangle.
$$

Kita hitung $s_i\vert\psi_{\text{err}}\rangle = s_i X_5\vert\psi_L\rangle$ satu per satu menggunakan $Z_5 X_5 = -X_5 Z_5$, $X_5 X_5 = +X_5 X_5$, dan $P_j X_5 = +X_5 P_j$ ($j \neq 5$):

1. **$s_1 = Z_1 Z_2 Z_4 Z_{\mathbf{5}}$** (memuat $Z_5$):
   $$
   s_1 \vert\psi_{\text{err}}\rangle = (Z_1 Z_2 Z_4 Z_5) X_5 \vert\psi_L\rangle = -X_5 (s_1 \vert\psi_L\rangle) = -X_5 \vert\psi_L\rangle = -\vert\psi_{\text{err}}\rangle \implies \mathbf{-1}
   $$
2. **$s_2 = Z_{\mathbf{5}} Z_6 Z_8 Z_9$** (memuat $Z_5$):
   $$
   s_2 \vert\psi_{\text{err}}\rangle = (Z_5 Z_6 Z_8 Z_9) X_5 \vert\psi_L\rangle = -X_5 (s_2 \vert\psi_L\rangle) = -X_5 \vert\psi_L\rangle = -\vert\psi_{\text{err}}\rangle \implies \mathbf{-1}
   $$
3. **$s_3 = Z_2 Z_3$** (tidak memuat qubit 5):
   $$
   s_3 \vert\psi_{\text{err}}\rangle = +X_5 (s_3 \vert\psi_L\rangle) = +X_5 \vert\psi_L\rangle = +\vert\psi_{\text{err}}\rangle \implies \mathbf{+1}
   $$
4. **$s_4 = Z_7 Z_8$** (tidak memuat qubit 5):
   $$
   s_4 \vert\psi_{\text{err}}\rangle = +X_5 (s_4 \vert\psi_L\rangle) = +X_5 \vert\psi_L\rangle = +\vert\psi_{\text{err}}\rangle \implies \mathbf{+1}
   $$
5. **$s_5 = X_2 X_3 X_{\mathbf{5}} X_6$** (memuat $X_5$, sesama $X$ komut):
   $$
   s_5 \vert\psi_{\text{err}}\rangle = +X_5 (s_5 \vert\psi_L\rangle) = +X_5 \vert\psi_L\rangle = +\vert\psi_{\text{err}}\rangle \implies \mathbf{+1}
   $$
6. **$s_6 = X_4 X_{\mathbf{5}} X_7 X_8$** (memuat $X_5$, sesama $X$ komut):
   $$
   s_6 \vert\psi_{\text{err}}\rangle = +X_5 (s_6 \vert\psi_L\rangle) = +X_5 \vert\psi_L\rangle = +\vert\psi_{\text{err}}\rangle \implies \mathbf{+1}
   $$
7. **$s_7 = X_1 X_4$** (tidak memuat qubit 5):
   $$
   s_7 \vert\psi_{\text{err}}\rangle = +X_5 (s_7 \vert\psi_L\rangle) = +X_5 \vert\psi_L\rangle = +\vert\psi_{\text{err}}\rangle \implies \mathbf{+1}
   $$
8. **$s_8 = X_6 X_9$** (tidak memuat qubit 5):
   $$
   s_8 \vert\psi_{\text{err}}\rangle = +X_5 (s_8 \vert\psi_L\rangle) = +X_5 \vert\psi_L\rangle = +\vert\psi_{\text{err}}\rangle \implies \mathbf{+1}
   $$

Jadi hasil ukurnya (*syndrome*) untuk error $X_5$ adalah:

$$
(s_1, s_2, s_3, s_4, s_5, s_6, s_7, s_8) = (\mathbf{-1}, \mathbf{-1}, +1, +1, +1, +1, +1, +1).
$$

Perhatikan: kita **tidak perlu** menjabarkan 16 suku $\vert 0_L\rangle$ sama sekali — cukup gunakan aturan tukar $Z_5 X_5 = -X_5 Z_5$ dan $s_i\vert\psi_L\rangle = +\vert\psi_L\rangle$.

### Makna Fisik "Menyala $-1$"

Bukan komutator antara $s_1$ dan $s_2$ (karena $[s_1, s_2]$ selalu $0$). Yang dicek adalah **nilai eigen hasil pengukuran masing-masing $s_i$** terhadap keadaan setelah error $\vert\psi_{\text{err}}\rangle = E\vert\psi_L\rangle$:

- Jika $s_i$ **komut** dengan error $E$ ($s_i E = +E s_i$) $\implies$ hasil ukurnya **$+1$** (diam).
- Jika $s_i$ **antikomut** dengan error $E$ ($s_i E = -E s_i$) $\implies$ hasil ukurnya **$-1$** ("menyala").

Di sirkuit fisik, kita mengukur masing-masing $s_i$ dengan 1 qubit ancilla menggunakan gerbang controlled-$s_i$, sehingga diperoleh barisan 8 angka $(s_1, \dots, s_8)$ berisi $+1$ atau $-1$.

---

## 6. Tabel Sindrom Lengkap ($X_k$, $Z_k$, $Y_k$), Gambar Kisi, dan *Degeneracy*

### 6.1 Cara Murni Aljabar: Tabel Sindrom Error $X_1 \dots X_9$

Karena error $X_k$ selalu komut dengan seluruh stabilizer tipe $X$ ($s_5, s_6, s_7, s_8$), keempat kolom terakhir selalu $+1$:

| Error             | $s_1$ `(1,2,4,5)` | $s_2$ `(5,6,8,9)` | $s_3$ `(2,3)` | $s_4$ `(7,8)` | $s_5$ `(2,3,5,6)` | $s_6$ `(4,5,7,8)` | $s_7$ `(1,4)` | $s_8$ `(6,9)` |
| :---------------- | :-------------------: | :-------------------: | :---------------: | :---------------: | :-------------------: | :-------------------: | :---------------: | :---------------: |
| $X_1$           |        $-1$        |        $+1$        |      $+1$      |      $+1$      |        $+1$        |        $+1$        |      $+1$      |      $+1$      |
| $X_2$           |        $-1$        |        $+1$        |      $-1$      |      $+1$      |        $+1$        |        $+1$        |      $+1$      |      $+1$      |
| $X_3$           |        $+1$        |        $+1$        |      $-1$      |      $+1$      |        $+1$        |        $+1$        |      $+1$      |      $+1$      |
| $X_4$           |        $-1$        |        $+1$        |      $+1$      |      $+1$      |        $+1$        |        $+1$        |      $+1$      |      $+1$      |
| **$X_5$** |   **$-1$**   |   **$-1$**   | **$+1$** | **$+1$** |   **$+1$**   |   **$+1$**   | **$+1$** | **$+1$** |
| $X_6$           |        $+1$        |        $-1$        |      $+1$      |      $+1$      |        $+1$        |        $+1$        |      $+1$      |      $+1$      |
| $X_7$           |        $+1$        |        $+1$        |      $+1$      |      $-1$      |        $+1$        |        $+1$        |      $+1$      |      $+1$      |
| $X_8$           |        $+1$        |        $-1$        |      $+1$      |      $-1$      |        $+1$        |        $+1$        |      $+1$      |      $+1$      |
| $X_9$           |        $+1$        |        $-1$        |      $+1$      |      $+1$      |        $+1$        |        $+1$        |      $+1$      |      $+1$      |

Satu-satunya error 1-qubit yang menghasilkan $(-1, -1, +1, +1, +1, +1, +1, +1)$ adalah **$X_5$**. Koreksinya adalah menerapkan kembali $X_5$ karena $X_5^2 = I$:

$$
X_5 \vert\psi_{\text{err}}\rangle = X_5^2 \vert\psi_L\rangle = \vert\psi_L\rangle.
$$

### 6.2 Tabel Sindrom Error $Z_1 \dots Z_9$

Secara simetris, error $Z_k$ selalu komut dengan $s_1, s_2, s_3, s_4$, sehingga hanya $s_5, s_6, s_7, s_8$ yang berubah:

| Error             |     $s_1$     |     $s_2$     |     $s_3$     |     $s_4$     | $s_5$ `(2,3,5,6)` | $s_6$ `(4,5,7,8)` | $s_7$ `(1,4)` | $s_8$ `(6,9)` | Pasangan Degenerat                    |
| :---------------- | :--------------: | :--------------: | :--------------: | :--------------: | :-------------------: | :-------------------: | :---------------: | :---------------: | :------------------------------------ |
| $Z_1$           |      $+1$      |      $+1$      |      $+1$      |      $+1$      |        $+1$        |        $+1$        |      $-1$      |      $+1$      | Unik                                  |
| $Z_2$           |      $+1$      |      $+1$      |      $+1$      |      $+1$      |        $-1$        |        $+1$        |      $+1$      |      $+1$      | Kembar dgn$Z_3$ ($Z_2 Z_3 = s_3$) |
| $Z_3$           |      $+1$      |      $+1$      |      $+1$      |      $+1$      |        $-1$        |        $+1$        |      $+1$      |      $+1$      | Kembar dgn$Z_2$ ($Z_2 Z_3 = s_3$) |
| $Z_4$           |      $+1$      |      $+1$      |      $+1$      |      $+1$      |        $+1$        |        $-1$        |      $-1$      |      $+1$      | Unik                                  |
| **$Z_5$** | **$+1$** | **$+1$** | **$+1$** | **$+1$** |   **$-1$**   |   **$-1$**   | **$+1$** | **$+1$** | **Unik**                        |
| $Z_6$           |      $+1$      |      $+1$      |      $+1$      |      $+1$      |        $-1$        |        $+1$        |      $+1$      |      $-1$      | Unik                                  |
| $Z_7$           |      $+1$      |      $+1$      |      $+1$      |      $+1$      |        $+1$        |        $-1$        |      $+1$      |      $+1$      | Kembar dgn$Z_8$ ($Z_7 Z_8 = s_4$) |
| $Z_8$           |      $+1$      |      $+1$      |      $+1$      |      $+1$      |        $+1$        |        $-1$        |      $+1$      |      $+1$      | Kembar dgn$Z_7$ ($Z_7 Z_8 = s_4$) |
| $Z_9$           |      $+1$      |      $+1$      |      $+1$      |      $+1$      |        $+1$        |        $+1$        |      $+1$      |      $-1$      | Unik                                  |

### 6.3 Error $Y_k = i X_k Z_k$

Karena $Y_k$ memuat komponen $X_k$ **sekaligus** $Z_k$, ia membalik sebagian $s_1 \dots s_4$ sekaligus sebagian $s_5 \dots s_8$, sehingga sindromnya langsung terpisah dari error murni $X$ dan $Z$. Contohnya, $Y_5$ menghasilkan:

$$
(s_1, s_2, s_3, s_4, s_5, s_6, s_7, s_8) = (-1, -1, +1, +1, \; -1, -1, +1, +1).
$$

### 6.4 Sifat *Degeneracy* (Pasangan Kembar Tidak Merusak Koreksi)

Selisih dari setiap pasangan kembar selalu berupa anggota grup stabilizer:

- **$(X_1, X_4)$:** $X_1 X_4 = s_7 \implies$ jika error aslinya $X_4$ lalu dikoreksi dengan $X_1$, maka $X_1 X_4\vert\psi_L\rangle = s_7\vert\psi_L\rangle = +\vert\psi_L\rangle$.
- **$(X_6, X_9)$:** $X_6 X_9 = s_8 \implies X_6 X_9\vert\psi_L\rangle = s_8\vert\psi_L\rangle = +\vert\psi_L\rangle$.
- **$(Z_2, Z_3)$:** $Z_2 Z_3 = s_3 \implies Z_2 Z_3\vert\psi_L\rangle = s_3\vert\psi_L\rangle = +\vert\psi_L\rangle$.
- **$(Z_7, Z_8)$:** $Z_7 Z_8 = s_4 \implies Z_7 Z_8\vert\psi_L\rangle = s_4\vert\psi_L\rangle = +\vert\psi_L\rangle$.

### 6.5 Cara Pakai Gambar (Kisi $3 \times 3$)

Pada kisi $3 \times 3$, Anda tidak perlu menghafal seluruh tabel — cukup cari **qubit yang berada di pertemuan dua stabilizer yang menyala $-1$**:

- $s_1$ (kotak kiri-atas) memuat $\{1, 2, 4, 5\}$.
- $s_2$ (kotak kanan-bawah) memuat $\{5, 6, 8, 9\}$.
- Irisan keduanya tepat satu titik:
  $$
  \{1, 2, 4, 5\} \cap \{5, 6, 8, 9\} = \{5\}.
  $$

Jadi **tabel aljabar** adalah kebenaran matematikanya, sedangkan **gambar kisi $3 \times 3$** hanyalah cara cepat untuk membaca irisan $\{1, 2, 4, 5\} \cap \{5, 6, 8, 9\} = \{5\}$.

---

## 7. Langkah Verifikasi Selanjutnya

1. **Error 2-qubit berpasangan** (misalnya $X_2 X_5$): mengamati pembatalan tanda di $s_1$ ($(-1)(-1) = +1$) dan menguji batas koreksi kode $t = \lfloor(d-1)/2\rfloor = 1$.
2. **Bukti jarak kode $d = 3$**: menunjukkan tidak ada operator Pauli berbobot 1 atau 2 yang komut dengan seluruh $s_1 \dots s_8$ sekaligus bukan anggota grup stabilizer.
3. **Rangkaian ancilla**: menurunkan mengapa stabilizer tipe $Z$ tereduksi murni menjadi gerbang CNOT sedangkan tipe $X$ mempertahankan gerbang Hadamard pada ancilla.
