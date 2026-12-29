---
id: catatan-baru-2
vaultId: Grup
folderPath: Grup
title: Dasar-Grup
tags: [Grup]
updatedAt: "2026-12-29T15:11:25.843Z"
---

Proses perubahannya bisa ditelusuri langkah demi langkah dari urutan awal $(1, 2, 3)$:

- **Urutan Awal:** $(1, 2, 3)$.
- **Langkah 1:** Terapkan $(1\ 3)$ terlebih dahulu (menukar posisi elemen ke-1 dan ke-3).

  $$
  (1, 2, 3) \xrightarrow{(1\ 3)} (3, 2, 1)
  $$
- **Langkah 2:** Terapkan $(1\ 2)$ pada hasil langkah pertama (menukar posisi elemen ke-1 dan ke-2).

  $$
  (3, 2, 1) \xrightarrow{(1\ 2)} (2, 3, 1)
  $$

Hasil susunan posisi elemen secara langsung setelah dua aksi tersebut adalah $(2, 3, 1)$.

Jika dilihat pemetaan perpindahannya dari kondisi awal $(1, 2, 3)$ ke $(2, 3, 1)$:

- Elemen 1 berpindah ke posisi 2
- Elemen 2 berpindah ke posisi 3
- Elemen 3 berpindah ke posisi 1

Perputaran $1 \to 2 \to 3 \to 1$ ini dalam notasi siklus permutasi dituliskan sebagai $(1\ 2\ 3)$.

Pemahaman kamu sudah tepat, $(2, 3, 1)$ adalah urutan susunan elemen hasil akhirnya, sedangkan $(1\ 2\ 3)$ adalah notasi siklus dari permutasi tersebut.
**Permutasi siklis** (sering disebut _k-cycle_ atau siklus berpanjang $k$) adalah pemetaan yang menggeser sekelompok elemen secara berputar dalam satu urutan melingkar, sementara elemen lainnya yang tidak terdaftar dalam siklus tetap berada di posisinya.

**1. Simbol dan Notasi**

Penulisan umum permutasi siklis menggunakan tanda kurung tunggal berisi elemen-elemen yang berputar:

$$
(a_1 \quad a_2 \quad a_3 \quad \dots \quad a_k)
$$

- **Panjang Siklus ($k$):** Jumlah elemen yang ada di dalam tanda kurung. Jika ada 3 elemen seperti $(1 \quad 2 \quad 3)$, maka disebut _3-cycle_ atau siklus-3.
- **Bentuk Setara:** Urutan elemen dalam siklus bisa diputar melingkar tanpa mengubah maknanya.

  Contoh: $(1 \quad 2 \quad 3) = (2 \quad 3 \quad 1) = (3 \quad 1 \quad 2)$.

**2. Cara Kerja Operasi**

Aturan pemetaan dari simbol $(a_1 \quad a_2 \quad a_3 \quad \dots \quad a_k)$ bekerja seperti rantai tertutup:

- $a_1$ dipetakan ke $a_2$ ($a_1 \to a_2$)
- $a_2$ dipetakan ke $a_3$ ($a_2 \to a_3$)
- ...
- $a_{k-1}$ dipetakan ke $a_k$ ($a_{k-1} \to a_k$)
- $a_k$ dipetakan kembali ke $a_1$ ($a_k \to a_1$)
- Elemen yang **tidak tertulis** di dalam kurung dipetakan ke dirinya sendiri (tidak berubah posisi).

**3. Contoh Cara Kerja Praktis**

Misalkan pada himpunan $X = \{1, 2, 3, 4, 5\}$, kita memiliki permutasi siklis $\sigma = (1 \quad 3 \quad 4)$.

- **Aksi pemetaannya:**

  - $1 \to 3$
  - $3 \to 4$
  - $4 \to 1$
  - Elemen $2$ dan $5$ tidak tertulis, jadi $2 \to 2$ dan $5 \to 5$.
