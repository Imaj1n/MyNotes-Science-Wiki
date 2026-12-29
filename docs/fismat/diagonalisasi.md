---
id: Diagonalisasi
vaultId: fismat
folderPath: fismat
title: Diagonalisasi 2 Matriks Secara Serentak
tags: [fismat, diagonalisasi]
updatedAt: "2026-12-29T14:05:14.400Z"
---

Berikut adalah pembuktian lengkap langkah demi langkah dari kerangka empat tahap tersebut, dengan menjabarkan setiap penurunan aljabar yang rumpang:

### 1. Peran Syarat 1 ($\mathbf{G}$ Simetris) — Eksistensi Basis Ortonormal

Berdasarkan Teorema Spektral untuk Matriks Simetris Riil, setiap matriks riil yang memenuhi $\mathbf{G}^T = \mathbf{G}$ dijamin memiliki:

- Semua nilai eigen ($\lambda_i$) bernilai riil.
- Vektor-vektor eigen $\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_n$ yang saling ortonormal ($\mathbf{v}_i^T \mathbf{v}_j = \delta_{ij}$, setelah dinormalisasi atau melalui proses Gram-Schmidt bila terdapat nilai eigen kembar).

Susun vektor-vektor eigen ortonormal tersebut sebagai kolom-kolom matriks $\mathbf{R} = \begin{bmatrix} \mathbf{v}_1 & \mathbf{v}_2 & \cdots & \mathbf{v}_n \end{bmatrix}$. Karena kolom-kolomnya saling ortonormal, maka:

$$
\mathbf{R}^T \mathbf{R} = \mathbf{I} \implies \mathbf{R}^T = \mathbf{R}^{-1}
$$

Dari persamaan nilai eigen $\mathbf{G}\mathbf{v}_i = \lambda_i \mathbf{v}_i$, perkalian matriks $\mathbf{G}\mathbf{R}$ menjadi:

$$
\mathbf{G}\mathbf{R} = \mathbf{G}\begin{bmatrix} \mathbf{v}_1 & \cdots & \mathbf{v}_n \end{bmatrix} = \begin{bmatrix} \lambda_1 \mathbf{v}_1 & \cdots & \lambda_n \mathbf{v}_n \end{bmatrix} = \mathbf{R}\mathbf{D}_K
$$

dengan $\mathbf{D}_K = \operatorname{diag}(\lambda_1, \lambda_2, \dots, \lambda_n)$. Dengan mengalikan kedua ruas dari kiri oleh $\mathbf{R}^T$, diperoleh diagonalisasi ortogonal bagi $\mathbf{G}$:

$$
\mathbf{R}^T \mathbf{G} \mathbf{R} = \mathbf{R}^T \mathbf{R} \mathbf{D}_K = \mathbf{D}_K = \begin{pmatrix} \lambda_1 & 0 & \cdots & 0 \\ 0 & \lambda_2 & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \lambda_n \end{pmatrix}
$$

### 2. Peran Syarat 2 ($\mathbf{G}$ Definit Positif) — Eksistensi Matriks Penskalaan ($\mathbf{D}_K^{-1/2}$)

Definisi matriks definit positif adalah $\mathbf{x}^T \mathbf{G} \mathbf{x} > 0$ untuk setiap vektor tak-nol $\mathbf{x} \neq \mathbf{0}$. Jika dipilih $\mathbf{x} = \mathbf{v}_i$ (vektor eigen dari $\mathbf{G}$ yang memenuhi $\mathbf{G}\mathbf{v}_i = \lambda_i \mathbf{v}_i$ dan $\mathbf{v}_i \neq \mathbf{0}$), maka:

$$
\mathbf{v}_i^T \mathbf{G} \mathbf{v}_i = \mathbf{v}_i^T (\lambda_i \mathbf{v}_i) = \lambda_i (\mathbf{v}_i^T \mathbf{v}_i) = \lambda_i \Vert{}\mathbf{v}_i\Vert{}^2 > 0
$$

Karena $\Vert{}\mathbf{v}_i\Vert{}^2 > 0$ (bahkan $\Vert{}\mathbf{v}_i\Vert{}^2 = 1$ karena $\mathbf{v}_i$ ortonormal), terbukti bahwa semua nilai eigen $\lambda_i > 0$ (positif tegas). Hal ini menjamin akar kuadratnya $\sqrt{\lambda_i}$ bernilai riil dan tak-nol, sehingga matriks diagonal $\mathbf{D}_K^{-1/2}$ terdefinisi secara riil tanpa pembagian dengan nol:

$$
\mathbf{D}_K^{-1/2} = \begin{pmatrix} \frac{1}{\sqrt{\lambda_1}} & 0 & \cdots & 0 \\ 0 & \frac{1}{\sqrt{\lambda_2}} & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & \frac{1}{\sqrt{\lambda_n}} \end{pmatrix}
$$

Perhatikan bahwa karena $\mathbf{D}_K^{-1/2}$ berbentuk diagonal, maka $(\mathbf{D}_K^{-1/2})^T = \mathbf{D}_K^{-1/2}$ dan $\mathbf{D}_K^{-1/2} \mathbf{D}_K \mathbf{D}_K^{-1/2} = \mathbf{I}$.

