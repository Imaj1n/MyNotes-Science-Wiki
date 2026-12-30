---
id: contoh-catatan
vaultId: catatan
folderPath: catatan
title: Contoh Catatan
tags: [contoh, latex, python, sympy]
updatedAt: "2026-12-29T00:00:00Z"
---
# Template Artikel
## Parabola & Garis: Eksplorasi Interaktif

Huruf bergaris titik-titik biru pada rumus bisa **ditarik ke kiri/kanan**, dan grafik berubah seketika. Arahkan kursor ke hurufnya untuk melihat nilainya saat ini.

$$f(x) = \htmlData{param=a}{a}\ x^2 + \htmlData{param=c}{c}$$

$$g(x) = \htmlData{param=m}{m}\ x - 2$$

```graph
a = 1 [-3, 3]
c = 0 [-5, 5]
m = 0.5 [-3, 3]
f(x) = a*x^2 + c
g(x) = m*x - 2
```

## Apa yang terjadi?

Parameter $\htmlData{param=a}{a}$ mengatur kelengkungan, $\htmlData{param=c}{c}$ menggeser puncak ke atas-bawah, dan $\htmlData{param=m}{m}$ memutar garis. Cari nilai di mana kedua kurva berpotongan.

kemudian juga 
$$\fn{f(x) = x^{2}}$$

Dengan $x = \var{x = 3 [-10, 10]}$ maka $f(\var{x}) = \val{f(x)}$.

Hasilnya bisa dipakai di rumus lain: $y = \calc{y = f(x) + 1}$, sehingga $y^{2} = \val{y^{2}}$.
selanjutnya, pada kasus lainnya di masalah random variabel $x = \var{x = 2 [0, 10]}$, $\rv{z \sim Normal(x, 1)}$, $P(z<3) = \val{normcdf(3, x, 1)}$

> Tahan Ctrl dan scroll pada grafik untuk zoom, seret untuk menggeser.

## Slide Rumus: Penurunan Rumus abc

Klik **bagian kiri** rumus untuk mundur, **bagian kanan** untuk maju (atau pakai tombol ← → setelah diklik).

```steps
title: Rumus abc
ax^2+bx+c=0 | Persamaan kuadrat
x^2+\frac{b}{a}x+\frac{c}{a}=0 | Jadikan koefisien utama 1.
x^2+\frac{b}{a}x=-\frac{c}{a} | Pindahkan konstanta ke ruas kanan.
x^2+\frac{b}{a}x+\frac{b^2}{4a^2}=\frac{b^2}{4a^2}-\frac{c}{a} | Lengkapi kuadrat: tambahkan (b/2a)² di kedua ruas.
\left(x+\frac{b}{2a}\right)^2=\frac{b^2-4ac}{4a^2} | Ruas kiri menjadi kuadrat sempurna.
x+\frac{b}{2a}=\pm\frac{\sqrt{b^2-4ac}}{2a} | Tarik akar kuadrat kedua ruas.
x=-\frac{b}{2a}\pm\frac{\sqrt{b^2-4ac}}{2a} | Pindahkan b/2a ke ruas kanan.
x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}
```



## Simulasi Numerik

eksekusi kode python secara langsung

```python
import numpy as np
import matplotlib.pyplot as plt

L = 1.0
x = np.linspace(0, L, 200)
psi_1 = np.sqrt(2/L) * np.sin(1 * np.pi * x / L)

plt.figure(figsize=(6, 3))
plt.plot(x, psi_1**2, label='$|\\Psi_1|^2$', color='gold')
plt.title('Kerapatan Probabilitas Kuantum')
plt.grid(True, alpha=0.3)
plt.show()
```
atau listing code yang lain
```markdown
\begin{enumerate}

\item List1
\item List2
\item List3

\end{enumerate}
```

## Input Gambar

Untuk memasukkan gambar ke dalam artikel, Anda dapat mengunggahnya secara langsung atau menyisipkan tautan URL. 

![Kerapatan Probabilitas Kuantum](https://images.unsplash.com/photo-1635070041078-e363dbe005cb?auto=format&fit=crop&w=800&q=80)

![Gambar dari Imgur](https://i.imgur.com/CxPnd8h.png)

> **Fitur Editor:** Di editor artikel, Anda cukup menekan **Ctrl+V** untuk menempelkan (*paste*) gambar dari clipboard. Sistem akan otomatis mengompresi ukuran berkas dan mengunggahnya ke penyimpan cloud.

## Sistem Tabel

kemudian sistem tabel dapat ditulis sebagai berikut 

| Parameter | Simbol | Nilai Default | Satuan | Keterangan |
| :--- | :---: | :---: | :---: | :--- |
| Konstanta Planck Reduksi | $$\hbar$$ | $$1.054 \times 10^{-34}$$ | $$\text{J}\cdot\text{s}$$ | Skala kuantum dasar |
| Massa Elektron | $$m_e$$ | $$9.109 \times 10^{-31}$$ | $$\text{kg}$$ | Massa rehat elektron |
| Lebar Sumur Potensial | $$L$$ | $$1.0$$ | $$\text{nm}$$ | Dimensi spasial |

# Tag ID dan Listing Multicode

Teks dengan tag #Deret dan link [[Fismat|Solusi Deret]] atau [[yang lainnya]].
Kemudian disini ada update card tertentu misal

> [!theorem] Pythagoras
> Untuk segitiga siku-siku berlaku $a^2+b^2=c^2$.
atau
::: definition Ruang Hilbert
Ruang vektor kompleks dengan **hasil kali dalam** lengkap.

$$\langle\psi|\phi\rangle = \sum_i \psi_i^*\phi_i$$
:::
dan masih banyak lainnya
::: proof
Ambil segitiga siku-siku ... lihat [[persamaan-schrodinger]].
:::

> [!warning]- Awas, terlipat
> Isi terlipat dengan kode:
>
> ```cpp
> int x = 1;
> ```

::: info Bersarang
Luar

::: tip Dalam
Isi dalam
:::

Setelah dalam
:::

Kemudian listing code sekarang bisa di beberapa bahasa pemrograman seperti C++, Latex, Julia, dan juga JS.


```glossary
# istilah | alias
Definisi dengan rumus $E=mc^2$ dan [tautan](https://example.org).
```

```python hide title="sim.py"
print("halo")
```

```python
x = 1
```

atau disembunyikan sepenuhnya 

```python echo=False
import sympy as sp

x,y = sp.symbols('x,y')
f = sp.sin(x*y**2) + sp.cos(x**2 y)
f
```

```python echo=False
import sympy as sp
sp.diff(f,x)
```




```cpp title="main.cpp" lines
#include <iostream>
int main(){ std::cout << "hi"; }
```


> kutipan biasa bukan callout
