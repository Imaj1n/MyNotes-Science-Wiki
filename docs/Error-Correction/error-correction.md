---
id: implementasi-shor-code
vaultId: Error-Correction
folderPath: Error-Correction
title: Shor-Code
tags: [Error-Correction, Quantum-Information]
updatedAt: "2026-12-31T05:44:33.767Z"
---

# Deteksi dan Koreksi Kesalahan *Bit-Flip* ($X$) pada Kode 3-Qubit

Keadaan awal tersandi adalah $\vert\psi_L\rangle = \alpha\vert 000\rangle + \beta\vert 111\rangle$. Misalkan kesalahan *bit-flip* ($X$) terjadi pada qubit kedua ($q_1$), sehingga keadaan berubah menjadi:

$$
\vert\psi_{\text{err}}\rangle = (I \otimes X \otimes I)(\alpha\vert 000\rangle + \beta\vert 111\rangle) = \alpha\vert 010\rangle + \beta\vert 101\rangle
$$

---

## 1. Interaksi dengan 2 *Ancilla* Sindrom ($a_0, a_1$)

Gabungkan sistem data dengan dua *ancilla* sindrom pada keadaan $\vert 00\rangle_{a_0 a_1}$:

$$
\vert\Psi_{\text{gabungan}}\rangle = (\alpha\vert 010\rangle + \beta\vert 101\rangle) \otimes \vert 00\rangle_{a_0 a_1}
$$

Kalikan masuk secara distributif agar setiap suku superposisi terlihat terpisah:

$$
\vert\Psi_{\text{gabungan}}\rangle = \alpha\big(\vert 010\rangle_{q_0 q_1 q_2} \otimes \vert 00\rangle_{a_0 a_1}\big) + \beta\big(\vert 101\rangle_{q_0 q_1 q_2} \otimes \vert 00\rangle_{a_0 a_1}\big)
$$

### 1.1 Pemeriksaan *Ancilla* Pertama ($a_0$): $\text{CNOT}_{q_1, a_0}\,\text{CNOT}_{q_0, a_0}$

Di sini $q_0$ dan $q_1$ bertindak sebagai kontrol, $a_0$ sebagai target, dan $a_1$ dikenai identitas $I_{a_1}$.

* **Langkah 1a — Terapkan $\text{CNOT}_{q_0, a_0}$:**
  * Pada suku $\alpha$: kontrol $q_0 = \vert 0\rangle \implies a_0$ dikenai $I$ ($\vert 0\rangle_{a_0} \to \vert 0\rangle_{a_0}$).
  * Pada suku $\beta$: kontrol $q_0 = \vert 1\rangle \implies a_0$ dikenai $X$ ($\vert 0\rangle_{a_0} \to X\vert 0\rangle_{a_0} = \vert 1\rangle_{a_0}$).
  * Hasil:

$$
\text{CNOT}_{q_0, a_0}\vert\Psi_{\text{gabungan}}\rangle = \alpha\big(\vert 010\rangle \otimes \vert 00\rangle_{a_0 a_1}\big) + \beta\big(\vert 101\rangle \otimes \vert 10\rangle_{a_0 a_1}\big)
$$

* **Langkah 1b — Terapkan $\text{CNOT}_{q_1, a_0}$:**
  * Pada suku $\alpha$: kontrol $q_1 = \vert 1\rangle \implies a_0$ dikenai $X$ ($\vert 0\rangle_{a_0} \to X\vert 0\rangle_{a_0} = \vert 1\rangle_{a_0}$).
  * Pada suku $\beta$: kontrol $q_1 = \vert 0\rangle \implies a_0$ dikenai $I$ ($\vert 1\rangle_{a_0} \to \vert 1\rangle_{a_0}$).
  * Hasil:

$$
\vert\Psi_{\text{sementara}}\rangle = \alpha\big(\vert 010\rangle \otimes \vert 10\rangle_{a_0 a_1}\big) + \beta\big(\vert 101\rangle \otimes \vert 10\rangle_{a_0 a_1}\big)
$$

Faktorkan keluar $\vert 10\rangle_{a_0 a_1}$:

$$
\vert\Psi_{\text{sementara}}\rangle = (\alpha\vert 010\rangle + \beta\vert 101\rangle) \otimes \vert 10\rangle_{a_0 a_1}
$$

### 1.2 Pemeriksaan *Ancilla* Kedua ($a_1$): $\text{CNOT}_{q_2, a_1}\,\text{CNOT}_{q_1, a_1}$

Di sini $q_1$ dan $q_2$ bertindak sebagai kontrol, $a_1$ sebagai target, dan $a_0$ tetap pada $\vert 1\rangle_{a_0}$. Jabarkan kembali:

$$
\vert\Psi_{\text{sementara}}\rangle = \alpha\big(\vert 010\rangle \otimes \vert 10\rangle_{a_0 a_1}\big) + \beta\big(\vert 101\rangle \otimes \vert 10\rangle_{a_0 a_1}\big)
$$