Dengan mendefinisikan transformasi $\mathbf{P}_1 = \mathbf{R}\mathbf{D}_K^{-1/2}$, matriks $\mathbf{G}$ tereduksi menjadi matriks identitas:

$$
\mathbf{P}_1^T \mathbf{G} \mathbf{P}_1 = (\mathbf{R}\mathbf{D}_K^{-1/2})^T \mathbf{G} (\mathbf{R}\mathbf{D}_K^{-1/2}) = (\mathbf{D}_K^{-1/2})^T (\mathbf{R}^T \mathbf{G} \mathbf{R}) \mathbf{D}_K^{-1/2} = \mathbf{D}_K^{-1/2} \mathbf{D}_K \mathbf{D}_K^{-1/2} = \mathbf{I}
$$

### 3. Peran Syarat 1 pada Matriks Kedua ($\mathbf{M}$ Simetris)

Ketika transformasi $\mathbf{P}_1$ yang sama diterapkan pada matriks kedua $\mathbf{M}$ (yang simetris,  $\mathbf{M}^T = \mathbf{M}$), terbentuk matriks baru $\tilde{\mathbf{M}} = \mathbf{P}_1^T \mathbf{M} \mathbf{P}_1$. Kita membuktikan bahwa $\tilde{\mathbf{M}}$ tetap simetris dengan mengambil transposenya menggunakan sifat $(\mathbf{A}\mathbf{B}\mathbf{C})^T = \mathbf{C}^T \mathbf{B}^T \mathbf{A}^T$:

$$
\tilde{\mathbf{M}}^T = (\mathbf{P}_1^T \mathbf{M} \mathbf{P}_1)^T = \mathbf{P}_1^T \mathbf{M}^T (\mathbf{P}_1^T)^T = \mathbf{P}_1^T \mathbf{M} \mathbf{P}_1 = \tilde{\mathbf{M}}
$$

Karena $\tilde{\mathbf{M}}^T = \tilde{\mathbf{M}}$ terbukti simetris riil, Teorema Spektral kembali berlaku padanya. Artinya, pasti ada matriks ortogonal kedua $\mathbf{S}$ (yang memenuhi $\mathbf{S}^T \mathbf{S} = \mathbf{I}$) yang dapat mendiagonalisasi $\tilde{\mathbf{M}}$:

$$
\mathbf{S}^T \tilde{\mathbf{M}} \mathbf{S} = \mathbf{D}_M = \operatorname{diag}(\mu_1, \mu_2, \dots, \mu_n)
$$

dengan $\mu_1, \dots, \mu_n \in \mathbb{R}$ adalah nilai-nilai eigen dari $\tilde{\mathbf{M}}$.

### 4. Penggabungan Transformasi Total ($\mathbf{P} = \mathbf{P}_1\mathbf{S}$)

Dengan menggabungkan seluruh tahapan menjadi satu matriks transformasi tunggal $\mathbf{P} = \mathbf{P}_1\mathbf{S} = \mathbf{R}\mathbf{D}_K^{-1/2}\mathbf{S}$ (yang pasti invertibel karena merupakan hasil kali tiga matriks invertibel), kedua matriks menjadi diagonal secara bersamaan:

- **Pada matriks pertama ($\mathbf{G}$):**

  $$
  \mathbf{P}^T \mathbf{G} \mathbf{P} = (\mathbf{P}_1 \mathbf{S})^T \mathbf{G} (\mathbf{P}_1 \mathbf{S}) = \mathbf{S}^T (\mathbf{P}_1^T \mathbf{G} \mathbf{P}_1) \mathbf{S} = \mathbf{S}^T \mathbf{I} \mathbf{S} = \mathbf{S}^T \mathbf{S} = \mathbf{I}
  $$
- **Pada matriks kedua ($\mathbf{M}$):**

  $$
  \mathbf{P}^T \mathbf{M} \mathbf{P} = (\mathbf{P}_1 \mathbf{S})^T \mathbf{M} (\mathbf{P}_1 \mathbf{S}) = \mathbf{S}^T (\mathbf{P}_1^T \mathbf{M} \mathbf{P}_1) \mathbf{S} = \mathbf{S}^T \tilde{\mathbf{M}} \mathbf{S} = \mathbf{D}_M
  $$

Dengan demikian, transformasi kongruen oleh $\mathbf{P}$ mereduksi $\mathbf{G}$ menjadi $\mathbf{I}$ dan $\mathbf{M}$ menjadi matriks diagonal $\mathbf{D}_M$ secara serentak ($\mathbf{q} = \mathbf{P}\boldsymbol{\eta}$, sehingga bentuk kuadratiknya $\mathbf{q}^T \mathbf{G}\mathbf{q} = \boldsymbol{\eta}^T \mathbf{I}\boldsymbol{\eta}$ dan $\mathbf{q}^T \mathbf{M}\mathbf{q} = \boldsymbol{\eta}^T \mathbf{D}_M\boldsymbol{\eta}$ terdekople).  $\blacksquare$
