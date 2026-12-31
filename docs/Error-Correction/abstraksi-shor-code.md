---
id: abstraksi-shor-code
vaultId: Error-Correction
folderPath: Error-Correction
title: Abstraksi Shor Code
tags: [Shor-code, Error-Correction]
updatedAt: "2026-12-31T05:41:52.658Z"
---

# Koreksi Error Kuantum dan Shor's 9-Qubit Code

## Latar Belakang: Mengapa Kita Butuh Koreksi Error Kuantum?

Di komputer klasik, bit hanya bernilai `0` atau `1`, sehingga gangguan kecil bisa diredam dengan menyalin data. Di komputer kuantum, satu qubit menyimpan superposisi $\vert{}\psi\rangle = \alpha\vert{}0\rangle + \beta\vert{}1\rangle$ dengan koefisien kontinu $(\alpha, \beta)$ yang tidak boleh disalin sembarangan (*no-cloning theorem*) dan akan runtuh bila diukur langsung.

Untuk melindunginya, kita menyandikan 1 qubit logis ke ruang yang lebih besar menggunakan kode koreksi *error* kuantum (seperti **Shor's 9-qubit code**), lalu memantau gangguan lewat pengukuran paritas tak-langsung bernama **stabilizer**.

---

## 1. Memetakan $\vert{}\psi\rangle$ ke Ruang 9 Qubit (*Encoding*)

Secara matematis, satu qubit hidup di ruang vektor berdimensi 2 ($\mathcal{H}_1 = \mathbb{C}^2$) yang dibangun oleh basis $\{\vert{}0\rangle, \vert{}1\rangle\}$:

$$
\vert{}\psi\rangle = \alpha\vert{}0\rangle + \beta\vert{}1\rangle
$$

Sementara itu, sistem 9 qubit hidup di ruang hasil kali tensor $\mathcal{H}_9 = (\mathbb{C}^2)^{\otimes 9}$ yang berdimensi **$2^9 = 512$**.

Memetakan $\vert{}\psi\rangle$ ke ruang 9 qubit (*encoding*) berarti kita **memilih satu bidang datar berdimensi 2** di dalam ruang raksasa 512 dimensi tersebut. Bidang 2D pilihan ini disebut ***code space*** ($\mathcal{C} \subset \mathcal{H}_9$), yang dibangun oleh dua vektor basis 9-qubit yang saling ortogonal ($\vert{}0_L\rangle$ dan $\vert{}1_L\rangle$):

$$
\vert{}\psi\rangle = \alpha\vert{}0\rangle + \beta\vert{}1\rangle \quad \longmapsto \quad \vert{}\psi_L\rangle = \alpha\vert{}0_L\rangle + \beta\vert{}1_L\rangle
$$

Karena $\vert{}0_L\rangle$ dan $\vert{}1_L\rangle$ saling tegak lurus ($\langle 0_L \vert{} 1_L \rangle = 0$), informasi kuantum $(\alpha, \beta)$ di dalam bidang 2D itu tetap utuh, hanya saja sekarang ia "tersebar" (*entangled*) ke 9 qubit fisik.

**Mengapa harus menyewa ruang 512 dimensi hanya untuk menyimpan bidang 2 dimensi?**
Supaya ada banyak **"ruang kosong"** di luar bidang $\mathcal{C}$. Jika terjadi gangguan (*error*) pada salah satu qubit, vektor keadaan $\vert{}\psi_L\rangle$ akan terdorong **keluar dari bidang $\mathcal{C}$** menuju subruang 2D lain yang tegak lurus dengannya. Karena terlempar ke ruang yang berbeda, kita bisa mendeteksi pergeseran tersebut dan mendorongnya balik tanpa merusak koordinat $(\alpha, \beta)$ di dalam bidangnya.

---

## 2. Bagaimana Grup Stabilizer Mendeteksi Error Tanpa Merusak $(\alpha, \beta)$?

Operator **stabilizer** ($S$) adalah operator pengukuran yang dipilih sedemikian rupa sehingga **semua vektor di dalam *code space* $\mathcal{C}$ adalah vektor eigen dari $S$ dengan nilai eigen $+1$**:

Saat muncul operator error $E$ sehingga keadaan berubah menjadi $\vert{}\psi_{\text{err}}\rangle = E\vert{}\psi_L\rangle$, deteksi bekerja melalui hubungan **komutasi** atau **anti-komutasi** antara $E$ dan $S$:

1. **Jika $E$ dan $S$ berkomutasi ($SE = +ES$):**

   $$
   S(E\vert{}\psi_L\rangle) = E(S\vert{}\psi_L\rangle) = E(+\vert{}\psi_L\rangle) = +1(E\vert{}\psi_L\rangle)
   $$

   Hasil ukur tetap **$+1$** (error ini lolos tidak terdeteksi oleh $S$ tersebut).
2. **Jika $E$ dan $S$ anti-komutasi ($SE = -ES$):**

   $$
   S(E\vert{}\psi_L\rangle) = -E(S\vert{}\psi_L\rangle) = -E(+\vert{}\psi_L\rangle) = -1(E\vert{}\psi_L\rangle)
   $$

   Hasil ukur langsung berbalik menjadi **$-1$**! Nilai $-1$ inilah yang menyalakan "alarm".

### Contoh konkret pada 1 blok (3 qubit pertama)

Ambil dua stabilizer paritas $S_1 = Z_1 Z_2$ dan $S_2 = Z_2 Z_3$ untuk mengecek *bit-flip* di Blok 1 ($\frac{\vert{}000\rangle \pm \vert{}111\rangle}{\sqrt{2}}$):

- **Tanpa error:** $S_1$ dan $S_2$ sama-sama memberi hasil $(+1, +1)$.
- **Kena error $X_1$ (bit-flip di qubit 1):** Ingat sifat matriks Pauli bahwa $ZX = -XZ$. Karena $X_1$ hanya mengenai qubit 1, maka $X_1$ **anti-komutasi** dengan $S_1 = Z_1 Z_2$, tetapi **berkomutasi** dengan $S_2 = Z_2 Z_3$. Akibatnya, hasil ukur $(S_1, S_2)$ menjadi **$(-1, +1)$**.
- **Kena error $X_2$ (bit-flip di qubit 2):** $X_2$ anti-komutasi dengan *kedua* stabilizer, sehingga hasil ukurnya **$(-1, -1)$**.

Pola nilai $+1$ dan $-1$ dari ke-8 stabilizer (disebut **sindrom**) membentuk alamat unik yang langsung menunjuk jenis dan lokasi qubit yang rusak, tanpa kita pernah perlu menyentuh nilai $\alpha$ maupun $\beta$.

---

## 3. 3-Qubit Bit-Flip Code

Yang paling sederhana adalah **3-qubit bit-flip code**, langsung memakai basis $\vert{}0\rangle$ dan $\vert{}1\rangle$ tanpa $\vert{}+\rangle$.

Keadaan awal 1 qubit:

$$
\vert{}\psi\rangle = \alpha\vert{}0\rangle + \beta\vert{}1\rangle
$$

Kita petakan ke 3 qubit dengan aturan $\vert{}0\rangle \mapsto \vert{}000\rangle$ dan $\vert{}1\rangle \mapsto \vert{}111\rangle$:

$$
\vert{}\psi_L\rangle = \alpha\vert{}000\rangle + \beta\vert{}111\rangle
$$

### 3.1 Sebelum ada error

Kita pakai dua operator ukur: $g_1 = Z_1 Z_2$ (yaitu $Z \otimes Z \otimes I$) dan $g_2 = Z_2 Z_3$ (yaitu $I \otimes Z \otimes Z$).

Dengan aturan $Z\vert{}0\rangle = +\vert{}0\rangle$ dan $Z\vert{}1\rangle = -\vert{}1\rangle$:

$$
Z_1 Z_2 \vert{}000\rangle = (Z\vert{}0\rangle)(Z\vert{}0\rangle)\vert{}0\rangle = (+1)(+1)\vert{}000\rangle = +\vert{}000\rangle
$$

$$
Z_1 Z_2 \vert{}111\rangle = (Z\vert{}1\rangle)(Z\vert{}1\rangle)\vert{}1\rangle = (-1)(-1)\vert{}111\rangle = +\vert{}111\rangle
$$

Maka:

$$
Z_1 Z_2 \vert{}\psi_L\rangle = \alpha(+\vert{}000\rangle) + \beta(+\vert{}111\rangle) = +\vert{}\psi_L\rangle
$$

Dengan cara yang sama, $Z_2 Z_3 \vert{}\psi_L\rangle = +\vert{}\psi_L\rangle$. Jadi pasangan nilai eigennya adalah **$(+1, +1)$**.

### 3.2 Saat terjadi bit-flip $X_1$ pada qubit 1

Keadaan berubah menjadi:

$$
\vert{}\psi_{\text{err}}\rangle = X_1 \vert{}\psi_L\rangle = \alpha\vert{}100\rangle + \beta\vert{}011\rangle
$$

**Untuk $g_1 = Z_1 Z_2$:**

$$
Z_1 Z_2 \vert{}100\rangle = (Z\vert{}1\rangle)(Z\vert{}0\rangle)\vert{}0\rangle = (-1)(+1)\vert{}100\rangle = -\vert{}100\rangle
$$

$$
Z_1 Z_2 \vert{}011\rangle = (Z\vert{}0\rangle)(Z\vert{}1\rangle)\vert{}1\rangle = (+1)(-1)\vert{}011\rangle = -\vert{}011\rangle
$$

$$
\implies Z_1 Z_2 \vert{}\psi_{\text{err}}\rangle = -\vert{}\psi_{\text{err}}\rangle
$$

**Untuk $g_2 = Z_2 Z_3$:**

$$
Z_2 Z_3 \vert{}100\rangle = \vert{}1\rangle(Z\vert{}0\rangle)(Z\vert{}0\rangle) = (+1)(+1)\vert{}100\rangle = +\vert{}100\rangle
$$

$$
Z_2 Z_3 \vert{}011\rangle = \vert{}0\rangle(Z\vert{}1\rangle)(Z\vert{}1\rangle) = (-1)(-1)\vert{}011\rangle = +\vert{}011\rangle
$$

$$
\implies Z_2 Z_3 \vert{}\psi_{\text{err}}\rangle = +\vert{}\psi_{\text{err}}\rangle
$$

Hasilnya **$(-1, +1)$**, yang langsung menunjuk error $X_1$. Terapkan kembali $X_1$:

$$
X_1 \vert{}\psi_{\text{err}}\rangle = \alpha\vert{}000\rangle + \beta\vert{}111\rangle = \vert{}\psi_L\rangle
$$

(Dengan hitungan yang sama, error $X_2$ memberi $(-1, -1)$ dan error $X_3$ memberi $(+1, -1)$.)

### 3.3 Batas dari kode paling sederhana ini

Kode $\alpha\vert{}000\rangle + \beta\vert{}111\rangle$ gagal mendeteksi error *phase-flip* $Z_1$:

$$
Z_1 \vert{}\psi_L\rangle = \alpha\vert{}000\rangle - \beta\vert{}111\rangle
$$

Jika diuji dengan $Z_1 Z_2$ maupun $Z_2 Z_3$, hasilnya tetap $(+1, +1)$ karena $Z$ hanya mengubah tanda relatif $\beta$, bukan bit $0/1$. Itulah alasan mengapa untuk mendeteksi $Z$, basisnya harus digeser ke $\vert{}+\rangle$ dan $\vert{}-\rangle$ terlebih dahulu, baru kemudian digabung menjadi Shor's 9-qubit code.

---

## 4. Analisis 2 Error pada 3-Qubit Bit-Flip Code dan Aturan Jarak Kode

### 4.1 Kasus 2 error ($E = X_1 X_2$)

Keadaan awal:

$$
\vert{}\psi_L\rangle = \alpha\vert{}000\rangle + \beta\vert{}111\rangle
$$

Misalkan qubit 1 dan qubit 2 sama-sama terkena bit-flip ($E = X_1 X_2$):

$$
\vert{}\psi_{\text{err}}\rangle = X_1 X_2 \vert{}\psi_L\rangle = \alpha\vert{}110\rangle + \beta\vert{}001\rangle
$$

**Untuk $g_1 = Z_1 Z_2$:**

$$
Z_1 Z_2 \vert{}110\rangle = (Z\vert{}1\rangle)(Z\vert{}1\rangle)\vert{}0\rangle = (-1)(-1)\vert{}110\rangle = +\vert{}110\rangle
$$

$$
Z_1 Z_2 \vert{}001\rangle = (Z\vert{}0\rangle)(Z\vert{}0\rangle)\vert{}1\rangle = (+1)(+1)\vert{}001\rangle = +\vert{}001\rangle
$$

$$
\implies Z_1 Z_2 \vert{}\psi_{\text{err}}\rangle = +\vert{}\psi_{\text{err}}\rangle
$$

**Untuk $g_2 = Z_2 Z_3$:**

$$
Z_2 Z_3 \vert{}110\rangle = \vert{}1\rangle(Z\vert{}1\rangle)(Z\vert{}0\rangle) = (-1)(+1)\vert{}110\rangle = -\vert{}110\rangle
$$

$$
Z_2 Z_3 \vert{}001\rangle = \vert{}0\rangle(Z\vert{}0\rangle)(Z\vert{}1\rangle) = (+1)(-1)\vert{}001\rangle = -\vert{}001\rangle
$$

$$
\implies Z_2 Z_3 \vert{}\psi_{\text{err}}\rangle = -\vert{}\psi_{\text{err}}\rangle
$$

Hasil sindromnya adalah **$(+1, -1)$**, identik dengan error 1 qubit $X_3$. Saat koreksi menerapkan $X_3$:

$$
X_3 \vert{}\psi_{\text{err}}\rangle = X_3 (\alpha\vert{}110\rangle + \beta\vert{}001\rangle) = \alpha\vert{}111\rangle + \beta\vert{}000\rangle \neq \vert{}\psi_L\rangle
$$

Terjadi *logical error* $X_L$.

### 4.2 Mengapa gagal? (Aturan jarak kode $d$)

Suatu kode dengan notasi `[[n, k, d]]` memiliki batas jumlah error yang **pasti** bisa dikoreksi:

$$
t = \left\lfloor \frac{d - 1}{2} \right\rfloor
$$

Untuk 3-qubit code maupun Shor's 9-qubit code (`[[9, 1, 3]]`), nilai **jarak kode** adalah $d = 3$, sehingga $t = 1$. Shor code **tidak menjamin** koreksi 2 error sembarang:

- **Gagal** jika 2 bit-flip terjadi di blok yang sama (misal $X_1 X_2$) atau 2 phase-flip di blok berbeda (misal $Z_1 Z_4$).
- **Masih bisa berhasil (kasus khusus)** jika 2 error berada pada sektor stabilizer yang saling bebas, misalnya $X_1$ (Blok 1) dan $X_4$ (Blok 2), atau $X_1$ dan $Z_4$.

### 4.3 Kode apa yang bisa mengoreksi 2 error sembarang?

Agar $t = 2$, dibutuhkan minimal $d = 2t + 1 = 5$ (notasi `[[n, 1, 5]]`), misalnya:

- **Concatenated Shor/Steane code** (menggabungkan kode $d=3$ dua tingkat menjadi $d = 3 \times 3 = 9$, contohnya `[[25, 1, 9]]` atau `[[49, 1, 9]]`).
- **Surface code** dengan ukuran kisi $d = 5$ ($2d^2 - 1 = 49$ qubit fisik untuk 1 qubit logis, atau $d^2 = 25$ qubit data pada *rotated surface code*).
- **Quantum BCH / Reed-Muller code** dengan parameter $d \ge 5$.

---

## 5. 3-Qubit Phase-Flip Code

### 5.1 Aksi $Z$ dan $X$ pada basis $\vert{}+\rangle, \vert{}-\rangle$

Definisikan:

$$
\vert{}+\rangle = \frac{\vert{}0\rangle + \vert{}1\rangle}{\sqrt{2}}, \qquad \vert{}-\rangle = \frac{\vert{}0\rangle - \vert{}1\rangle}{\sqrt{2}}
$$

$$
Z\vert{}+\rangle = \frac{\vert{}0\rangle - \vert{}1\rangle}{\sqrt{2}} = \vert{}-\rangle, \qquad Z\vert{}-\rangle = \frac{\vert{}0\rangle + \vert{}1\rangle}{\sqrt{2}} = \vert{}+\rangle
$$

$$
X\vert{}+\rangle = \frac{\vert{}1\rangle + \vert{}0\rangle}{\sqrt{2}} = +\vert{}+\rangle, \qquad X\vert{}-\rangle = \frac{\vert{}1\rangle - \vert{}0\rangle}{\sqrt{2}} = -\vert{}-\rangle
$$

### 5.2 Pemetaan dan stabilizer sebelum ada error

Dengan aturan $\vert{}0\rangle \mapsto \vert{}+++\rangle$ dan $\vert{}1\rangle \mapsto \vert{}---\rangle$:

$$
\vert{}\psi_L\rangle = \alpha\vert{}+++\rangle + \beta\vert{}---\rangle
$$

Stabilizer $g_1 = X_1 X_2$ dan $g_2 = X_2 X_3$:

$$
X_1 X_2 \vert{}+++\rangle = (+1)(+1)\vert{}+++\rangle = +\vert{}+++\rangle, \qquad X_1 X_2 \vert{}---\rangle = (-1)(-1)\vert{}---\rangle = +\vert{}---\rangle
$$

Hasil ukur **$(+1, +1)$**.

### 5.3 Saat terjadi phase-flip $Z_1$ pada qubit 1

$$
\vert{}\psi_{\text{err}}\rangle = Z_1 \vert{}\psi_L\rangle = \alpha\vert{}-++\rangle + \beta\vert{}+--\rangle
$$

**Untuk $g_1 = X_1 X_2$:**

$$
X_1 X_2 \vert{}-++\rangle = (-1)(+1)\vert{}-++\rangle = -\vert{}-++\rangle, \qquad X_1 X_2 \vert{}+--\rangle = (+1)(-1)\vert{}+--\rangle = -\vert{}+--\rangle
$$

**Untuk $g_2 = X_2 X_3$:**

$$
X_2 X_3 \vert{}-++\rangle = (+1)(+1)\vert{}-++\rangle = +\vert{}-++\rangle, \qquad X_2 X_3 \vert{}+--\rangle = (-1)(-1)\vert{}+--\rangle = +\vert{}+--\rangle
$$

Hasilnya **$(-1, +1)$**, menunjuk $Z_1$. Terapkan kembali $Z_1$ ($Z_1^2 = I$) untuk memulihkan $\vert{}\psi_L\rangle$.

### 5.4 Hubungannya ke Shor's 9-qubit code

Tiap qubit $\vert{}+\rangle$ dan $\vert{}-\rangle$ diperluas menjadi blok 3-qubit:

$$
\vert{}+\rangle \longmapsto \vert{}+\rangle_B = \frac{\vert{}000\rangle + \vert{}111\rangle}{\sqrt{2}}, \qquad \vert{}-\rangle \longmapsto \vert{}-\rangle_B = \frac{\vert{}000\rangle - \vert{}111\rangle}{\sqrt{2}}
$$

Stabilizer antar-blok memperluas $X_1 X_2$ menjadi $X_1 X_2 X_3 X_4 X_5 X_6$ karena $(X_1 X_2 X_3)\vert{}\pm\rangle_B = \pm\vert{}\pm\rangle_B$.

---

## 6. Error Gabungan pada 1 Qubit ($E = Z_1 X_1$) di Shor's 9-Qubit Code

### 6.1 Keadaan awal

$$
\vert{}\psi_L\rangle = \alpha\vert{}+\rangle_B\vert{}+\rangle_B\vert{}+\rangle_B + \beta\vert{}-\rangle_B\vert{}-\rangle_B\vert{}-\rangle_B
$$

### 6.2 Aksi $E = Z_1 X_1$ pada qubit 1

$$
X_1\vert{}+\rangle_B = \frac{\vert{}100\rangle + \vert{}011\rangle}{\sqrt{2}}, \qquad X_1\vert{}-\rangle_B = \frac{\vert{}100\rangle - \vert{}011\rangle}{\sqrt{2}}
$$

$$
Z_1 X_1\vert{}+\rangle_B = -\left(\frac{\vert{}100\rangle - \vert{}011\rangle}{\sqrt{2}}\right), \qquad Z_1 X_1\vert{}-\rangle_B = -\left(\frac{\vert{}100\rangle + \vert{}011\rangle}{\sqrt{2}}\right)
$$

$$
\vert{}\psi_{\text{err}}\rangle = -\alpha\left(\frac{\vert{}100\rangle - \vert{}011\rangle}{\sqrt{2}}\right)\vert{}+\rangle_B\vert{}+\rangle_B - \beta\left(\frac{\vert{}100\rangle + \vert{}011\rangle}{\sqrt{2}}\right)\vert{}-\rangle_B\vert{}-\rangle_B
$$

### 6.3 Perhitungan nilai eigen 8 stabilizer

- **Sektor bit-flip ($g_1, \dots, g_6$):** Pada Blok 1, $Z_1 Z_2$ memberi $-1$ dan $Z_2 Z_3$ memberi $+1 \implies (-1, +1)$ (menunjuk $X_1$). Blok 2 dan 3 memberi $+1$.
- **Sektor phase-flip ($g_7, g_8$):** Dengan $g_7 = (X_1 X_2 X_3)(X_4 X_5 X_6)$ dan $g_8 = (X_4 X_5 X_6)(X_7 X_8 X_9)$, aksi $(X_1 X_2 X_3)$ pada Blok 1 memberi $(-1)$ untuk suku $\alpha$ dan $(+1)$ untuk suku $\beta$, sehingga $g_7 \mapsto -1$ dan $g_8 \mapsto +1 \implies (-1, +1)$ (menunjuk $Z$ di Blok 1).

### 6.4 Koreksi

$$
(X_1 Z_1) \vert{}\psi_{\text{err}}\rangle = (X_1 Z_1)(Z_1 X_1) \vert{}\psi_L\rangle = X_1 (Z_1^2) X_1 \vert{}\psi_L\rangle = \vert{}\psi_L\rangle
$$

---

## 7. Multi-Error pada Shor Code: Kapan Bisa dan Kapan Gagal?

### 7.1 Bukti langsung: 1 bit-flip dan 1 phase-flip berbeda qubit ($E = Z_4 X_1$)

1. **Sektor $Z$ ($g_1, \dots, g_6$):** Komutasi dengan $Z_4$; Blok 1 memberi $(-1, +1) \implies X_1$, blok lain $+1$.
2. **Sektor $X$ ($g_7, g_8$):** Komutasi dengan $X_1$; $Z_4$ anti-komutasi dengan keduanya $\implies (-1, -1) \implies Z$ di Blok 2 (dipilih $Z_4$).
3. **Koreksi:** $(X_1 Z_4)(Z_4 X_1)\vert{}\psi_L\rangle = \vert{}\psi_L\rangle$.

### 7.2 Struktur blok dan kegagalan 2 error sejenis

$$
\vert{}0_L\rangle = \underbrace{\left(\frac{\vert{}000\rangle + \vert{}111\rangle}{\sqrt{2}}\right)}_{\text{Blok 1 (qubit } 1, 2, 3\text{)}} \otimes \underbrace{\left(\frac{\vert{}000\rangle + \vert{}111\rangle}{\sqrt{2}}\right)}_{\text{Blok 2 (qubit } 4, 5, 6\text{)}} \otimes \underbrace{\left(\frac{\vert{}000\rangle + \vert{}111\rangle}{\sqrt{2}}\right)}_{\text{Blok 3 (qubit } 7, 8, 9\text{)}}
$$

- **2 bit-flip di blok yang sama ($X_1 X_2$):** Sindrom $(+1, -1)$ pada $(g_1, g_2)$, tertukar dengan $X_3 \implies$ *logical phase-flip*. (Sebaliknya, $X_1 X_4$ di blok berbeda masih bisa dikoreksi.)
- **2 phase-flip di blok yang berbeda ($Z_1 Z_4$):** Sindrom $(+1, -1)$ pada $(g_7, g_8)$, tertukar dengan $Z$ di Blok 3 ($Z_7$) $\implies$ *logical bit-flip*. (Sebaliknya, $Z_1 Z_2$ di blok yang sama adalah stabilizer $g_1$ sendiri.)

```glossary
# Jarak kode | Code Distance
**Notasi `[[n, k, d]]` dan Code Distance ($d$)** adalah Parameter standar sebuah kode kuantum:
- $n$: jumlah _physical qubit_ (Shor code: $n = 9$).
- $k$: jumlah _logical qubit_ yang disandikan (Shor code: $k = 1$).
- $d$ (_Code Distance_): bobot minimum operator Pauli non-trivial yang mengubah keadaan di $\mathcal{C}$ namun tetap komutasi dengan semua stabilizer (menghasilkan _logical error_ tanpa terdeteksi). Jumlah maksimal error sembarang yang pasti bisa dikoreksi adalah $t = \lfloor \frac{d-1}{2} \rfloor$. Untuk Shor code `[[9, 1, 3]]`, $d = 3$ sehingga $t = 1$
```