- **Perubahan urutan posisi:**

  Jika posisi awal elemen adalah $(1, 2, 3, 4, 5)$, setelah dikenai siklus $(1 \quad 3 \quad 4)$, urutannya menjadi $(4, 2, 1, 3, 5)$.
- **Bentuk matriks dua barisnya:**

  $$
  \sigma = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 3 & 2 & 4 & 1 & 5 \end{pmatrix}
  $$

**4. Operasi Komposisi pada Siklus**

Jika dua siklus dikomposisikan, pengoperasiannya tetap mengikuti aturan **dari kanan ke kiri** (dilihat kemana setiap elemen berpindah pada siklus kanan terlebih dahulu, lalu dilanjutkan ke siklus kiri).

Contoh perkalian siklus di $S_3$:

$$
(1 \quad 2)(1 \quad 2 \quad 3)
$$

- Cek elemen 1: Pada $(1 \quad 2 \quad 3)$, $1 \to 2$. Lalu pada $(1 \quad 2)$, $2 \to 1$. Jadi hasil akhirnya $1 \to 1$.
- Cek elemen 2: Pada $(1 \quad 2 \quad 3)$, $2 \to 3$. Pada $(1 \quad 2)$, elemen 3 tidak ada ($3 \to 3$). Jadi hasil akhirnya $2 \to 3$.
- Cek elemen 3: Pada $(1 \quad 2 \quad 3)$, $3 \to 1$. Pada $(1 \quad 2)$, $1 \to 2$. Jadi hasil akhirnya $3 \to 2$.

Hasil komposisinya adalah pemetaan $1 \to 1$, $2 \to 3$, $3 \to 2$, yang tidak lain adalah transposisi $(2 \quad 3)$.

Ya, betul sekali! Operasi rotasi dan refleksi pada $D_4$ dapat direpresentasikan dalam bentuk **matriks transformasi linear 2D** (atau 3D seperti yang ada di catatan/dokumen).

Pada bidang 2D (menggunakan koordinat $(x, y)$), bentuk umum matriks transformasi untuk rotasi $\theta$ dan refleksi terhadap garis ber-sudut $\theta/2$ adalah:

- **Matriks Rotasi:**

  $$
  R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}
  $$
- **Matriks Refleksi:**

  $$
  R_{\text{refleksi}}(\theta) = \begin{pmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{pmatrix}
  $$

(Catatan: Jika diperluas ke 3D seperti di dokumen, elemen diagonal ke-3 adalah 1 pada baris dan kolom ketiga).

### 1. Matriks Identitas dan Rotasi ($e, C, C^2, C^3$)

- **Identitas $e$ (Rotasi $0^\circ$):**

  $$
  R(e) = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}
  $$
- **Rotasi $C$ (Rotasi $90^\circ$, yaitu $\theta = 90^\circ$):**

  $$
  R(C) = \begin{pmatrix} \cos 90^\circ & -\sin 90^\circ \\ \sin 90^\circ & \cos 90^\circ \end{pmatrix} = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}
  $$
- **Rotasi $C^2$ (Rotasi $180^\circ$):**

  $$
  R(C^2) = \begin{pmatrix} \cos 180^\circ & -\sin 180^\circ \\ \sin 180^\circ & \cos 180^\circ \end{pmatrix} = \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix}
  $$
- **Rotasi $C^3$ (Rotasi $270^\circ$):**

  $$
  R(C^3) = \begin{pmatrix} \cos 270^\circ & -\sin 270^\circ \\ \sin 270^\circ & \cos 270^\circ \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}
  $$

### 2. Matriks Refleksi ($b, bc, bc^2, bc^3$)

Refleksi dapat dipandang sebagai kombinasi dari matriks refleksi dasar $b$ yang dikalikan dengan rotasi.

- **Refleksi $b$ (Refleksi Vertikal / Sumbu-$y$):**

  $$
  R(b) = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}
  $$