* **Langkah 2a — Terapkan $\text{CNOT}_{q_1, a_1}$:**
  * Pada suku $\alpha$: kontrol $q_1 = \vert 1\rangle \implies a_1$ dikenai $X$ ($\vert 0\rangle_{a_1} \to X\vert 0\rangle_{a_1} = \vert 1\rangle_{a_1}$).
  * Pada suku $\beta$: kontrol $q_1 = \vert 0\rangle \implies a_1$ dikenai $I$ ($\vert 0\rangle_{a_1} \to \vert 0\rangle_{a_1}$).
  * Hasil:

$$
\text{CNOT}_{q_1, a_1}\vert\Psi_{\text{sementara}}\rangle = \alpha\big(\vert 010\rangle \otimes \vert 11\rangle_{a_0 a_1}\big) + \beta\big(\vert 101\rangle \otimes \vert 10\rangle_{a_0 a_1}\big)
$$

* **Langkah 2b — Terapkan $\text{CNOT}_{q_2, a_1}$:**
  * Pada suku $\alpha$: kontrol $q_2 = \vert 0\rangle \implies a_1$ dikenai $I$ ($\vert 1\rangle_{a_1} \to \vert 1\rangle_{a_1}$).
  * Pada suku $\beta$: kontrol $q_2 = \vert 1\rangle \implies a_1$ dikenai $X$ ($\vert 0\rangle_{a_1} \to X\vert 0\rangle_{a_1} = \vert 1\rangle_{a_1}$).
  * Hasil:

$$
\vert\Psi_{\text{akhir}}\rangle = \alpha\big(\vert 010\rangle \otimes \vert 11\rangle_{a_0 a_1}\big) + \beta\big(\vert 101\rangle \otimes \vert 11\rangle_{a_0 a_1}\big)
$$

Faktorkan keluar $\vert 11\rangle_{a_0 a_1}$ menggunakan hukum distributif perkalian tensor:

$$
\vert\Psi_{\text{akhir}}\rangle = (\alpha\vert 010\rangle + \beta\vert 101\rangle) \otimes \vert 11\rangle_{a_0 a_1}
$$

*(Tidak ada fase minus yang muncul pada $\alpha$ maupun $\beta$ karena gerbang bekerja murni di basis komputasi $\{\vert 0\rangle, \vert 1\rangle\}$.)*

---

## 2. Pengukuran Sindrom & Koreksi

Keadaan data dan *ancilla* terpisah secara perkalian tensor (*unentangled*):

1. **Pengukuran:** Mengukur $(a_0, a_1)$ pasti menghasilkan **`11`** (probabilitas 100%), sedangkan superposisi $\alpha\vert 010\rangle + \beta\vert 101\rangle$ tetap utuh.
2. **Koreksi:** Tabel sindrom mengaitkan **`11`** dengan error pada $q_1$. Terapkan $I \otimes X \otimes I$:

$$
(I \otimes X \otimes I)(\alpha\vert 010\rangle + \beta\vert 101\rangle) = \alpha\vert 000\rangle + \beta\vert 111\rangle = \vert\psi_L\rangle
$$

---

---

## 3. Pola Sindrom, Jendela Geser, dan Matriks Cek Paritas ($H$)

Setiap bit sindrom adalah XOR (penjumlahan modulo 2) pasangan qubit bertetangga: $s_0 = q_0 \oplus q_1$ pada $a_0$ dan $s_1 = q_1 \oplus q_2$ pada $a_1$.

| Operator Error            | Qubit Rusak           | Keterkaitan Sensor                 | Sindrom$(a_0, a_1)$ | Nilai Eigen$(g_1, g_2)$ |
| :------------------------ | :-------------------- | :--------------------------------- | :-------------------: | :-----------------------: |
| $I \otimes I \otimes I$ | Tidak ada             | Tidak memicu sensor mana pun       |        `00`        |       $(+1, +1)$       |
| $X \otimes I \otimes I$ | $q_0$ (ujung kiri)  | Hanya sensor kiri ($a_0$)        |        `10`        |       $(-1, +1)$       |
| $I \otimes X \otimes I$ | $q_1$ (tengah)      | Kedua sensor ($a_0$ dan $a_1$) |        `11`        |       $(-1, -1)$       |
| $I \otimes I \otimes X$ | $q_2$ (ujung kanan) | Hanya sensor kanan ($a_1$)       |        `01`        |       $(+1, -1)$       |

### 3.1 Perkalian Matriks Modulo 2 ($\vec{s} = H\vec{e} \pmod 2$)

Dalam teori pengkodean (_coding theory_), pola ini diringkas menjadi sebuah matriks biner

$$
H = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} \begin{array}{l} \leftarrow a_0 \text{ (cek } q_0, q_1\text{)} \\ \leftarrow a_1 \text{ (cek } q_1, q_2\text{)} \end{array}
$$

1. **Error $X \otimes I \otimes I$ ($\vec{e} = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}$):**

$$
\vec{s} = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}\begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \end{pmatrix} \implies \mathbf{10} \quad (\text{kolom ke-1})
$$

2. **Error $I \otimes X \otimes I$ ($\vec{e} = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}$):**