- **Refleksi $bc$ (Pencerminan terhadap garis diagonal $y = x$):**

  Diperoleh dari perkalian matriks $R(b) \cdot R(C)$:

  $$
  R(bc) = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}
  $$
- **Refleksi $bc^2$ (Refleksi Horisontal / Sumbu-$x$):**

  Diperoleh dari perkalian matriks $R(b) \cdot R(C^2)$:

  $$
  R(bc^2) = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}
  $$
- **Refleksi $bc^3$ (Pencerminan terhadap garis diagonal $y = -x$):**

  Diperoleh dari perkalian matriks $R(b) \cdot R(C^3)$:

  $$
  R(bc^3) = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} = \begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}
  $$

### Sifat Konsistensi Perkalian Matriks

Operasi perkalian elemen dalam grup $D_4$ terwakili secara persis oleh perkalian matriksnya (isomorfisme/representasi grup):

$$
g_1 \cdot g_2 = g_3 \iff R(g_1) \cdot R(g_2) = R(g_3)
$$

Sebagai contoh:

$$
R(C) \cdot R(C^2) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} = R(C^3)
$$

Iya, **pemahaman kamu tepat sekali!**

Secara konsep, **Representasi Natural** (sering juga disebut _natural representation_ atau _standard representation_) adalah cara merepresentasikan elemen grup sebagai matriks yang menunjukkan **bagaimana elemen grup tersebut mengoperasikan/mentransformasikan objek-objek dasar (basis) yang menyusun sistemnya**.

### 1. Mentransformasikan Apa terhadap Apa?

- **Objek yang ditransformasikan:** Posisi dari objek-objek fisik/simetris (seperti vertex/titik sudut, basis spasial, atau keadaan basis).
- **Basis Vektor yang Digunakan:** Setiap posisi/objek dinyatakan sebagai vektor basis ortonormal standar:

  $$
  e_1 = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \quad e_2 = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}, \quad e_3 = \begin{pmatrix} 0 & 0 & 1 \end{pmatrix}^T, \quad \dots
  $$
- **Matriks Representasi:** Menunjukkan ke mana vektor basis tersebut berpindah setelah dikenai operasi/elemen grup ($g \cdot e_i$). Kolom ke-$i$ dari matriks tersebut adalah posisi baru dari vektor basis $e_i$.

### 2. Contoh Kasus: Grup $C_3$ (Rotasi Segitiga Sama Sisi)

Pada dokumen kamu, ditunjukkan contoh grup $C_3 = \{e, C, C^2\}$ yang bertindak pada 3 titik sudut/objek $A, B, C$:

- Titik $A$ diwakili basis $OA = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}$
- Titik $B$ diwakili basis $OB = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}$
- Titik $C$ diwakili basis $OC = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$

#### Mencari Matriks untuk Rotasi $C$ ($120^\circ$):

Rotasi $C$ memindahkan posisi objek secara siklik:

$$
A \to B \quad (OA \to OB)
$$

$$
B \to C \quad (OB \to OC)
$$

$$
C \to A \quad (OC \to OA)
$$

Maka kita cari matriks $M_C$ ukuran $3 \times 3$ yang memenuhi:

1. $M_C \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} \implies \text{Kolom ke-1 matriks adalah } \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}$
2. $M_C \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} \implies \text{Kolom ke-2 matriks adalah } \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$
3. $M_C \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} \implies \text{Kolom ke-3 matriks adalah } \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}$

Sehingga diperoleh matriks representasi naturalnya:

$$
M_C = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}
$$

### 3. Ciri Khas Representasi Natural

1. **Berbentuk Matriks Permutasi:** Elemen matriksnya hanya berisi angka `0` dan `1` (setiap baris dan kolom hanya punya tepat satu angka `1`).
2. **Karakter (Trace):** Nilai _trace_ (jumlah elemen diagonal utama) dari matriks representasi natural sama dengan **jumlah titik/objek yang tidak berpindah posisi (tetap di tempat)** saat dikenai aksi grup tersebut.