$$
\vec{s} = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}\begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \end{pmatrix} \implies \mathbf{11} \quad (\text{kolom ke-2})
$$

3. **Error $I \otimes I \otimes X$ ($\vec{e} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$):**

$$
\vec{s} = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}\begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \end{pmatrix} \implies \mathbf{01} \quad (\text{kolom ke-3})
$$

### 3.2 Kegagalan pada 2 Error ($X_0 X_1$)

Untuk $X \otimes X \otimes I$ ($q_0$ dan $q_1$ rusak bersamaan), jumlahkan kolom ke-1 dan ke-2 modulo 2:

$$
\vec{s} = \text{Kolom } 1 + \text{Kolom } 2 = \begin{pmatrix} 1 \\ 0 \end{pmatrix} + \begin{pmatrix} 1 \\ 1 \end{pmatrix} = \begin{pmatrix} 2 \\ 1 \end{pmatrix} \equiv \begin{pmatrix} 0 \\ 1 \end{pmatrix} \pmod 2 \implies \mathbf{01}
$$

Hasil **`01`** sama persis dengan kolom ke-3 ($I \otimes I \otimes X$), sehingga sistem keliru mengira $q_2$ yang rusak.

# Proteksi *Phase-Flip* ($Z$) 3-Qubit dengan *Phase Kickback*

Kunci utamanya: gerbang CNOT menyalin bit di basis komputasi $\{\vert 0\rangle, \vert 1\rangle\}$. Untuk melindungi fase di basis Hadamard $\{\vert +\rangle, \vert -\rangle\}$, kita menyandikan keadaan di basis komputasi lalu memutarnya dengan $H^{\otimes 3}$, kemudian mendeteksi error *phase-flip* menggunakan *ancilla* ber-Hadamard dan *phase kickback*.

---

## 1. Ringkasan Hasil & Tabel Sindrom (Titik Acuan Awal)

Untuk error *phase-flip* pada 3 qubit $(q_1, q_2, q_3)$ dengan dua *ancilla* $(a_1, a_2)$ yang mengukur stabilizer $X_1 X_2$ dan $X_2 X_3$:

| Operator Error            | Qubit Rusak | Nilai Eigen$(X_1 X_2, X_2 X_3)$ | Sindrom$(a_1, a_2)$ | Operator Koreksi          |
| :------------------------ | :---------- | :-------------------------------: | :-------------------: | :------------------------ |
| $I \otimes I \otimes I$ | Tidak ada   |           $(+1, +1)$           |        `00`        | $I \otimes I \otimes I$ |
| $Z \otimes I \otimes I$ | $q_1$     |           $(-1, +1)$           |        `10`        | $Z \otimes I \otimes I$ |
| $I \otimes Z \otimes I$ | $q_2$     |           $(-1, -1)$           |        `11`        | $I \otimes Z \otimes I$ |
| $I \otimes I \otimes Z$ | $q_3$     |           $(+1, -1)$           |        `01`        | $I \otimes I \otimes Z$ |

Pada kasus $Z_2$ ($I \otimes Z \otimes I$), target sindrom adalah **`11`**, lalu koreksinya adalah $Z_2$.

---

## 2. Tahap Penyandian (*Encoding*) 3-Qubit

Mulai dari keadaan awal $\vert\Psi_0\rangle = (\alpha\vert 0\rangle + \beta\vert 1\rangle) \otimes \vert 00\rangle$:

1. **Gandakan basis dengan CNOT (tanpa *kickback*):** terapkan $\text{CNOT}_{1,2}$ lalu $\text{CNOT}_{1,3}$:

$$
\alpha\vert 000\rangle + \beta\vert 111\rangle
$$

2. **Putar ke basis Hadamard ($H^{\otimes 3}$):** karena $H\vert 0\rangle = \vert +\rangle$ dan $H\vert 1\rangle = \vert -\rangle$:

$$
\vert\psi_L\rangle = \alpha\vert +++\rangle + \beta\vert ---\rangle
$$

---

## 3. Terkena Error *Phase-Flip* ($Z_2$)

Terapkan $I \otimes Z \otimes I$. Karena $Z\vert +\rangle = \vert -\rangle$ dan $Z\vert -\rangle = \vert +\rangle$:

$$
\vert\psi_{\text{err}}\rangle = (I \otimes Z \otimes I)(\alpha\vert +++\rangle + \beta\vert ---\rangle) = \alpha\vert +-+\rangle + \beta\vert -+-\rangle
$$

---

## 4. Deteksi Error dengan *Phase Kickback* (Penjabaran 5-Qubit Runut)

### 4.1 Penambahan & Inisialisasi *Ancilla* ($a_1, a_2$)

Gabungkan data dengan dua *ancilla* pada $\vert 00\rangle_{a_1 a_2}$:

$$
\vert\Psi_0\rangle = (\alpha\vert +-+\rangle + \beta\vert -+-\rangle)_{q_1 q_2 q_3} \otimes \vert 00\rangle_{a_1 a_2}
$$

Terapkan $I^{\otimes 3} \otimes H_{a_1} \otimes H_{a_2}$ (dengan $\vert +\rangle = \dfrac{\vert 0\rangle + \vert 1\rangle}{\sqrt{2}}$):

$$
\vert\Psi_1\rangle = (\alpha\vert +-+\rangle + \beta\vert -+-\rangle)_{q_1 q_2 q_3} \otimes \vert +\rangle_{a_1} \otimes \vert +\rangle_{a_2}
$$

### 4.2 Interaksi dengan *Ancilla* Pertama ($a_1$): $\text{CNOT}_{a_1, q_1}$ lalu $\text{CNOT}_{a_1, q_2}$

Karena $a_2$ tidak disentuh pada tahap ini, jabarkan $\vert +\rangle_{a_1}$ dan distribusikan perkalian tensornya:

$$
\vert\Psi_1\rangle = \frac{1}{\sqrt{2}}\Big[\underbrace{(\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert 0\rangle_{a_1}}_{\text{Cabang } a_1 = 0} + \underbrace{(\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert 1\rangle_{a_1}}_{\text{Cabang } a_1 = 1}\Big] \otimes \vert +\rangle_{a_2}
$$

* **Cabang $a_1 = 0$:** kontrol $0 \implies$ target dikenai $I_1 I_2 I_3$ (tidak berubah).
* **Cabang $a_1 = 1$:** kontrol $1 \implies$ target dikenai $X_1 X_2 I_3$.

Tuliskan aksi kedua cabang:

$$
\vert\Psi_2\rangle = \frac{1}{\sqrt{2}}\Big[(I_1 I_2 I_3)(\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert 0\rangle_{a_1} + (X_1 X_2 I_3)(\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert 1\rangle_{a_1}\Big] \otimes \vert +\rangle_{a_2}
$$

Hitung aksi $X_1 X_2 I_3$ menggunakan $X\vert +\rangle = +\vert +\rangle$ dan $X\vert -\rangle = -\vert -\rangle$:

* $(X_1 X_2 I_3)\vert +-+\rangle = (X\vert +\rangle_1)\otimes(X\vert -\rangle_2)\otimes(I\vert +\rangle_3) = (+\vert +\rangle_1)\otimes(-\vert -\rangle_2)\otimes(+\vert +\rangle_3) = -\vert +-+\rangle$
* $(X_1 X_2 I_3)\vert -+-\rangle = (X\vert -\rangle_1)\otimes(X\vert +\rangle_2)\otimes(I\vert -\rangle_3) = (-\vert -\rangle_1)\otimes(+\vert +\rangle_2)\otimes(+\vert -\rangle_3) = -\vert -+-\rangle$

Gabungkan pada cabang $a_1 = 1$:

$$
(X_1 X_2 I_3)(\alpha\vert +-+\rangle + \beta\vert -+-\rangle) = -(\alpha\vert +-+\rangle + \beta\vert -+-\rangle)
$$

Substitusikan kembali dan faktorkan keluar $(\alpha\vert +-+\rangle + \beta\vert -+-\rangle)$:

$$
\begin{aligned}
\vert\Psi_2\rangle &= \frac{1}{\sqrt{2}}\Big[(\alpha\vert +-+\rangle + \beta\vert -+-\rangle)\otimes\vert 0\rangle_{a_1} - (\alpha\vert +-+\rangle + \beta\vert -+-\rangle)\otimes\vert 1\rangle_{a_1}\Big] \otimes \vert +\rangle_{a_2} \\
&= (\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \left(\frac{\vert 0\rangle_{a_1} - \vert 1\rangle_{a_1}}{\sqrt{2}}\right) \otimes \vert +\rangle_{a_2} \\
&= (\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert -\rangle_{a_1} \otimes \vert +\rangle_{a_2} = (\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert -+\rangle_{a_1 a_2}
\end{aligned}
$$

### 4.3 Interaksi dengan *Ancilla* Kedua ($a_2$): $\text{CNOT}_{a_2, q_2}$ lalu $\text{CNOT}_{a_2, q_3}$

Dengan pola distribusi yang sama pada $\vert +\rangle_{a_2} = \dfrac{\vert 0\rangle_{a_2} + \vert 1\rangle_{a_2}}{\sqrt{2}}$:

* Pada $\vert +-+\rangle$: $(X_2 X_3)\vert +-+\rangle = (-1)(+1)\vert +-+\rangle = -\vert +-+\rangle$.
* Pada $\vert -+-\rangle$: $(X_2 X_3)\vert -+-\rangle = (+1)(-1)\vert -+-\rangle = -\vert -+-\rangle$.

Tanda minus memantul ke $a_2$, mengubah $\vert +\rangle_{a_2} \to \vert -\rangle_{a_2}$:

$$
\vert\Psi_3\rangle = (\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert --\rangle_{a_1 a_2}
$$

### 4.4 Hadamard Penutup & Keadaan Akhir

Terapkan $I^{\otimes 3} \otimes H_{a_1} \otimes H_{a_2}$. Karena $H\vert -\rangle = \vert 1\rangle$:

$$
\vert\Psi_{\text{akhir}}\rangle = (\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert 11\rangle_{a_1 a_2}
$$

---

## 5. Pengukuran & Koreksi

1. **Pengukuran:** Mengukur $(a_1, a_2)$ menghasilkan sindrom **`11`** (menandakan $q_2$ berbeda dari kedua tetangganya).
2. **Koreksi:** Terapkan kembali $Z_2$ ($I \otimes Z \otimes I$):

$$
Z_2(\alpha\vert +-+\rangle + \beta\vert -+-\rangle) = \alpha\vert +++\rangle + \beta\vert ---\rangle = \vert\psi_L\rangle
$$

hasil akhir dinyataakan dalam tabel sebagai berikut

| Keadaan*Ancilla* (Sebelum $H$ Penutup) | Hasil Ukur*Ancilla* $(a_1, a_2)$ | Nilai Eigen$(X_1 X_2, X_2 X_3)$ |      Operator Error      | Qubit Rusak |     Operator Koreksi     |
| :----------------------------------------: | :----------------------------------: | :-------------------------------: | :-----------------------: | :---------: | :-----------------------: |
|            $\vert ++\rangle$            |                `00`                |           $(+1, +1)$           | $I \otimes I \otimes I$ |  Tidak ada  | $I \otimes I \otimes I$ |
|            $\vert -+\rangle$            |                `10`                |           $(-1, +1)$           | $Z \otimes I \otimes I$ |   $q_1$   | $Z \otimes I \otimes I$ |
|            $\vert --\rangle$            |                `11`                |           $(-1, -1)$           | $I \otimes Z \otimes I$ |   $q_2$   | $I \otimes Z \otimes I$ |
|            $\vert +-\rangle$            |                `01`                |           $(+1, -1)$           | $I \otimes I \otimes Z$ |   $q_3$   | $I \otimes I \otimes Z$ |

# LAMPIRAN

## A.1 Uji Kegagalan: Membalik Arah CNOT pada Deteksi *Phase-Flip*

Jika arah gerbang CNOT dibalik menjadi $\text{CNOT}_{q_1, a_1}$ dan $\text{CNOT}_{q_2, a_1}$ (qubit data sebagai kontrol, *ancilla* sebagai target), dua hal fatal terjadi:

1. *Ancilla* $a_1$ gagal mendeteksi error *phase-flip*.
2. Keadaan superposisi $\alpha$ dan $\beta$ pada qubit data rusak karena terbelit (*entangled*) dengan $a_1$.

Bukti aljabarnya dimulai dari keadaan:

$$
\vert\Psi_1\rangle = (\alpha\vert +-+\rangle + \beta\vert -+-\rangle)_{q_1 q_2 q_3} \otimes \vert ++\rangle_{a_1 a_2}
$$

---

## 1. Identitas Aksi $\text{CNOT}_{q,a}$ pada Basis $\{\vert +\rangle, \vert -\rangle\}$

Untuk satu gerbang $\text{CNOT}_{q,a}$ (kontrol $q$, target $a$), karena $\vert +\rangle_a = \dfrac{\vert 0\rangle_a + \vert 1\rangle_a}{\sqrt{2}}$ memenuhi $X\vert +\rangle_a = +\vert +\rangle_a$:

$$
\text{CNOT}_{q,a}\big(\vert \pm\rangle_q \otimes \vert +\rangle_a\big) = \frac{1}{\sqrt{2}}\big(\vert 0\rangle_q \otimes I\vert +\rangle_a \pm \vert 1\rangle_q \otimes X\vert +\rangle_a\big) = \vert \pm\rangle_q \otimes \vert +\rangle_a
$$

Akibatnya, jika $a_1$ berada di $\vert +\rangle_{a_1}$, pasangan $\text{CNOT}_{q_1, a_1}$ dan $\text{CNOT}_{q_2, a_1}$ tidak mengubah apa pun.

---

## 2. Jika *Ancilla* $a_1$ Dibiarkan di $\vert 0\rangle_{a_1}$ (Tanpa Gerbang $H$ Awal)

Misalkan keadaan awalnya adalah:

$$
\vert\Psi_{\text{uji}}\rangle = (\alpha\vert +-+\rangle + \beta\vert -+-\rangle) \otimes \vert 0\rangle_{a_1}
$$

Uraikan $\vert 0\rangle_{a_1} = \dfrac{\vert +\rangle_{a_1} + \vert -\rangle_{a_1}}{\sqrt{2}}$:

$$
\vert\Psi_{\text{uji}}\rangle = \frac{1}{\sqrt{2}}(\alpha\vert +-+\rangle + \beta\vert -+-\rangle)\vert +\rangle_{a_1} + \frac{1}{\sqrt{2}}(\alpha\vert +-+\rangle + \beta\vert -+-\rangle)\vert -\rangle_{a_1}
$$

Terapkan $\text{CNOT}_{q_1, a_1}$ lalu $\text{CNOT}_{q_2, a_1}$ (kontrol $q_1, q_2$; target $a_1$):

* **Cabang $\vert +\rangle_{a_1}$:** $X\vert +\rangle_{a_1} = +\vert +\rangle_{a_1}$ $\implies$ tidak ada *kickback*; data tetap $\alpha\vert +-+\rangle + \beta\vert -+-\rangle$.
* **Cabang $\vert -\rangle_{a_1}$:** $X\vert -\rangle_{a_1} = -\vert -\rangle_{a_1}$ $\implies$ terjadi *kickback* balik ke $q_1$ dan $q_2$ (membalik $\vert +\rangle \leftrightarrow \vert -\rangle$ pada $q_1, q_2$):
  * $\vert +-+\rangle \longrightarrow \vert -++\rangle$
  * $\vert -+-\rangle \longrightarrow \vert +--\rangle$

Hasilnya terbelit (*entangled*):

$$
\vert\Psi_{\text{rusak}}\rangle = \frac{1}{\sqrt{2}}\big(\alpha\vert +-+\rangle + \beta\vert -+-\rangle\big)\vert +\rangle_{a_1} + \frac{1}{\sqrt{2}}\big(\alpha\vert -++\rangle + \beta\vert +--\rangle\big)\vert -\rangle_{a_1}
$$

---

## 3. Dampak Saat *Ancilla* $a_1$ Diukur

Substitusikan kembali $\vert \pm\rangle_{a_1} = \dfrac{\vert 0\rangle_{a_1} \pm \vert 1\rangle_{a_1}}{\sqrt{2}}$:

$$
\vert\Psi_{\text{rusak}}\rangle = \frac{1}{2}\Big[\alpha\big(\vert +-+\rangle + \vert -++\rangle\big) + \beta\big(\vert -+-\rangle + \vert +--\rangle\big)\Big]\vert 0\rangle_{a_1} + \frac{1}{2}\Big[\alpha\big(\vert +-+\rangle - \vert -++\rangle\big) + \beta\big(\vert -+-\rangle - \vert +--\rangle\big)\Big]\vert 1\rangle_{a_1}
$$

* **Sindrom acak 50:50:** peluang terukur `0` dan `1` sama-sama 50%, tanpa bergantung pada ada atau tidaknya error $Z_2$.
* **Kerusakan data permanen:** superposisi awal tercampur dengan komponen error palsu ($\vert -++\rangle$ dan $\vert +--\rangle$) sehingga tidak dapat dipulihkan.

# Rangkaian Lengkap *Shor's 9-Qubit Code* (17 Qubit: 9 Data + 8 *Ancilla*)

Untuk menyatukan mesin *bit-flip* dan *phase-flip* menjadi kode koreksi kesalahan kuantum penuh (*Shor's 9-qubit code*), kita memakai **9 qubit data** ($q_1, \dots, q_9$) yang terbagi menjadi 3 blok (masing-masing 3 qubit) dan **8 qubit *ancilla* sindrom** ($a_1, \dots, a_8$):

* **Sektor *bit-flip* ($a_1 \dots a_6$):** 2 *ancilla* per blok untuk mengecek paritas $Z$ antar-qubit bertetangga (CNOT biasa: data $\to$ *ancilla*).
* **Sektor *phase-flip* ($a_7, a_8$):** 2 *ancilla* untuk mengecek paritas $X$ antar-blok (*phase kickback*: $H \to \text{CNOT}_{\text{ancilla}\to\text{data}} \to H$).

---

## 1. Tahap Penyandian (*Encoding*): 1 Qubit $\to$ 9 Qubit

Mulai dari keadaan awal $\vert\Psi_0\rangle = (\alpha\vert 0\rangle + \beta\vert 1\rangle)_{q_1} \otimes \vert 0\rangle^{\otimes 8}_{q_2 \dots q_9}$:

### 1.1 Lapisan Luar (*Phase-Flip Encoding*)

Terapkan $\text{CNOT}_{1,4}$ dan $\text{CNOT}_{1,7}$, dilanjutkan gerbang Hadamard pada kepala tiap blok ($H_1 H_4 H_7$):

$$
\vert\Psi_1\rangle = (H_1 H_4 H_7)\,\text{CNOT}_{1,7}\,\text{CNOT}_{1,4}\vert\Psi_0\rangle = \alpha\vert +++\rangle_{1,4,7} + \beta\vert ---\rangle_{1,4,7}
$$

*(Qubit lainnya masih berada di $\vert 0\rangle$.)*

### 1.2 Lapisan Dalam (*Bit-Flip Encoding* di Tiap Blok)

Terapkan pasangan CNOT di dalam:

* Blok 1: $\text{CNOT}_{1,2}\,\text{CNOT}_{1,3}$
* Blok 2: $\text{CNOT}_{4,5}\,\text{CNOT}_{4,6}$
* Blok 3: $\text{CNOT}_{7,8}\,\text{CNOT}_{7,9}$

Hasilnya adalah keadaan logis 9-qubit:

$$
\vert\psi_L\rangle = \alpha\vert +\rangle_B \vert +\rangle_B \vert +\rangle_B + \beta\vert -\rangle_B \vert -\rangle_B \vert -\rangle_B
$$

dengan definisi basis blok 3-qubit:

$$
\vert +\rangle_B = \frac{\vert 000\rangle + \vert 111\rangle}{\sqrt{2}}, \qquad \vert -\rangle_B = \frac{\vert 000\rangle - \vert 111\rangle}{\sqrt{2}}
$$

---

## 2. Serangan Error Gabungan pada Qubit 2 ($Y_2 = i Z_2 X_2$)

Misalkan qubit ke-2 (di Blok 1) terkena *bit-flip* sekaligus *phase-flip*, yaitu $Y_2 = i Z_2 X_2$ (faktor fase global $i$ disimpan/diabaikan karena tidak mengubah probabilitas sindrom):

$$
\vert\psi_{\text{err}}\rangle = Z_2 X_2 \vert\psi_L\rangle
$$

Hitung aksi $Z_2 X_2$ pada basis blok 1 (menggunakan $X_2\vert 000\rangle = \vert 010\rangle$, $X_2\vert 111\rangle = \vert 101\rangle$, serta $Z_2\vert 010\rangle = -\vert 010\rangle$ dan $Z_2\vert 101\rangle = +\vert 101\rangle$):

* **Pada $\vert +\rangle_B$:**

$$
Z_2 X_2 \vert +\rangle_B = Z_2\left(\frac{\vert 010\rangle + \vert 101\rangle}{\sqrt{2}}\right) = \frac{-\vert 010\rangle + \vert 101\rangle}{\sqrt{2}} = -\left(\frac{\vert 010\rangle - \vert 101\rangle}{\sqrt{2}}\right)
$$

* **Pada $\vert -\rangle_B$:**

$$
Z_2 X_2 \vert -\rangle_B = Z_2\left(\frac{\vert 010\rangle - \vert 101\rangle}{\sqrt{2}}\right) = \frac{-\vert 010\rangle - \vert 101\rangle}{\sqrt{2}} = -\left(\frac{\vert 010\rangle + \vert 101\rangle}{\sqrt{2}}\right)
$$

Substitusikan ke $\vert\psi_L\rangle$:

$$
\vert\psi_{\text{err}}\rangle = -\alpha\left(\frac{\vert 010\rangle - \vert 101\rangle}{\sqrt{2}}\right)\vert +\rangle_B \vert +\rangle_B - \beta\left(\frac{\vert 010\rangle + \vert 101\rangle}{\sqrt{2}}\right)\vert -\rangle_B \vert -\rangle_B
$$

---

## 3. Evolusi dengan 8 *Ancilla* Sindrom ($a_1, \dots, a_8$)

Gabungkan data dengan 8 *ancilla* pada $\vert 0\rangle^{\otimes 8}$. Secara umum, operator sindrom memakai proyektor ortogonal untuk setiap stabilizer $g_k$:

$$
U_{\text{sindrom}} = \prod_{k=1}^{8}\left[\left(\frac{I + g_k}{2}\right)\otimes I_{a_k} + \left(\frac{I - g_k}{2}\right)\otimes X_{a_k}\right]
$$

Karena $\vert\psi_{\text{err}}\rangle$ adalah vektor eigen serentak dari seluruh $g_1, \dots, g_8$, dari 256 kemungkinan proyeksi hanya satu cabang yang tak-nol:

$$
\vert\Psi_{\text{akhir}}\rangle = \left[\prod_{k=1}^{8}\left(\frac{I + (-1)^{s_k} g_k}{2}\right)\vert\psi_{\text{err}}\rangle\right] \otimes \vert s_1 s_2 s_3 s_4 s_5 s_6\, s_7 s_8\rangle_{a_1 \dots a_8}
$$

### 3.1 Sektor *Bit-Flip* ($a_1 \dots a_6$, CNOT Data $\to$ *Ancilla*)

| *Ancilla* | Stabilizer$g_k$ | Evaluasi pada$\vert\psi_{\text{err}}\rangle$                  | Nilai Eigen | Bit$s_k$ |
| :---------: | :---------------: | :-------------------------------------------------------------- | :---------: | :--------: |
|   $a_1$   |    $Z_1 Z_2$    | Blok 1 ($\vert 010\rangle, \vert 101\rangle$): paritas ganjil |   $-1$   |   `1`   |
|   $a_2$   |    $Z_2 Z_3$    | Blok 1 ($\vert 010\rangle, \vert 101\rangle$): paritas ganjil |   $-1$   |   `1`   |
|   $a_3$   |    $Z_4 Z_5$    | Blok 2 utuh: paritas genap                                      |   $+1$   |   `0`   |
|   $a_4$   |    $Z_5 Z_6$    | Blok 2 utuh: paritas genap                                      |   $+1$   |   `0`   |
|   $a_5$   |    $Z_7 Z_8$    | Blok 3 utuh: paritas genap                                      |   $+1$   |   `0`   |
|   $a_6$   |    $Z_8 Z_9$    | Blok 3 utuh: paritas genap                                      |   $+1$   |   `0`   |

### 3.2 Sektor *Phase-Flip* ($a_7, a_8$, *Phase Kickback* $H \to \text{CNOT}_{\text{ancilla}\to\text{data}} \to H$)

| *Ancilla* |       Stabilizer$g_k$       | Evaluasi pada$\vert\psi_{\text{err}}\rangle$                                                                                                                          | Nilai Eigen | Bit$s_k$ |
| :---------: | :----------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------: | :--------: |
|   $a_7$   | $(X_1 X_2 X_3)(X_4 X_5 X_6)$ | Blok 1 kena*phase-flip* ($-1$ pada $\alpha$, $+1$ pada $\beta$); Blok 2 ($+1$ pada $\alpha$, $-1$ pada $\beta$) $\implies (-1)(+1) = (+1)(-1) = -1$ |   $-1$   |   `1`   |
|   $a_8$   | $(X_4 X_5 X_6)(X_7 X_8 X_9)$ | Blok 2 & 3 utuh$\implies (+1)(+1) = (-1)(-1) = +1$                                                                                                                    |   $+1$   |   `0`   |

---

## 4. Keadaan Akhir, Pengukuran, dan Pemulihan

Keadaan gabungan tepat sebelum pengukuran:

$$
\vert\Psi_{\text{akhir}}\rangle = \vert\psi_{\text{err}}\rangle \otimes \vert\underbrace{11}_{\text{Blok 1}}\,\underbrace{00}_{\text{Blok 2}}\,\underbrace{00}_{\text{Blok 3}}\,\underbrace{10}_{\text{Fase}}\rangle_{a_1 \dots a_8}
$$

1. **Pengukuran 8 *ancilla*:** menghasilkan string klasik **`11000010`** dengan probabilitas 100%, tanpa meruntuhkan $\vert\psi_{\text{err}}\rangle$.
2. **Dekode sindrom:**
   * `11` di Blok 1 $\implies$ terapkan $X_2$.
   * `00` di Blok 2 & 3 $\implies$ terapkan $I$.
   * `10` di sektor fase $\implies$ ada *phase-flip* di Blok 1 $\implies$ terapkan $Z_2$ (secara logis setara dengan $Z_1$ atau $Z_3$ pada blok yang sama, namun untuk membatalkan $Y_2 = i Z_2 X_2$ secara lokal kita pilih $Z_2$).
3. **Operasi koreksi ($R = X_2 Z_2$):**

$$
R\vert\psi_{\text{err}}\rangle = (X_2 Z_2)(Z_2 X_2)\vert\psi_L\rangle = X_2(Z_2^2)X_2\vert\psi_L\rangle = X_2^2\vert\psi_L\rangle = \vert\psi_L\rangle
$$

Seluruh 9 qubit kembali ke $\vert\psi_L\rangle$ tanpa pernah mengetahui nilai $\alpha$ maupun $\beta$.

misal di error berikut

| *Ancilla* | Sektor                | Stabilizer$g_k$              | Nilai Eigen | Nilai*Ancilla* (Bit Sindrom $s_k$) | Makna / Koreksi                                                                |
| :---------: | :-------------------- | :----------------------------- | :---------: | :------------------------------------: | :----------------------------------------------------------------------------- |
|   $a_1$   | *Bit-flip* (Blok 1) | $Z_1 Z_2$                    |   $-1$   |                 `1`                 | Paritas$(q_1, q_2)$ ganjil                                                   |
|   $a_2$   | *Bit-flip* (Blok 1) | $Z_2 Z_3$                    |   $-1$   |                 `1`                 | Paritas$(q_2, q_3)$ ganjil $\to$ bersama $a_1$ (`11`): koreksi $X_2$ |
|   $a_3$   | *Bit-flip* (Blok 2) | $Z_4 Z_5$                    |   $+1$   |                 `0`                 | Paritas$(q_4, q_5)$ genap                                                    |
|   $a_4$   | *Bit-flip* (Blok 2) | $Z_5 Z_6$                    |   $+1$   |                 `0`                 | Paritas$(q_5, q_6)$ genap $\to$ bersama $a_3$ (`00`): $I$            |
|   $a_5$   | *Bit-flip* (Blok 3) | $Z_7 Z_8$                    |   $+1$   |                 `0`                 | Paritas$(q_7, q_8)$ genap                                                    |
|   $a_6$   | *Bit-flip* (Blok 3) | $Z_8 Z_9$                    |   $+1$   |                 `0`                 | Paritas$(q_8, q_9)$ genap $\to$ bersama $a_5$ (`00`): $I$            |
|   $a_7$   | *Phase-flip*        | $(X_1 X_2 X_3)(X_4 X_5 X_6)$ |   $-1$   |                 `1`                 | Blok 1 berbeda fase dari Blok 2                                                |
|   $a_8$   | *Phase-flip*        | $(X_4 X_5 X_6)(X_7 X_8 X_9)$ |   $+1$   |                 `0`                 | Blok 2 & 3 sefase$\to$ bersama $a_7$ (`10`): koreksi $Z_2$             |
